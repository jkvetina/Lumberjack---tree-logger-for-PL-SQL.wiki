# `debug_log_modules` view

Repository: [`debug_log_modules`](../blob/master/views/debug_log_modules.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
CREATE MATERIALIZED VIEW debug_log_modules
BUILD IMMEDIATE
REFRESH COMPLETE ON DEMAND
AS
SELECT
    p.object_name AS package_name,
    p.module_name,
    p.module_type,
    p.overload,
    MIN(CASE p.object_type WHEN 'PACKAGE'       THEN p.start_line END)              AS spec_start,
    MIN(CASE p.object_type WHEN 'PACKAGE'       THEN s.line END)                    AS spec_end,
    MIN(CASE p.object_type WHEN 'PACKAGE'       THEN s.line - p.start_line + 1 END) AS spec_lines,
    MAX(CASE p.object_type WHEN 'PACKAGE BODY'  THEN p.start_line END)              AS body_start,
    MAX(CASE p.object_type WHEN 'PACKAGE BODY'  THEN s.line END)                    AS body_end,
    MAX(CASE p.object_type WHEN 'PACKAGE BODY'  THEN s.line - p.start_line + 1 END) AS body_lines
FROM (
    SELECT
        i.object_name,
        i.object_type,
        i.name          AS module_name,
        i.type          AS module_type,
        ROW_NUMBER() OVER (PARTITION BY i.object_name, i.object_type, i.name ORDER BY i.line)   AS overload,
        i.line                                                                                  AS start_line,
        LEAD(i.line) OVER (PARTITION BY i.object_name, i.object_type ORDER BY i.line) - 1       AS end_line
    FROM user_identifiers i
    JOIN user_source s
        ON s.name           = i.object_name
        AND s.type          = i.object_type
        AND s.line          = i.line
    WHERE i.type            IN ('PROCEDURE', 'FUNCTION')
        AND i.object_type   IN ('PACKAGE', 'PACKAGE BODY')
        AND i.usage         = CASE s.type WHEN 'PACKAGE BODY' THEN 'DEFINITION' ELSE 'DECLARATION' END
) p
LEFT JOIN (
    SELECT s.name, s.type, MAX(s.line) - 1 AS last_line
    FROM user_source s
    WHERE s.text        LIKE 'BEGIN%'  -- package block
        AND s.type      IN ('PACKAGE', 'PACKAGE BODY')
    GROUP BY s.name, s.type
) b
    ON b.name   = p.object_name
    AND b.type  = p.object_type
LEFT JOIN user_source s
    ON s.name   = p.object_name
    AND s.type  = p.object_type
    AND s.line  BETWEEN p.start_line AND COALESCE(p.end_line, b.last_line, 999999)
    AND (
        (s.type = 'PACKAGE BODY' AND REGEXP_LIKE(UPPER(s.text), '^\s*END(\s+' || p.module_name || ')?\s*;')) OR
        (s.type = 'PACKAGE'      AND REGEXP_LIKE(UPPER(s.text), ';'))
    )
GROUP BY p.object_name, p.module_name, p.module_type, p.overload;
```
<!-- END -->
</p></details>
<br />



#### Refresh view

```sql
BEGIN
    DBMS_SNAPSHOT.REFRESH('DEBUG_LOG_MODULES');
END;
/
```

<br />



#### View description

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :------ |
|  1 | PACKAGE_NAME                   | VARCHAR2(128)    | Y | N | Package name |
|  2 | MODULE_NAME                    | VARCHAR2(128)    | N | N | Module name |
|  3 | MODULE_TYPE                    | VARCHAR2(18)     | N | N | Module type |
|  4 | OVERLOAD                       | NUMBER           | N | N | Overload ID |
|  5 | SPEC_START                     | NUMBER           | N | N | Module start in specification |
|  6 | SPEC_END                       | NUMBER           | N | N | Module end in specification |
|  7 | SPEC_LINES                     | NUMBER           | N | N | Lines in specification |
|  8 | BODY_START                     | NUMBER           | N | N | Module start in body |
|  9 | BODY_END                       | NUMBER           | N | N | Module end in body |
| 10 | BODY_LINES                     | NUMBER           | N | N | Lines in body |
| 11 | PRIVATE                        | CHAR(1)          | N | N | Flag for private procedures |
| 12 | ARGS_IN                        | NUMBER           | N | N | Number of IN arguments |
| 13 | ARGS_OUT                       | NUMBER           | N | N | Number of OUT arguments |
| 14 | COMMENT_                       | VARCHAR2(4000)   | N | N | Description for package spec |
| 15 | GROUP_LINE                     | NUMBER           | N | N | Group ID for blocks in Wiki |
| 16 | F_ID                           | NUMBER           | N | N | Overload ID for F/P clone |
<!-- END -->
<br />



### Example

```sql
SELECT m.*
FROM debug_log_modules m
WHERE m.object_name = 'BUG';
```

| Module Name | Type | Overload | Spec Start | Spec End | Body Start | Body End |
| :---------- | :--- | -------: | ---------: | -------: | ---------: | -------: |
| LOG_MODULE | FUNCTION     | 1 | 183 | 193 | 316 | 333 |
| LOG_MODULE | PROCEDURE    | 2 | 200 | 209 | 337 | 359 |
| LOG_MODULE | PROCEDURE    | 3 | 216 | 223 | 363 | 391 |
| LOG_ACTION | FUNCTION     | 1 | 225 | 236 | 395 | 413 |
| LOG_ACTION | PROCEDURE    | 2 | 243 | 253 | 417 | 441 |

<br />
