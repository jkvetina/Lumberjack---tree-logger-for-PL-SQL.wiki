# `tree.get_root_id`

Repository spec: [`tree.get_root_id`](../blob/master/packages/tree.spec.sql#get_root_id),
body: [`tree.get_root_id`](../blob/master/packages/tree.sql#get_root_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_root_id (
    in_log_id       logs.log_id%TYPE        := NULL
)
RETURN logs.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (14 lines)</summary><p>

```sql
FUNCTION get_root_id (
    in_log_id       logs.log_id%TYPE        := NULL
)
RETURN logs.log_id%TYPE
AS
    out_log_id      logs.log_id%TYPE;
BEGIN
    SELECT MIN(COALESCE(e.log_parent, e.log_id)) INTO out_log_id
    FROM logs e
    CONNECT BY PRIOR e.log_parent = e.log_id
    START WITH e.log_id = COALESCE(in_log_id, recent_log_id);
    --
    RETURN out_log_id;
END;
```
</p></details>
<!-- END -->
<br />

