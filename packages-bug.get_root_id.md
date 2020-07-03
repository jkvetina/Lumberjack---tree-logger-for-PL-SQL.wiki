# `bug.get_root_id`

Repository spec: [`bug.get_root_id`](../blob/master/packages/bug.spec.sql#get_root_id),
body: [`bug.get_root_id`](../blob/master/packages/bug.sql#get_root_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_root_id (
    in_log_id       debug_log.log_id%TYPE := NULL
)
RETURN debug_log.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (14 lines)</summary><p>

```sql
FUNCTION get_root_id (
    in_log_id       debug_log.log_id%TYPE := NULL
)
RETURN debug_log.log_id%TYPE
AS
    out_log_id      debug_log.log_id%TYPE;
BEGIN
    SELECT MIN(NVL(e.log_parent, e.log_id)) INTO out_log_id
    FROM debug_log e
    CONNECT BY PRIOR e.log_parent = e.log_id
    START WITH e.log_id = NVL(in_log_id, recent_log_id);
    --
    RETURN out_log_id;
END;
```
</p></details>
<!-- END -->
<br />

