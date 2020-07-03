# `ctx.get_context`

Repository spec: [`ctx.get_context`](../blob/master/packages/ctx.spec.sql#get_context),
body: [`ctx.get_context`](../blob/master/packages/ctx.sql#get_context)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_context (
    in_name     VARCHAR2
)
RETURN VARCHAR2;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (7 lines)</summary><p>

```sql
FUNCTION get_context (
    in_name     VARCHAR2
)
RETURN VARCHAR2 AS
BEGIN
    RETURN SYS_CONTEXT(ctx.app_namespace, in_name);
END;
```
</p></details>
<!-- END -->
<br />

