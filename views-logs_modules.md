# `logs_modules` view

Repository: [`logs_modules`](../blob/master/views/logs_modules.sql)

<details><summary>Show code</summary><p><!-- VIEW -->

```sql
;
```
<!-- END -->
</p></details>
<br />



#### Refresh view

```sql
BEGIN
    DBMS_SNAPSHOT.REFRESH(bug.view_logs_modules);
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
FROM logs_modules m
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
