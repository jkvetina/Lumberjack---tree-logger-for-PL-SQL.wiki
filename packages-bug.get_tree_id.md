# `tree.get_tree_id`

Repository spec: [`tree.get_tree_id`](../blob/master/packages/tree.spec.sql#get_tree_id),
body: [`tree.get_tree_id`](../blob/master/packages/tree.sql#get_tree_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_tree_id
RETURN logs.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (5 lines)</summary><p>

```sql
FUNCTION get_tree_id
RETURN logs.log_id%TYPE AS
BEGIN
    RETURN recent_tree_id;
END;
```
</p></details>
<!-- END -->
<br />

