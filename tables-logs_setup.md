# `logs_setup` table

Source code: [`logs_setup`](../blob/master/tables/logs_setup.sql)

Description of table which is used to adjust what is logged and what not.

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :------ |
|  1 | APP_ID                         | NUMBER(4)        | N | N | App ID; `0` for no APEX, `NULL` for any app |
|  2 | PAGE_ID                        | NUMBER(6)        | N | N | APEX page ID; `NULL` for any page |
|  3 | USER_ID                        | VARCHAR2(30)     | N | N | User ID; `NULL` or `%` for any user |
|  4 | FLAG                           | CHAR(1)          | N | N | Flag to differentiate logs; `NULL` for any flag |
|  5 | MODULE_NAME                    | VARCHAR2(30)     | N | N | Module name; `NULL` for any module |
|  6 | TRACK                          | CHAR(1)          | Y | N | `Y` = track; `N` = dont track; `Y` > `N` |
|  7 | PROFILER                       | CHAR(1)          | Y | N | `Y` = start DBMS_PROFILER |
<!-- END -->

You can adjust tracking for specific users, flags and/or modules by using blacklisted or whitelisted records.\
Whitelisted row (`track = "Y"`) precedes blacklisted (`track = "N"`) row and you can use "`%`" as LIKE in SQL.

<br />



#### `logs_setup.user_id`

User id with `%` as possible wild flag (`LIKE` clause).

<br />



#### `logs_setup.module_name`

Module name (package.procedure/function) with `%` as possible wild flag (`LIKE` clause).

<br />



#### `logs_setup.flag`

Flag from `bug` package specification with `%` as possible wild flag (`LIKE` clause).

<br />



### Data examples

#### Log specific flag only for some users

| User_id  | Module_name | Flag | Track | Description |
| :------- | :---------- | :--: | :---: | :---------- |
| `%`      | `%`         | `D`  |  `N`  | Ignore `D` flagged logs for all users and all modules |
| `USER_A` | `%`         | `D`  |  `Y`  | Store `D` logs for `USER_A` |
| `USER_B` | `%`         | `D`  |  `Y`  | Store `D` logs for `USER_B` |

<br />



#### Log specific flag only for some modules

| User_id  | Module_name | Flag | Track | Description |
| :------- | :---------- | :--: | :---: | :---------- |
| `%`      | `%`         | `D`  |  `N`  | Ignore `D` flagged logs for all users and all modules |
| `%`      | `APP.%`     | `D`  |  `Y`  | Store `D` logs from `APP` package |

<br />
