# `tree.set_tree_id`

Repository spec: [`tree.set_tree_id`](../blob/master/packages/tree.spec.sql#set_tree_id),
body: [`tree.set_tree_id`](../blob/master/packages/tree.sql#set_tree_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE set_tree_id (
    in_log_id       logs.log_id%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (6 lines)</summary><p>

```sql
PROCEDURE set_tree_id (
    in_log_id       logs.log_id%TYPE
) AS
BEGIN
    recent_tree_id := in_log_id;
END;
```
</p></details>
<!-- END -->
<br />

