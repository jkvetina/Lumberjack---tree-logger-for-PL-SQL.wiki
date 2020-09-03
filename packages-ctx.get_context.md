# `ctx.get_context`

Repository spec: [`ctx.get_context`](../blob/master/packages/ctx.spec.sql#get_context),
body: [`ctx.get_context`](../blob/master/packages/ctx.sql#get_context)

See [`ctx.set_context`](./packages-ctx.set_context) for examples.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_context (
    in_name     VARCHAR2,
    in_format   VARCHAR2    := NULL,
    in_raise    VARCHAR2    := 'Y'  -- boolean for SQL
)
RETURN VARCHAR2;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (20 lines)</summary><p>

```sql
FUNCTION get_context (
    in_name     VARCHAR2,
    in_format   VARCHAR2    := NULL,
    in_raise    VARCHAR2    := 'Y'  -- boolean for SQL
)
RETURN VARCHAR2 AS
BEGIN
    IF in_format IS NOT NULL THEN
        RETURN TO_CHAR(ctx.get_context_date(UPPER(in_name)), in_format);
    END IF;
    --
    RETURN SYS_CONTEXT(ctx.app_namespace, UPPER(in_name));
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

