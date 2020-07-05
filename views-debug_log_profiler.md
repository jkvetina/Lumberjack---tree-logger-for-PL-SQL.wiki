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
    d.total_occur,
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
|  4 | TOTAL_OCCUR                    | NUMBER           | N | N | Number of occurences |
|  5 | TOTAL_TIME                     | NUMBER           | N | N | Time spent on module |
|  6 | MAX_TIME                       | NUMBER           | N | N | Time spent on one iteration |
|  7 | BLOCK                          | NUMBER           | N | N | Block from coverage |
|  8 | COL                            | NUMBER           | N | N | Column from source line |
|  9 | COVERED                        | NUMBER(1)        | N | N | Covered flag |
| 10 | SOURCE_LINE                    | VARCHAR2(4000)   | N | N | Source line |
| 11 | PROFILER_ID                    | NUMBER           | N | N | Profiler ID |
| 12 | COVERAGE_ID                    | NUMBER           | N | N | Coverage ID |
<!-- END -->
<br />

