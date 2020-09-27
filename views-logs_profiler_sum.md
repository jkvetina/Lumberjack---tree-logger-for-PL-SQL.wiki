# `logs_profiler_sum` view

Repository: [`logs_profiler_sum`](../blob/master/views/logs_profiler_sum.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
CREATE OR REPLACE VIEW logs_profiler_sum AS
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
        p.name                  AS package_name,
        NVL(m.module_name, '-') AS module_name,
        m.module_type,
        m.overload,
        SUM(p.total_calls)      AS total_calls,
        SUM(p.total_time)       AS total_time
    FROM logs_profiler p
    LEFT JOIN logs_modules m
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

Check [`logs_profiler`](./views-logs_profiler) for examples.

<br  />



#### View description

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :------ |
|  1 | `package_name`                   | VARCHAR2(128)    | Y | Package name |
|  2 | `module_name`                    | VARCHAR2(128)    | Y | Module name |
|  3 | `module_type`                    | VARCHAR2(18)     | Y | Module type (function/procedure) |
|  4 | `overload`                       | NUMBER           | Y | Overload ID |
|  5 | `total_calls`                    | NUMBER           | Y | Number of occurences/calls |
|  6 | `total_time`                     | NUMBER           | Y | Time spent on module |
|  7 | `module_perc`                    | NUMBER           | Y | Percentage of total time spent on module |
<!-- END -->
<br />

