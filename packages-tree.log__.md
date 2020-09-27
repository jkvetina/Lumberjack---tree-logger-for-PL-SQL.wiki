# `tree.log__`

Repository spec: [`tree.log__`](../blob/master/packages/tree.spec.sql#log__),
body: [`tree.log__`](../blob/master/packages/tree.sql#log__)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION log__ (
    in_action_name      logs.action_name%TYPE,
    in_flag             logs.flag%TYPE,
    in_arguments        logs.arguments%TYPE     := NULL,
    in_message          logs.message%TYPE       := NULL,
    in_parent_id        logs.log_parent%TYPE    := NULL
)
RETURN logs.log_id%TYPE
ACCESSIBLE BY (
    PACKAGE tree,
    PACKAGE tree_ut
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (172 lines)</summary><p>

```sql
FUNCTION log__ (
    in_action_name      logs.action_name%TYPE,
    in_flag             logs.flag%TYPE,
    in_arguments        logs.arguments%TYPE     := NULL,
    in_message          logs.message%TYPE       := NULL,
    in_parent_id        logs.log_parent%TYPE    := NULL
)
RETURN logs.log_id%TYPE
ACCESSIBLE BY (
    PACKAGE tree,
    PACKAGE tree_ut
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    rec                 logs%ROWTYPE;
    map_index           logs.module_name%TYPE;
    new_contexts        sessions.contexts%TYPE;
    --
    whitelisted         BOOLEAN := FALSE;   -- TRUE = log
    blacklisted         BOOLEAN := FALSE;   -- TRUE = dont log; whitelisted > blacklisted
BEGIN
    -- get caller info and parent id
    rec.log_id := log_id.NEXTVAL;
    --
    tree.get_caller__ (
        in_log_id           => rec.log_id,
        in_parent_id        => in_parent_id,
        in_flag             => in_flag,
        out_module_name     => rec.module_name,
        out_module_line     => rec.module_line,
        out_parent_id       => rec.log_parent
    );

    -- recover contexts for scheduler
    IF in_flag = tree.flag_scheduler AND in_parent_id IS NOT NULL THEN
        BEGIN
            SELECT e.user_id, s.contexts
            INTO rec.user_id, new_contexts
            FROM logs e
            JOIN sessions s
                ON s.session_id = e.session_id
            WHERE e.log_id      = in_parent_id;
        EXCEPTION
        WHEN NO_DATA_FOUND THEN
            RAISE_APPLICATION_ERROR(tree.app_exception_code, 'SCHEDULER_ROOT_MISSING ' || in_parent_id, TRUE);
        END;

        -- recover app context values from log and set user
        recent_log_id := rec.log_id;  -- to link SESS calls to proper branch
        sess.create_session (
            in_user_id      => rec.user_id,
            in_contexts     => new_contexts
        );
    END IF;

    -- get user and update session info
    rec.user_id         := NVL(rec.user_id, sess.get_user_id());
    rec.flag            := NVL(in_flag, '?');
    rec.module_line     := NVL(rec.module_line, 0);
    --
    tree.set_session (
        in_module_name  => rec.module_name,
        in_action_name  => NVL(in_action_name, rec.module_name || tree.splitter || rec.module_line)
    );

    -- override flag for SESS package calls
    IF rec.module_name LIKE trigger_sess AND rec.flag = tree.flag_module THEN
        rec.flag := tree.flag_session;
    END IF;

    -- force log errors
    IF SQLCODE != 0 OR rec.flag IN (tree.flag_error, tree.flag_warning) THEN
        whitelisted := TRUE;
    END IF;

    -- check whitelist first
    IF NOT whitelisted THEN
        FOR i IN 1 .. rows_whitelist.COUNT LOOP
            EXIT WHEN whitelisted;
            --
            IF (rec.page_id             = rows_whitelist(i).page_id         OR rows_whitelist(i).page_id        IS NULL)
                AND (rec.user_id        LIKE rows_whitelist(i).user_id      OR rows_whitelist(i).user_id        IS NULL)
                AND (rec.module_name    LIKE rows_whitelist(i).module_name  OR rows_whitelist(i).module_name    IS NULL)
                AND (rec.flag           = rows_whitelist(i).flag            OR rows_whitelist(i).flag           IS NULL)
            THEN
                whitelisted := TRUE;
            END IF;
        END LOOP;
    END IF;

    -- check blacklist
    IF NOT whitelisted THEN
        FOR i IN 1 .. rows_blacklist.COUNT LOOP
            EXIT WHEN blacklisted;
            --
            IF (rec.page_id             = rows_blacklist(i).page_id         OR rows_blacklist(i).page_id        IS NULL)
                AND (rec.user_id        LIKE rows_blacklist(i).user_id      OR rows_blacklist(i).user_id        IS NULL)
                AND (rec.module_name    LIKE rows_blacklist(i).module_name  OR rows_blacklist(i).module_name    IS NULL)
                AND (rec.flag           = rows_blacklist(i).flag            OR rows_blacklist(i).flag           IS NULL)
            THEN
                blacklisted := TRUE;
            END IF;
        END LOOP;
        --
        IF blacklisted THEN
            RETURN NULL;  -- exit function
        END IF;
    END IF;

    -- prepare record
    rec.app_id          := NVL(sess.get_app_id(),    0);  -- default to zero to match sessions table
    rec.page_id         := NVL(sess.get_page_id(),   0);
    rec.action_name     := SUBSTR(COALESCE(rec.action_name, in_action_name, tree.empty_action), 1, tree.length_action);
    rec.arguments       := SUBSTR(in_arguments, 1, tree.length_arguments);
    rec.message         := SUBSTR(in_message,   1, tree.length_message);  -- may be overwritten later
    rec.session_id      := sess.get_session_id();
    rec.created_at      := LOCALTIMESTAMP;

    -- fill missing session_id --> this also screws SESS.set_session
    --IF rec.session_id IS NULL THEN
    --    sess.update_session();
    --    rec.session_id  := sess.get_session_id();
    --END IF;

    -- add call stack
    IF SQLCODE != 0 OR INSTR(tree.track_callstack, rec.flag) > 0 OR tree.track_callstack = '%' OR in_parent_id IS NOT NULL THEN
        rec.message := SUBSTR(rec.message || tree.get_call_stack(), 1, tree.length_message);
    END IF;

    -- add error stack if available
    IF SQLCODE != 0 THEN
        rec.action_name := NVL(NULLIF(rec.action_name, tree.empty_action), 'UNKNOWN_ERROR');
        rec.message     := SUBSTR(rec.message || tree.get_error_stack(), 1, tree.length_message);
    END IF;

    -- finally store record in table
    INSERT INTO logs VALUES rec;
    COMMIT;
    --
    recent_log_id := rec.log_id;
    IF SQLCODE != 0 OR rec.flag = tree.flag_error THEN
        recent_error_id := rec.log_id;  -- save last error for easy access
    END IF;

    -- print message to console
    $IF $$OUTPUT_ENABLED $THEN
        DBMS_OUTPUT.PUT_LINE(
            rec.log_id || ' ^' || NVL(rec.log_parent, 0) || ' [' || rec.flag || ']: ' ||
            --RPAD(' ', (rec.module_depth - 1) * 2, ' ') ||
            rec.module_name || ' [' || rec.module_line || '] ' || NULLIF(rec.action_name, tree.empty_action) ||
            RTRIM(': ' || SUBSTR(in_arguments, 1, 40), ': ')
        );
    $END

    $IF $$PROFILER_INSTALLED $THEN
        IF rec.flag != tree.flag_profiler AND rows_profiler.COUNT > 0 AND curr_profiler_id IS NULL THEN
            tree.start_profilers(rec);
        END IF;
    $END
    --
    RETURN rec.log_id;
EXCEPTION
WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('-- NOT LOGGED ERROR:');
    DBMS_OUTPUT.PUT_LINE(DBMS_UTILITY.FORMAT_ERROR_STACK);
    DBMS_OUTPUT.PUT_LINE(DBMS_UTILITY.FORMAT_ERROR_BACKTRACE);
    DBMS_OUTPUT.PUT_LINE(DBMS_UTILITY.FORMAT_CALL_STACK);
    DBMS_OUTPUT.PUT_LINE('-- ^');
    --
    COMMIT;
    RAISE_APPLICATION_ERROR(tree.app_exception_code, 'LOG_FAILED', TRUE);
END;
```
</p></details>
<!-- END -->
<br />

