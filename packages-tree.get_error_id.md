# `tree.get_error_id`

Repository spec: [`tree.get_error_id`](../blob/master/packages/tree.spec.sql#get_error_id),
body: [`tree.get_error_id`](../blob/master/packages/tree.sql#get_error_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_error_id
RETURN logs.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (5 lines)</summary><p>

```sql
FUNCTION get_error_id
RETURN logs.log_id%TYPE AS
BEGIN
    RETURN recent_error_id;
END;
```
</p></details>
<!-- END -->
<br />

