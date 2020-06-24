# `debug_log_tree` view

Source code: [`debug_log_tree`](../blob/master/tables/debug_log_tree.sql)

<br />



### How to use it

#### 1) run your code or get `log_id` from `debug_log` table

```sql
BEGIN
    NULL;  -- your code
END;
/
```

#### 2) assign latest (or any desired) `log_id` via `bug.set_tree_id`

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
