# `ctx.get_app_id`

Repository spec: [`ctx.get_app_id`](../blob/master/packages/ctx.spec.sql#get_app_id),
body: [`ctx.get_app_id`](../blob/master/packages/ctx.sql#get_app_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_app_id
RETURN sessions.app_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (5 lines)</summary><p>

```sql
FUNCTION get_app_id
RETURN sessions.app_id%TYPE AS
BEGIN
    RETURN NVL(TO_NUMBER(SYS_CONTEXT('APEX$SESSION', 'APP_ID')), 0);
END;
```
</p></details>
<!-- END -->
<br />

