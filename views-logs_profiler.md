# `logs_profiler` view

Repository: [`logs_profiler`](../blob/master/views/logs_profiler.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
CREATE OR REPLACE VIEW logs_profiler AS
SELECT
    s.name,
    s.type,
    s.line,
    m.module_name,
    m.module_type,
    m.overload,
    d.total_occur,
    d.total_time,
    d.max_time,
    b.block,
    b.col,
    b.covered,
    s.text              AS source_line
FROM plsql_profiler_data d
JOIN plsql_profiler_units u
    ON u.runid          = d.runid
    AND u.unit_number   = d.unit_number
JOIN user_source s
    ON s.name           = u.unit_name
    AND s.type          = u.unit_type
    AND s.line          = d.line#
LEFT JOIN logs_modules m
    ON m.package_name   = s.name
    AND s.type          = 'PACKAGE BODY'
    AND s.line          BETWEEN m.body_start AND m.body_end
LEFT JOIN dbmspcc_units c
    ON  c.name          = s.name
    AND c.type          = s.type
    AND c.run_id        = tree.get_coverage_id()
LEFT JOIN dbmspcc_blocks b
    ON  b.run_id        = c.run_id
    AND b.object_id     = c.object_id
    AND b.line          = s.line
WHERE u.runid           = tree.get_profiler_id()
    AND u.unit_owner    = USER;
```
<!-- END -->
</p></details>
<br />



#### View description

<!-- TABLE -->
| ID | Column name                    | Data type        | Comment |
| -: | :----------------------------- | :--------------- | :------ |
|  1 | `name`                           | VARCHAR2(128)    | Object name |
|  2 | `type`                           | VARCHAR2(12)     | Object type |
|  3 | `line`                           | NUMBER           | Line in source code |
|  4 | `module_name`                    | VARCHAR2(128)    | Module name |
|  5 | `module_type`                    | VARCHAR2(18)     | Module type (function/procedure) |
|  6 | `overload`                       | NUMBER           | Overload ID |
|  7 | `total_occur`                    | NUMBER           | Number of occurences (called lines) |
|  8 | `total_time`                     | NUMBER           | CPU time spent on module |
|  9 | `max_time`                       | NUMBER           | Time spent on one iteration |
| 10 | `block`                          | NUMBER           | Block from coverage |
| 11 | `col`                            | NUMBER           | Column from source line |
| 12 | `covered`                        | NUMBER(1)        | Covered flag |
| 13 | `source_line`                    | VARCHAR2(4000)   | Source line |
<!-- END -->
<br />



### Minimal example

#### 1) create profiler request

Start `DBMS_PROFILER` and `DBMS_PLSQL_CODE_COVERAGE` for user_id `JKVETINA` when `sess.init` procedure is called.

Profiling starts when `tree.log_module` is called from `sess.init` and it ends when `tree.update_timer` is called for this event.

| User_id  | Module_name | Flag | Track | Profiler | Coverage |
| :------- | :---------- | :--: | :---: | :------: | :------: |
| `JKVETINA` | `SESS.SET_USER_ID` | `%` | `Y` | `Y` | `Y` |

```sql
INSERT INTO logs_setup (user_id, module_name, flag, track, profiler, hprof, coverage)
VALUES (
    'JKVETINA', 'SESS.SET_USER_ID', '%', 'Y', 'Y', 'N', 'Y'
);
```


#### 2) make sure PROFILER is active

```sql
BEGIN
    recompile (
        in_filter_type      => '%',
        in_ccflags          => 'PROFILER_INSTALLED:TRUE',
        in_invalid_only     => 'N'
    );
END;
/
```


#### 3) run your code

It can be run manually, or within your app or even via job/scheduler.

```sql
BEGIN
    tree.log_module('PROFILER_DEMO');
    --
    sess.set_user_id('JKVETINA');           -- selected trigger for profiler
    --
    NULL;                                  -- your code
    --
    tree.update_timer();                    -- this is important, it stops profiler
    tree.set_tree_id(tree.get_root_id());    -- to prepare logs* views
END;
/
```


#### 4) check collected data

Check summary view [`logs_profiler_sum`](./views-logs_profiler_sum).

```sql
SELECT p.*
FROM logs_profiler_sum p
ORDER BY p.total_time DESC, p.package_name, p.module_name, p.overload;
```

```sql
SELECT p.*
FROM logs_profiler p
ORDER BY 1, 2, 3;
```

<br />
