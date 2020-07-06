# `ctx.get_user_id`

Repository spec: [`ctx.get_user_id`](../blob/master/packages/ctx.spec.sql#get_user_id),
body: [`ctx.get_user_id`](../blob/master/packages/ctx.sql#get_user_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_user_id
RETURN debug_log.user_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (9 lines)</summary><p>

```sql
FUNCTION get_user_id
RETURN debug_log.user_id%TYPE AS
BEGIN
    RETURN COALESCE(
        SYS_CONTEXT(ctx.app_namespace, ctx.app_user_id),
        SYS_CONTEXT('APEX$SESSION', 'APP_USER'),
        USER
    );
END;
```
</p></details>
<!-- END -->
<br />

