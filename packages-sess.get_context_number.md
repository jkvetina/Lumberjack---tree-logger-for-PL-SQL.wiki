# `sess.get_context_number`

Repository spec: [`sess.get_context_number`](../blob/master/packages/sess.spec.sql#get_context_number),
body: [`sess.get_context_number`](../blob/master/packages/sess.sql#get_context_number)

See [`sess.set_context`](./packages-sess.set_context) for examples.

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
    RETURN TO_NUMBER(SYS_CONTEXT(sess.app_namespace, UPPER(in_name)));
EXCEPTION
WHEN OTHERS THEN
    IF in_raise = 'Y' THEN
        RAISE_APPLICATION_ERROR(tree.app_exception_code, 'GET_CONTEXT_FAILED', TRUE);
    END IF;
    --
    RETURN NULL;
END;
```
</p></details>
<!-- END -->
<br />

