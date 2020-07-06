# `debug_log_modules` view

Repository: [`debug_log_modules`](../blob/master/views/debug_log_modules.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
CREATE OR REPLACE VIEW debug_log_modules AS
WITH p AS (
    SELECT
        i.object_name,
        i.object_type,
        i.name,
        i.type,
        ROW_NUMBER() OVER (PARTITION BY i.object_name, i.object_type, i.name ORDER BY i.line)   AS overload,
        i.line                                                                                  AS start_line,
        LEAD(i.line) OVER (PARTITION BY i.object_name, i.object_type ORDER BY i.line) - 1       AS end_line
    FROM user_identifiers i
    JOIN user_source s
        ON s.name       = i.object_name
        AND s.type      = i.object_type
        AND s.line      = i.line
    WHERE i.type        IN ('PROCEDURE', 'FUNCTION')
        AND i.usage     = CASE s.type WHEN 'PACKAGE BODY' THEN 'DEFINITION' ELSE 'DECLARATION' END
)
SELECT
    p.object_name,
    p.object_type,
    p.name,
    p.type,
    p.overload,
    p.start_line,
    MAX(s.line)                 AS end_line,
    MAX(s.line) - p.start_line  AS lines
FROM p
LEFT JOIN (
    SELECT s.name, MAX(s.line) - 1 AS last_line
    FROM user_source s
    WHERE s.text LIKE 'BEGIN%'  -- package block
    GROUP BY s.name
) b
    ON b.name = p.object_name
LEFT JOIN user_source s
    ON s.line   > p.start_line
    AND s.line  <= COALESCE(p.end_line, b.last_line, 999999)
    AND REGEXP_LIKE(UPPER(s.text), '^\s*END(\s+' || p.name || ')?\s*;', 'i')  -- find module end
GROUP BY p.object_name, p.object_type, p.name, p.type, p.overload, p.start_line, p.end_line
ORDER BY p.object_name, p.object_type, p.start_line;
```
<!-- END -->
</p></details>
<br />



#### View description

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :------ |
|  1 | OBJECT_NAME                    | VARCHAR2(128)    | Y | N | Object name |
|  2 | OBJECT_TYPE                    | VARCHAR2(12)     | N | N | Object type |
|  3 | NAME                           | VARCHAR2(128)    | N | N | Module name |
|  4 | TYPE                           | VARCHAR2(18)     | N | N | Module type |
|  5 | OVERLOAD                       | NUMBER           | N | N | Overload ID |
|  6 | START_LINE                     | NUMBER           | N | N | Module start |
|  7 | END_LINE                       | NUMBER           | N | N | Module end |
|  8 | LINES                          | NUMBER           | N | N | Lines |
<!-- END -->
<br />



### Example

```sql
SELECT
    m.name, m.type, m.overload,
    MAX(CASE m.object_type WHEN 'PACKAGE'       THEN m.start_line END)  AS spec_start,
    MAX(CASE m.object_type WHEN 'PACKAGE'       THEN m.end_line END)    AS spec_end,
    MAX(CASE m.object_type WHEN 'PACKAGE BODY'  THEN m.start_line END)  AS body_start,
    MAX(CASE m.object_type WHEN 'PACKAGE BODY'  THEN m.end_line END)    AS body_end
FROM debug_log_modules m
WHERE m.object_name = 'BUG'
GROUP BY m.object_name, m.name, m.type, m.overload
ORDER BY m.object_name, MIN(m.start_line);
```

| Module Name | Type | Overload | Spec Start | Spec End | Body Start | Body End |
| :---------- | :--- | :------- | ---------: | -------: | ---------: | -------: |
| LOG_MODULE | FUNCTION     | 1 | 183 | 193 | 316 | 333 |
| LOG_MODULE | PROCEDURE    | 2 | 200 | 209 | 337 | 359 |
| LOG_MODULE | PROCEDURE    | 3 | 216 | 223 | 363 | 391 |
| LOG_ACTION | FUNCTION     | 1 | 225 | 236 | 395 | 413 |
| LOG_ACTION | PROCEDURE    | 2 | 243 | 253 | 417 | 441 |

<br />
