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
    in_user_id          logs.user_id%TYPE       := NULL
);
```
<!-- END -->

<!-- desc_body($this, 2) -->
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
