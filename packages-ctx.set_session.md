# `ctx.set_session`

Repository spec: [`ctx.set_session`](../blob/master/packages/ctx.spec.sql#set_session),
body: [`ctx.set_session`](../blob/master/packages/ctx.sql#set_session)

This is a trusted procedure. There is no user verification. If you set a user_id, it is set.

Current user_id can be retrieved by [`ctx.get_user_id`](./packages-ctx.get_user_id).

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
    ctx.clear_session(in_user_id);

    -- load previous session
    ctx.load_session (
        in_user_id          => in_user_id,
        in_app_id           => ctx.get_app_id(),
        in_page_id          => ctx.get_page_id(),
        in_session_db       => ctx.get_session_db(),
        in_session_apex     => ctx.get_session_apex(),
        in_created_at_min   => NULL
    );

    -- store new values
    ctx.update_session();
    --
    bug.log_module(in_user_id, in_message);
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(bug.app_exception_code, 'SET_SESSION_FAILED', TRUE);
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
    ctx.clear_session(in_user_id);

    -- load resp. apply passed contexts
    IF in_contexts IS NOT NULL THEN
        ctx.apply_contexts(in_contexts);
    END IF;

    -- store new values
    ctx.update_session();
    --
    bug.log_module(in_user_id, LENGTH(in_contexts), in_message);
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(bug.app_exception_code, 'SET_SESSION_FAILED', TRUE);
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
BEGIN
    bug.log_module();

    -- option a) clear all contexts
    -- you cant use ctx.update_session without proper user_id
    ctx.clear_session();

    -- option b) set user_id and clear all contexts
    ctx.set_session('JKVETINA', in_contexts => NULL);

    -- option c) set user_id and load contexts from previous session
    ctx.set_session('JKVETINA');

    -- your code
    NULL;
END;
/
```

<br />
