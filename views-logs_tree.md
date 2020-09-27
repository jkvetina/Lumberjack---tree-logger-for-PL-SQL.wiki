# `logs_tree` view

Repository: [`logs_tree`](../blob/master/views/logs_tree.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
CREATE OR REPLACE VIEW logs_tree AS
SELECT
    e.log_id,
    e.log_parent,
    e.user_id,
    e.app_id,
    e.page_id,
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
| ID | Column name                    | Data type        | NN  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :------ |
|  1 | `log_id`                         | NUMBER           | Y | Log ID generated from `LOG_ID` sequence |
|  2 | `log_parent`                     | NUMBER           | Y | Parent log record; dont use FK to avoid deadlocks |
|  3 | `user_id`                        | VARCHAR2(30)     | Y | User ID |
|  4 | `app_id`                         | NUMBER(4)        | Y | APEX Application ID |
|  5 | `page_id`                        | NUMBER(6)        | Y | APEX Application PAGE ID |
|  6 | `flag`                           | CHAR(1)          | Y | Type of error listed in `tree` package specification; FK missing for performance reasons |
|  7 | `action_name`                    | VARCHAR2(32)     | Y | Action name to distinguish position in module or use it as warning/error names |
|  8 | `module_name`                    | VARCHAR2(4000)   | Y | Module name (procedure or function name) |
|  9 | `line`                           | NUMBER(8)        | Y | Line in the module |
| 10 | `arguments`                      | VARCHAR2(1000)   | Y | Arguments passed to module |
| 11 | `message`                        | VARCHAR2(4000)   | Y | Formatted call stack, error stack or query with DML error |
| 12 | `session_id`                     | NUMBER           | Y | Session id from `sessions` table |
| 13 | `timer`                          | VARCHAR2(15)     | Y | Timer for current row in seconds |
| 14 | `created_at`                     | TIMESTAMP        | Y | Timestamp of creation |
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
