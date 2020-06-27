# `bug.update_progress` <!-- PACKAGE -->

Repository spec: [`bug.update_progress`](../blob/master/packages/bug.spec.sql#update_progress),
body: [`bug.update_progress`](../blob/master/packages/bug.sql#update_progress)

This procedure allow you to easily track long operations thru `debug_log` records (`bug.flags_longops` flag) and also in system views `v$session` and `v$session_longops` as you would call `DBMS_APPLICATION_INFO.SET_SESSION_LONGOPS` yourself.

If you pass `0` or `NULL` as `in_progress` it starts new tracking. You will see percentage done in `debug_log.arguments` column and time spent in `debug_log.timer` column.

<br />



#### Signature <!-- SIGNATURE 1 -->

```sql
PROCEDURE update_progress (
    in_progress         NUMBER := NULL  -- in percent (0-1)
);
```

<details><summary>Show code</summary><p><!-- SOURCE_CODE 1 -->

```sql
PROCEDURE update_progress (
    in_progress         NUMBER := NULL
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    slno                BINARY_INTEGER;
    rec                 debug_log%ROWTYPE;
BEGIN
    bug.get_caller_info (   -- basically who called this
        out_module_name     => rec.module_name,
        out_module_line     => rec.module_line,
        out_module_depth    => rec.module_depth,
        out_parent_id       => rec.log_parent
    );

    DBMS_OUTPUT.PUT_LINE('> ' || rec.module_name);
    DBMS_OUTPUT.PUT_LINE('> ' || rec.module_line);
    DBMS_OUTPUT.PUT_LINE('> ' || rec.log_parent);

    -- find longops record
    IF NVL(in_progress, 0) = 0 THEN
        -- first visit
        SELECT e.* INTO rec
        FROM debug_log e
        WHERE e.log_id = rec.log_parent;
        --
        rec.scn             := DBMS_APPLICATION_INFO.SET_SESSION_LONGOPS_NOHINT;
        rec.log_parent      := rec.log_id;  -- create fresh child
        rec.log_id          := log_id.NEXTVAL;
        rec.flag            := bug.flag_longops;
        --
        INSERT INTO debug_log
        VALUES rec;
    ELSE
        SELECT e.* INTO rec
        FROM debug_log e
        WHERE e.log_parent  = rec.log_parent
            AND e.flag      = bug.flag_longops;
    END IF;

    -- update progress for system views
    DBMS_APPLICATION_INFO.SET_SESSION_LONGOPS (
        rindex          => rec.scn,
        slno            => slno,
        op_name         => rec.module_name,     -- 64 chars
        target_desc     => rec.action_name,     -- 32 chars
        context         => rec.log_id,
        sofar           => NVL(in_progress, 0),
        totalwork       => 1,                   -- 1 = 100%
        units           => '%'
    );

    -- calculate time spend since start
    rec.timer :=
        LPAD(EXTRACT(HOUR   FROM LOCALTIMESTAMP - rec.created_at), 2, '0') || ':' ||
        LPAD(EXTRACT(MINUTE FROM LOCALTIMESTAMP - rec.created_at), 2, '0') || ':' ||
        RPAD(REGEXP_REPLACE(
            REGEXP_REPLACE(EXTRACT(SECOND FROM LOCALTIMESTAMP - rec.created_at), '^[\.,]', '00,'),
            '^(\d)[\.,]', '0\1,'
        ), 9, '0');

    -- update progress in log
    UPDATE debug_log e
    SET e.scn           = rec.scn,
        e.arguments     = ROUND(in_progress * 100, 2) || '%',
        e.timer         = rec.timer
    WHERE e.log_id      = rec.log_id;
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE;
END;
```
</p></details>
<br />



#### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- create as many steps you need
    FOR i IN 0 .. 100 LOOP
        bug.update_progress (
            in_progress => i / 100  -- track percentage
        );

        -- your code
        NULL;
        --DBMS_SESSION.SLEEP(DBMS_RANDOM.VALUE() / 1);
    END LOOP;
END;
```

<br />
