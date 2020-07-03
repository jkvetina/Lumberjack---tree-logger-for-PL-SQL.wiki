# `bug.get_error_id`

Repository spec: [`bug.get_error_id`](../blob/master/packages/bug.spec.sql#get_error_id),
body: [`bug.get_error_id`](../blob/master/packages/bug.sql#get_error_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_error_id
RETURN debug_log.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (5 lines)</summary><p>

```sql
FUNCTION get_error_id
RETURN debug_log.log_id%TYPE AS
BEGIN
    RETURN recent_error_id;
END;
```
</p></details>
<!-- END -->
<br />

