# `ctx.set_user_id`

Repository spec: [`ctx.set_user_id`](../blob/master/packages/ctx.spec.sql#set_user_id),
body: [`ctx.set_user_id`](../blob/master/packages/ctx.sql#set_user_id)

This is a trusted procedure. There is no user verification. If you set a user_id, it is set.

Current user_id can be retrieved by [`ctx.get_user_id`](./packages-ctx.get_user_id).

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE set_user_id (
    in_user_id  debug_log.user_id%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (14 lines)</summary><p>

```sql
PROCEDURE set_user_id (
    in_user_id  debug_log.user_id%TYPE
) AS
BEGIN
    bug.log_module('SET_USER_ID', in_user_id);  -- when called thru scheduler then parent_log is missing
    --
    DBMS_SESSION.SET_CONTEXT (
        namespace    => ctx.app_namespace,
        attribute    => ctx.app_user_id,
        value        => in_user_id,
        username     => in_user_id,
        client_id    => ctx.get_client_id(in_user_id)
    );
END;
```
</p></details>
<!-- END -->
<br />

