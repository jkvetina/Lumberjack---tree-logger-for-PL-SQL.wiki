# `ctx.get_client_id`

Repository spec: [`ctx.get_client_id`](../blob/master/packages/ctx.spec.sql#get_client_id),
body: [`ctx.get_client_id`](../blob/master/packages/ctx.sql#get_client_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_client_id (
    in_user_id          sessions.user_id%TYPE := NULL
)
RETURN VARCHAR2;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (9 lines)</summary><p>

```sql
FUNCTION get_client_id (
    in_user_id          sessions.user_id%TYPE := NULL
)
RETURN VARCHAR2 AS      -- mimic APEX client_id
BEGIN
    RETURN
        NVL(in_user_id, ctx.get_user_id()) || ':' ||
        NVL(ctx.get_session_apex(), SYS_CONTEXT('USERENV', 'SESSIONID'));
END;
```
</p></details>
<!-- END -->
<br />

