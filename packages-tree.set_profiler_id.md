# `tree.set_profiler_id`

Repository spec: [`tree.get_profiler_id`](../blob/master/packages/tree.spec.sql#set_profiler_id),
body: [`tree.get_profiler_id`](../blob/master/packages/tree.sql#set_profiler_id)

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
PROCEDURE set_profiler_id (
    in_log_id       logs.log_id%TYPE        := NULL
);
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (19 lines)</summary><p>

```sql
PROCEDURE set_profiler_id (
    in_log_id       logs.log_id%TYPE        := NULL
) AS
    log_id          logs.log_id%TYPE;
BEGIN
    IF in_log_id IS NULL THEN
        SELECT MAX(TO_NUMBER(e.arguments)) INTO log_id
        FROM (
            SELECT e.action_name, e.flag, e.arguments
            FROM logs e
            CONNECT BY PRIOR e.log_id   = e.log_parent
            START WITH e.log_id         = tree.get_tree_id()
        ) e
        WHERE e.flag            = tree.flag_profiler
            AND e.action_name   = 'START_PROFILER';
    END IF;
    --
    recent_profiler_id := COALESCE(log_id, in_log_id);
END;
```
</p></details>
<!-- END -->
<br />

