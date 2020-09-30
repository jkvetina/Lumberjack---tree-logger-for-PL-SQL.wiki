# `tree.get_profiler_id`

Repository spec: [`tree.get_profiler_id`](../blob/master/packages/tree.spec.sql#get_profiler_id),
body: [`tree.get_profiler_id`](../blob/master/packages/tree.sql#get_profiler_id)

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
FUNCTION get_profiler_id
RETURN logs.log_id%TYPE;
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (5 lines)</summary><p>

```sql
FUNCTION get_profiler_id
RETURN logs.log_id%TYPE AS
BEGIN
    RETURN recent_profiler_id;
END;
```
</p></details>
<!-- END -->
<br />

