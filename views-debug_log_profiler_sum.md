# `debug_log_profiler_sum` view

Repository: [`debug_log_profiler_sum`](../blob/master/views/debug_log_profiler_sum.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
CREATE OR REPLACE VIEW debug_log_profiler_sum AS
SELECT
    p.name,
    p.module_name,
    p.module_type,
    p.overload,
    p.total_time,
    ROUND(p.total_time / SUM(p.total_time) OVER() * 100, 2) AS module_perc
FROM (
    SELECT
        p.name,
        m.name              AS module_name,
        m.type              AS module_type,
        m.overload,
        SUM(p.total_time)   AS total_time
    FROM debug_log_profiler p
    LEFT JOIN debug_log_modules m
        ON m.object_name    = p.name
        AND m.object_type   = p.type
        AND p.line          BETWEEN m.start_line AND m.end_line
    WHERE p.total_time      > 0
    GROUP BY p.name, m.name, m.type, m.overload
) p
ORDER BY total_time DESC, p.name, p.module_name, p.overload;
```
<!-- END -->
</p></details>
<br />



#### View description

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :------ |
|  1 | NAME                           | VARCHAR2(128)    | N | N | Object/package name |
|  2 | MODULE_NAME                    | VARCHAR2(128)    | N | N | Name of module (function/procedure) |
|  3 | MODULE_TYPE                    | VARCHAR2(18)     | N | N | Module type |
|  4 | OVERLOAD                       | NUMBER           | N | N | Overload ID |
|  5 | TOTAL_TIME                     | NUMBER           | N | N | Time spent on module |
|  6 | MODULE_PERC                    | NUMBER           | N | N | Percentage of total time spent on module |
<!-- END -->
<br />

