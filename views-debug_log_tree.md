# `debug_log_tree` view

Repository: [`debug_log_tree`](../blob/master/tables/debug_log_tree.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
CREATE OR REPLACE VIEW debug_log_tree AS
SELECT
    e.log_id,
    e.log_parent,
    e.app_id,
    e.page_id,
    e.user_id,
    e.flag,
    NULLIF(e.action_name, '-')                  AS action_name,
    LPAD(' ', (LEVEL - 1) * 4) || e.module_name AS module_name,
    e.module_line                               AS line,
    e.module_depth                              AS depth,
    e.arguments,
    e.message,
    e.contexts,
    e.scheduler_name,
    e.scheduler_id,
    e.session_db,
    e.session_apex,
    e.scn,
    e.timer,
    e.created_at
FROM debug_log e
CONNECT BY e.log_parent = PRIOR e.log_id
START WITH e.log_id     = bug.get_tree_id()
ORDER SIBLINGS BY e.log_id;
```
<!-- END -->
</p></details>
<br />



### How to use it

#### 1) run your code or get `log_id` from `debug_log` table

```sql
BEGIN
    NULL;  -- your code
END;
/
```

#### 2) assign latest (or selected) `log_id` via `bug.set_tree_id`

```sql
BEGIN
    bug.set_tree_id(bug.get_log_id());
END;
/
```

#### 3) select `debug_log_tree` view

```sql
SELECT
    e.log_id,
    e.flag,
    e.action_name,
    e.module_name,
    e.line,
    RTRIM(e.context_a || '|' || e.context_b || '|' || e.context_c, '|') AS contexts,
    e.arguments,
    l.log_id AS lob_id,
    e.timer
FROM debug_log_tree e
LEFT JOIN debug_log_lobs l
    ON l.parent_log = e.log_id
ORDER BY e.log_id;
```

<br />
