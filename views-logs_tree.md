# `logs_tree` view

Repository: [`logs_tree`](../blob/master/views/logs_tree.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
CREATE OR REPLACE VIEW logs_tree AS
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
    e.arguments,
    e.message,
    e.session_id,
    e.timer,
    e.created_at
FROM logs e
CONNECT BY e.log_parent = PRIOR e.log_id
START WITH e.log_id     = tree.get_tree_id()
ORDER SIBLINGS BY e.log_id;
```
<!-- END -->
</p></details>
<br />



#### View description

<!-- TABLE -->
<!-- END -->
<br />



### Minimal example

#### 1) run your code or get `log_id` from `logs` table

```sql
BEGIN
    NULL;  -- your code
END;
/
```


#### 2) assign latest (or selected) `log_id` via `bug.set_tree_id`

```sql
BEGIN
    bug.set_tree_id(bug.get_root_id());
END;
/
```


#### 3) select `logs_tree` view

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
FROM logs_tree e
LEFT JOIN logs_lobs l
    ON l.parent_log = e.log_id
ORDER BY e.log_id;
```

<br />
