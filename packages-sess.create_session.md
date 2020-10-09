# `sess.create_session`

Repository spec: [`sess.create_session`](../blob/master/packages/sess.spec.sql#create_session),
body: [`sess.create_session`](../blob/master/packages/sess.sql#create_session)

This is a trusted procedure. There is no user verification. If you set a user_id, it is set.

Current user_id can be retrieved by [`sess.get_user_id`](./packages-sess.get_user_id).

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
PROCEDURE create_session (
    in_user_id          sessions.user_id%TYPE,
    in_message          logs.message%TYPE           := NULL
);
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (36 lines)</summary><p>

```sql
PROCEDURE create_session (
    in_user_id          sessions.user_id%TYPE,
    in_message          logs.message%TYPE           := NULL
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    rec sessions%ROWTYPE;
BEGIN
    sess.init_session(in_user_id);

    -- load previous session
    rec.app_id          := sess.get_app_id();
    rec.page_id         := sess.get_page_id();
    rec.session_db      := sess.get_session_db();
    rec.session_apex    := sess.get_session_apex();
    --
    sess.load_session (
        in_user_id          => in_user_id,
        in_app_id           => rec.app_id,
        in_page_id          => rec.page_id,
        in_session_db       => rec.session_db,
        in_session_apex     => rec.session_apex,
        in_created_at_min   => NULL
    );

    -- store new values
    sess.update_session(in_src => 'C1');
    --
    tree.log_module(in_user_id, in_message, rec.app_id, rec.page_id, rec.session_db, rec.session_apex);
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(tree.app_exception_code, 'SET_SESSION_FAILED', TRUE);
END;
```
</p></details>
<!-- END -->
<br />



#### Signature (2) <!-- desc_spec($this, 2) -->

```sql
PROCEDURE create_session (
    in_user_id          sessions.user_id%TYPE,
    in_contexts         sessions.contexts%TYPE,
    in_message          logs.message%TYPE           := NULL
);
```
<!-- END -->

<!-- desc_body($this, 2) -->
<details><summary>Show code (25 lines)</summary><p>

```sql
PROCEDURE create_session (
    in_user_id          sessions.user_id%TYPE,
    in_contexts         sessions.contexts%TYPE,
    in_message          logs.message%TYPE           := NULL
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    sess.init_session(in_user_id);

    -- load resp. apply passed contexts
    IF in_contexts IS NOT NULL THEN
        sess.apply_contexts(in_contexts);
    END IF;

    -- store new values
    sess.update_session(in_src => 'C2');
    --
    tree.log_module(in_user_id, in_message, LENGTH(in_contexts));
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(tree.app_exception_code, 'SET_SESSION_FAILED', TRUE);
END;
```
</p></details>
<!-- END -->
<br />



#### Signature (3) <!-- desc_spec($this, 3) -->

```sql
PROCEDURE create_session (
    in_user_id          sessions.user_id%TYPE,
    in_app_id           sessions.app_id%TYPE,
    in_page_id          sessions.page_id%TYPE       := NULL,
    in_message          logs.message%TYPE           := NULL
);
```
<!-- END -->

<!-- desc_body($this, 3) -->
<details><summary>Show code (75 lines)</summary><p>

```sql
PROCEDURE create_session (
    in_user_id          sessions.user_id%TYPE,
    in_app_id           sessions.app_id%TYPE,
    in_page_id          sessions.page_id%TYPE       := NULL,
    in_message          logs.message%TYPE           := NULL
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    recent_page_id      sessions.page_id%TYPE := in_page_id;
BEGIN
    sess.init_session(in_user_id);

    -- find recent page_id
    IF in_page_id IS NULL THEN
        BEGIN
            SELECT MAX(s.page_id) KEEP (DENSE_RANK FIRST ORDER BY s.session_id DESC)
            INTO recent_page_id
            FROM sessions s
            WHERE s.app_id = in_app_id
                AND s.user_id = in_user_id;
        EXCEPTION
        WHEN NO_DATA_FOUND THEN
            NULL;
        END;
    END IF;

    $IF $$APEX_INSTALLED $THEN
        -- find and setup workspace
        FOR a IN (
            SELECT a.workspace
            FROM apex_applications a
            WHERE a.application_id  = in_app_id
                AND ROWNUM          = 1
        ) LOOP
            APEX_UTIL.SET_WORKSPACE (
                p_workspace => a.workspace
            );
            APEX_UTIL.SET_SECURITY_GROUP_ID (
                p_security_group_id => APEX_UTIL.FIND_SECURITY_GROUP_ID(p_workspace => a.workspace)
            );
            APEX_UTIL.SET_USERNAME (
                p_userid    => APEX_UTIL.GET_USER_ID(in_user_id),
                p_username  => in_user_id
            );
        END LOOP;

        -- create APEX session
        APEX_SESSION.CREATE_SESSION (
            p_app_id    => in_app_id,
            p_page_id   => recent_page_id,
            p_username  => in_user_id
        );
    $END

    -- load previous session
    sess.load_session (
        in_user_id          => in_user_id,
        in_app_id           => in_app_id,
        in_page_id          => recent_page_id,
        in_session_db       => NULL,
        in_session_apex     => NULL,
        in_created_at_min   => NULL
    );

    -- store new values
    sess.update_session(in_src => 'C3');
    --
    tree.log_module(in_user_id, in_message, in_app_id, recent_page_id);
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(tree.app_exception_code, 'SET_SESSION_FAILED', TRUE);
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

#### 1) set user_id and some contexts

```sql
BEGIN
    -- set user_id
    sess.create_session('JKVETINA', in_contexts => NULL);  -- ignore current contexts
    --sess.create_session('JKVETINA');                     -- use recent contexts

    -- set contexts
    sess.set_context('STRING',   'Hello World');
    sess.set_context('NUMBER',   3.1415);
    sess.set_context('DATE',     SYSDATE);

    -- store contexts for another sessions
    sess.update_session();
END;
/
--
SELECT * FROM session_context ORDER BY 1, 2;
--
SELECT s.session_id, s.contexts, s.created_at
FROM sessions s
WHERE s.user_id = 'JKVETINA'
ORDER BY s.created_at DESC;
```


#### 2) start new session and load recent contexts

```sql
BEGIN
    sess.create_session('JKVETINA');
END;
/
--
SELECT * FROM session_context ORDER BY 1, 2;
--
SELECT s.session_id, s.contexts, s.created_at
FROM sessions s
WHERE s.user_id = 'JKVETINA'
ORDER BY s.created_at DESC;
```


#### 3) start new session without recent contexts

```sql
BEGIN
    sess.create_session('JKVETINA', in_contexts => NULL);
END;
/
--
SELECT * FROM session_context ORDER BY 1, 2;
--
SELECT s.session_id, s.contexts, s.created_at
FROM sessions s
WHERE s.user_id = 'JKVETINA'
ORDER BY s.created_at DESC;
```

<br />
