# `logs_modules` materialized view

Repository: [`logs_modules`](../blob/master/views/logs_modules.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
;
```
<!-- END -->
</p></details>
<br />

Find package modules (procedures and functions) and their boundaries (start-end lines).

<br />



#### Refresh view

```sql
BEGIN
    DBMS_SNAPSHOT.REFRESH(tree.view_logs_modules);
END;
/
```

<br />



#### View description

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :------ |
|  1 | `package_name`                   | VARCHAR2(128)    | Y | Package name |
|  2 | `module_name`                    | VARCHAR2(128)    | Y | Module name |
|  3 | `module_type`                    | VARCHAR2(18)     | Y | Module type |
|  4 | `overload`                       | NUMBER           | Y | Overload ID |
|  5 | `spec_start`                     | NUMBER           | Y | Module start in specification |
|  6 | `spec_end`                       | NUMBER           | Y | Module end in specification |
|  7 | `spec_lines`                     | NUMBER           | Y | Lines in specification |
|  8 | `body_start`                     | NUMBER           | Y | Module start in body |
|  9 | `body_end`                       | NUMBER           | Y | Module end in body |
| 10 | `body_lines`                     | NUMBER           | Y | Lines in body |
| 11 | `private`                        | CHAR(1)          | Y | Flag for private procedures |
| 12 | `args_in`                        | NUMBER           | Y | Number of IN arguments |
| 13 | `args_out`                       | NUMBER           | Y | Number of OUT arguments |
| 14 | `comment_`                       | VARCHAR2(4000)   | Y | Description for package spec |
| 15 | `group_line`                     | NUMBER           | Y | Group ID for blocks in Wiki |
| 16 | `f_id`                           | NUMBER           | Y | Overload ID for F/P clone |
<!-- END -->
<br />



### Example

```sql
SELECT m.*
FROM logs_modules m
WHERE m.object_name = 'TREE';
```

| Module Name | Type | Overload | Spec Start | Spec End | Body Start | Body End |
| :---------- | :--- | -------: | ---------: | -------: | ---------: | -------: |
| LOG_MODULE | FUNCTION     | 1 | 183 | 193 | 316 | 333 |
| LOG_MODULE | PROCEDURE    | 2 | 200 | 209 | 337 | 359 |
| LOG_MODULE | PROCEDURE    | 3 | 216 | 223 | 363 | 391 |
| LOG_ACTION | FUNCTION     | 1 | 225 | 236 | 395 | 413 |
| LOG_ACTION | PROCEDURE    | 2 | 243 | 253 | 417 | 441 |

<br />
