# `sess.set_session`

Repository spec: [`sess.set_session`](../blob/master/packages/sess.spec.sql#set_session),
body: [`sess.set_session`](../blob/master/packages/sess.sql#set_session)

This is a trusted procedure. There is no user verification. If you set a user_id, it is set.

Current user_id can be retrieved by [`sess.get_user_id`](./packages-sess.get_user_id).

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
PROCEDURE set_session (
    in_user_id          sessions.user_id%TYPE,
    in_message          logs.message%TYPE           := NULL
);
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (29 lines)</summary><p>

```sql
PROCEDURE set_session (
    in_user_id          sessions.user_id%TYPE,
    in_message          logs.message%TYPE           := NULL
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    sess.clear_session(in_user_id);

    -- load previous session
    sess.load_session (
        in_user_id          => in_user_id,
        in_app_id           => sess.get_app_id(),
        in_page_id          => sess.get_page_id(),
        in_session_db       => sess.get_session_db(),
        in_session_apex     => sess.get_session_apex(),
        in_created_at_min   => NULL
    );

    -- store new values
    sess.update_session();
    --
    tree.log_module(in_user_id, in_message);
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
PROCEDURE set_session (
    in_user_id          sessions.user_id%TYPE,
    in_contexts         sessions.contexts%TYPE,
    in_message          logs.message%TYPE           := NULL
);
```
<!-- END -->

<!-- desc_body($this, 2) -->
<details><summary>Show code (25 lines)</summary><p>

```sql
PROCEDURE set_session (
    in_user_id          sessions.user_id%TYPE,
    in_contexts         sessions.contexts%TYPE,
    in_message          logs.message%TYPE           := NULL
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    sess.clear_session(in_user_id);

    -- load resp. apply passed contexts
    IF in_contexts IS NOT NULL THEN
        sess.apply_contexts(in_contexts);
    END IF;

    -- store new values
    sess.update_session();
    --
    tree.log_module(in_user_id, LENGTH(in_contexts), in_message);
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
PROCEDURE set_session (
    in_user_id          sessions.user_id%TYPE,
    in_app_id           sessions.app_id%TYPE,
    in_page_id          sessions.user_id%TYPE,
    in_message          logs.message%TYPE           := NULL
);
```
<!-- END -->

<!-- desc_body($this, 3) -->
<details><summary>Show code (59 lines)</summary><p>

```sql
PROCEDURE set_session (
    in_user_id          sessions.user_id%TYPE,
    in_app_id           sessions.app_id%TYPE,
    in_page_id          sessions.user_id%TYPE,
    in_message          logs.message%TYPE           := NULL
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    sess.clear_session(in_user_id);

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
            p_page_id   => in_page_id,
            p_username  => in_user_id
        );
    $END

    -- load previous session
    sess.load_session (
        in_user_id          => in_user_id,
        in_app_id           => in_app_id,
        in_page_id          => in_page_id,
        in_session_db       => NULL,
        in_session_apex     => NULL,
        in_created_at_min   => NULL
    );

    -- store new values
    sess.update_session();
    --
    tree.log_module(in_user_id, in_app_id, in_page_id, in_message);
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

```sql
BEGIN
    tree.log_module();

    -- option a) clear all contexts
    -- you cant use sess.update_session without proper user_id
    sess.clear_session();

    -- option b) set user_id and clear all contexts
    sess.set_session('JKVETINA', in_contexts => NULL);

    -- option c) set user_id and load contexts from previous session
    sess.set_session('JKVETINA');

    -- your code
    NULL;
END;
/
```

<br />
