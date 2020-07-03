# `ctx.get_context_number`

Repository spec: [`ctx.get_context_number`](../blob/master/packages/ctx.spec.sql#get_context_number),
body: [`ctx.get_context_number`](../blob/master/packages/ctx.sql#get_context_number)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_context_number (
    in_name     VARCHAR2
)
RETURN NUMBER;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (7 lines)</summary><p>

```sql
FUNCTION get_context_number (
    in_name     VARCHAR2
)
RETURN NUMBER AS
BEGIN
    RETURN TO_NUMBER(SYS_CONTEXT(ctx.app_namespace, in_name));
END;
```
</p></details>
<!-- END -->
<br />

