# `ctx.get_context_date`

Repository spec: [`ctx.get_context_date`](../blob/master/packages/ctx.spec.sql#get_context_date),
body: [`ctx.get_context_date`](../blob/master/packages/ctx.sql#get_context_date)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_context_date (
    in_name     VARCHAR2
)
RETURN DATE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (7 lines)</summary><p>

```sql
FUNCTION get_context_date (
    in_name     VARCHAR2
)
RETURN DATE AS
BEGIN
    RETURN TO_DATE(SYS_CONTEXT(ctx.app_namespace, in_name), 'YYYY-MM-DD');
END;
```
</p></details>
<!-- END -->
<br />

