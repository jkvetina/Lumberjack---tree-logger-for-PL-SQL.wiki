# `ctx.get_user_id`

Repository spec: [`ctx.get_user_id`](../blob/master/packages/ctx.spec.sql#get_user_id),
body: [`ctx.get_user_id`](../blob/master/packages/ctx.sql#get_user_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_user_id
RETURN sessions.user_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (11 lines)</summary><p>

```sql
FUNCTION get_user_id
RETURN sessions.user_id%TYPE AS
BEGIN
    RETURN NVL(NULLIF(
        COALESCE (                                              -- APEX first, because it is more reliable
            SYS_CONTEXT('APEX$SESSION', 'APP_USER'),            -- APEX_APPLICATION.G_USER
            SYS_CONTEXT(ctx.app_namespace, ctx.app_user_attr),
            ctx.app_user
        ),
        bug.dml_tables_owner), bug.empty_user);        
END;
```
</p></details>
<!-- END -->
<br />

