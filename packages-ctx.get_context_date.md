# `ctx.get_context_date`

Repository spec: [`ctx.get_context_date`](../blob/master/packages/ctx.spec.sql#get_context_date),
body: [`ctx.get_context_date`](../blob/master/packages/ctx.sql#get_context_date)

See [`ctx.set_context`](./packages-ctx.set_context) for examples.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_context_date (
    in_name     VARCHAR2,
    in_raise    VARCHAR2    := 'Y'  -- boolean for SQL
)
RETURN DATE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (15 lines)</summary><p>

```sql
FUNCTION get_context_date (
    in_name     VARCHAR2,
    in_raise    VARCHAR2    := 'Y'  -- boolean for SQL
)
RETURN DATE AS
BEGIN
    RETURN TO_DATE(SYS_CONTEXT(ctx.app_namespace, in_name), 'YYYY-MM-DD HH24:MI:SS');
EXCEPTION
WHEN OTHERS THEN
    IF in_raise = 'Y' THEN
        RAISE;
    END IF;
    --
    RETURN NULL;
END;
```
</p></details>
<!-- END -->
<br />

