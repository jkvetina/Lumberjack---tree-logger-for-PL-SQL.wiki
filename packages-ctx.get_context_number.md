# `ctx.get_context_number`

Repository spec: [`ctx.get_context_number`](../blob/master/packages/ctx.spec.sql#get_context_number),
body: [`ctx.get_context_number`](../blob/master/packages/ctx.sql#get_context_number)

See [`ctx.set_context`](./packages-ctx.set_context) for examples.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_context_number (
    in_name     VARCHAR2,
    in_raise    VARCHAR2    := 'Y'  -- boolean for SQL
)
RETURN NUMBER;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (15 lines)</summary><p>

```sql
FUNCTION get_context_number (
    in_name     VARCHAR2,
    in_raise    VARCHAR2    := 'Y'  -- boolean for SQL
)
RETURN NUMBER AS
BEGIN
    RETURN TO_NUMBER(SYS_CONTEXT(ctx.app_namespace, UPPER(in_name)));
EXCEPTION
WHEN OTHERS THEN
    IF in_raise = 'Y' THEN
        RAISE_APPLICATION_ERROR(bug.app_exception_code, 'GET_CONTEXT_FAILED', TRUE);
    END IF;
    --
    RETURN NULL;
END;
```
</p></details>
<!-- END -->
<br />

