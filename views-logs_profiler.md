# `debug_log_profiler` view

Repository: [`debug_log_profiler`](../blob/master/views/debug_log_profiler.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
CREATE OR REPLACE VIEW debug_log_profiler AS
WITH x AS (
    SELECT
        MAX(CASE e.action_name WHEN 'START_PROFILER' THEN TO_NUMBER(e.arguments) END) AS profiler_id,
        MAX(CASE e.action_name WHEN 'START_COVERAGE' THEN TO_NUMBER(e.arguments) END) AS coverage_id
    FROM (
        SELECT e.action_name, e.flag, e.arguments
        FROM debug_log e
        CONNECT BY PRIOR e.log_id   = e.log_parent
        START WITH e.log_id         = bug.get_tree_id()
    ) e
    WHERE e.flag = 'P'  -- bug.flag_profiler
)
SELECT
    s.name,
    s.type,
    s.line,
    m.module_name,
    m.module_type,
    m.overload,
    d.total_occur       AS total_calls,
    d.total_time,
    d.max_time,
    b.block,
    b.col,
    b.covered,
    s.text              AS source_line,
    x.profiler_id,
    x.coverage_id
FROM plsql_profiler_units p
JOIN plsql_profiler_data d
    ON p.runid          = d.runid
    AND p.unit_number   = d.unit_number
JOIN user_source s
    ON s.name           = p.unit_name
    AND s.type          = p.unit_type
    AND s.line          = d.line#
CROSS JOIN x
LEFT JOIN debug_log_modules m
    ON m.package_name   = s.name
    AND s.type          = 'PACKAGE BODY'
    AND s.line          BETWEEN m.body_start AND m.body_end
LEFT JOIN dbmspcc_units c
    ON  c.name          = s.name
    AND c.type          = s.type
    AND c.run_id        = x.coverage_id
LEFT JOIN dbmspcc_blocks b
    ON  b.run_id        = c.run_id
    AND b.object_id     = c.object_id
    AND b.line          = s.line
WHERE p.runid           = x.profiler_id
    AND p.unit_owner    = USER;
```
<!-- END -->
</p></details>
<br />



#### View description

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :------ |
|  1 | NAME                           | VARCHAR2(128)    | N | N | Object name |
|  2 | TYPE                           | VARCHAR2(12)     | N | N | Object type |
|  3 | LINE                           | NUMBER           | N | N | Line in source code |
|  4 | MODULE_NAME                    | VARCHAR2(128)    | N | N |  |
|  5 | MODULE_TYPE                    | VARCHAR2(18)     | N | N |  |
|  6 | OVERLOAD                       | NUMBER           | N | N |  |
|  7 | TOTAL_CALLS                    | NUMBER           | N | N | Number of occurences/calls |
|  8 | TOTAL_TIME                     | NUMBER           | N | N | Time spent on module |
|  9 | MAX_TIME                       | NUMBER           | N | N | Time spent on one iteration |
| 10 | BLOCK                          | NUMBER           | N | N | Block from coverage |
| 11 | COL                            | NUMBER           | N | N | Column from source line |
| 12 | COVERED                        | NUMBER(1)        | N | N | Covered flag |
| 13 | SOURCE_LINE                    | VARCHAR2(4000)   | N | N | Source line |
| 14 | PROFILER_ID                    | NUMBER           | N | N | Profiler ID |
| 15 | COVERAGE_ID                    | NUMBER           | N | N | Coverage ID |
<!-- END -->
<br />



### Minimal example

#### 1) create profiler request

Start `DBMS_PROFILER` and `DBMS_PLSQL_CODE_COVERAGE` for user_id `JKVETINA` when `ctx.init` procedure is called.

Profiling starts when `bug.log_module` is called from `ctx.init` and it ends when `bug.update_timer` is called for this event.

| User_id  | Module_name | Flag | Track | Profiler | Coverage |
| :------- | :---------- | :--: | :---: | :------: | :------: |
| `JKVETINA` | `CTX.INIT` | `%` | `Y` | `Y` | `Y` |

```sql
INSERT INTO debug_log_setup (user_id, module_name, flag, track, profiler, hprof, coverage)
VALUES (
    'JKVETINA', 'CTX.INIT', '%', 'Y', 'Y', 'N', 'Y'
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
    bug.log_module('PROFILER_DEMO');
    --
    ctx.init();                            -- selected trigger for profiler
    ctx.set_user_id('JKVETINA');           -- optional
    --
    NULL;                                  -- your code
    --
    bug.update_timer();                    -- this is important, it stops profiler
    bug.set_tree_id(bug.get_root_id());    -- to prepare debug_log* views
END;
/
```


#### 4) check collected data

Check summary view [`debug_log_profiler_sum`](./views-debug_log_profiler_sum).

```sql
SELECT p.*
FROM debug_log_profiler_sum p
ORDER BY p.total_time DESC, p.package_name, p.module_name, p.overload;
```

```sql
SELECT p.*
FROM debug_log_profiler p
ORDER BY 1, 2, 3;
```

<br />
