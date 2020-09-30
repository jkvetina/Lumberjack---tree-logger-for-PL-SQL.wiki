# `tree.get_coverage_id`

Repository spec: [`tree.get_coverage_id`](../blob/master/packages/tree.spec.sql#get_coverage_id),
body: [`tree.get_coverage_id`](../blob/master/packages/tree.sql#get_coverage_id)

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
FUNCTION get_coverage_id
RETURN logs.log_id%TYPE;
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (5 lines)</summary><p>

```sql
FUNCTION get_coverage_id
RETURN logs.log_id%TYPE AS
BEGIN
    RETURN recent_coverage_id;
END;
```
</p></details>
<!-- END -->
<br />

