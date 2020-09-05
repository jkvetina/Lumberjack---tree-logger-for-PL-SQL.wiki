# `ctx.set_user_id`

Repository spec: [`ctx.set_user_id`](../blob/master/packages/ctx.spec.sql#set_user_id),
body: [`ctx.set_user_id`](../blob/master/packages/ctx.sql#set_user_id)

This is a trusted procedure. There is no user verification. If you set a user_id, it is set.

Current user_id can be retrieved by [`ctx.get_user_id`](./packages-ctx.get_user_id).

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
PROCEDURE set_user_id (
    in_user_id          logs.user_id%TYPE       := NULL
);
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (21 lines)</summary><p>

```sql
PROCEDURE set_user_id (
    in_user_id          logs.user_id%TYPE       := NULL
) AS
BEGIN
    ctx.init__();

    -- load contexts from previous session
    IF in_user_id IS NOT NULL THEN
        ctx.load_contexts (
            in_user_id          => in_user_id,
            in_app_id           => ctx.get_app_id(),
            in_session_db       => ctx.get_session_db(),
            in_session_apex     => ctx.get_session_apex()
        );
        --
        ctx.set_user_id (
            in_user_id  => in_user_id,
            in_payload  => ctx.get_payload()
        );
    END IF;
END;
```
</p></details>
<!-- END -->
<br />



#### Signature (2) <!-- desc_spec($this, 2) -->

```sql
PROCEDURE set_user_id (
    in_user_id          logs.user_id%TYPE,
    in_payload          contexts.payload%TYPE
);
```
<!-- END -->

<!-- desc_body($this, 2) -->
<details><summary>Show code (61 lines)</summary><p>

```sql
PROCEDURE set_user_id (
    in_user_id          logs.user_id%TYPE,
    in_payload          contexts.payload%TYPE
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    rec                 contexts%ROWTYPE;
    old_sess_db         contexts.session_db%TYPE;
    old_sess_apex       contexts.session_apex%TYPE;
BEGIN
    bug.log_module(in_user_id, LENGTH(in_payload));
    --
    ctx.init__();

    -- set session things
    DBMS_SESSION.SET_IDENTIFIER(in_user_id);                -- USERENV.CLIENT_IDENTIFIER
    DBMS_APPLICATION_INFO.SET_CLIENT_INFO(in_user_id);      -- CLIENT_INFO, v$
    --
    DBMS_SESSION.SET_CONTEXT (
        namespace   => ctx.app_namespace,
        attribute   => ctx.app_user_attr,
        value       => in_user_id,
        username    => in_user_id,
        client_id   => ctx.get_client_id(in_user_id)
    );

    -- prepare record
    rec.app_id          := NVL(ctx.get_app_id(), 0);
    rec.user_id         := in_user_id;
    rec.session_db      := NVL(ctx.get_session_db(),    0);
    rec.session_apex    := NVL(ctx.get_session_apex(),  0);
    rec.updated_at      := SYSDATE;

    -- load contexts
    IF in_payload IS NOT NULL THEN
        ctx.apply_payload(in_payload);
        rec.payload := in_payload;
    END IF;

    -- store new values
    UPDATE contexts x
    SET x.payload           = rec.payload,
        x.updated_at        = rec.updated_at
    WHERE x.app_id          = rec.app_id
        AND x.user_id       = rec.user_id
        AND x.session_db    = rec.session_db
        AND x.session_apex  = rec.session_apex;
    --
    IF SQL%ROWCOUNT = 0 THEN
        INSERT INTO contexts VALUES rec;
        COMMIT;
        --
        bug.log_userenv();
    END IF;
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(bug.app_exception_code, 'SET_USER_ID_FAILED', TRUE);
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
    -- you cant use ctx.save_contexts without proper user_id
    ctx.set_user_id();

    -- option b) set user_id and clear all contexts
    ctx.set_user_id('JKVETINA', '');

    -- option c) set user_id and load contexts from previous session
    ctx.set_user_id('JKVETINA');

    -- your code
    NULL;
END;
/
```

<br />
