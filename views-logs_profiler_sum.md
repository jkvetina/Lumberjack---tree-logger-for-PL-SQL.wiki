# `debug_log_profiler_sum` view

Repository: [`debug_log_profiler_sum`](../blob/master/views/debug_log_profiler_sum.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
CREATE OR REPLACE VIEW debug_log_profiler_sum AS
SELECT
    p.package_name,
    p.module_name,
    p.module_type,
    p.overload,
    p.total_calls,
    p.total_time,
    ROUND(p.total_time / SUM(p.total_time) OVER() * 100, 2) AS module_perc
FROM (
    SELECT
        p.name              AS package_name,
        m.module_name,
        m.module_type,
        m.overload,
        SUM(p.total_calls)  AS total_calls,
        SUM(p.total_time)   AS total_time
    FROM debug_log_profiler p
    LEFT JOIN debug_log_modules m
        ON m.package_name   = p.name
        AND p.line          BETWEEN m.body_start AND m.body_end
    WHERE p.total_time      > 0
    GROUP BY p.name, m.module_name, m.module_type, m.overload
) p
ORDER BY total_time DESC, p.package_name, p.module_name, p.overload;
```
<!-- END -->
</p></details>
<br />

Check [`debug_log_profiler`](./views-debug_log_profiler) for examples.

<br  />



#### View description

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :------ |
|  1 | PACKAGE_NAME                   | VARCHAR2(128)    | N | N | Package name |
|  2 | MODULE_NAME                    | VARCHAR2(128)    | N | N | Module name |
|  3 | MODULE_TYPE                    | VARCHAR2(18)     | N | N | Module type (function/procedure) |
|  4 | OVERLOAD                       | NUMBER           | N | N | Overload ID |
|  5 | TOTAL_CALLS                    | NUMBER           | N | N | Number of occurences/calls |
|  6 | TOTAL_TIME                     | NUMBER           | N | N | Time spent on module |
|  7 | MODULE_PERC                    | NUMBER           | N | N | Percentage of total time spent on module |
<!-- END -->
<br />

