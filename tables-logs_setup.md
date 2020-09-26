# `logs_setup` table

Source code: [`logs_setup`](../blob/master/tables/logs_setup.sql)

Description of table which is used to adjust what is logged and what not.

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :------ |
|  1 | `user_id`                        | VARCHAR2(30)     | N | N | User ID; `NULL` or `%` for any user |
|  2 | `app_id`                         | NUMBER(4)        | N | N | App ID; `0` for no APEX, `NULL` for any app |
|  3 | `page_id`                        | NUMBER(6)        | N | N | APEX page ID; `NULL` for any page |
|  4 | `flag`                           | CHAR(1)          | N | N | Flag to differentiate logs; `NULL` for any flag |
|  5 | `module_name`                    | VARCHAR2(30)     | N | N | Module name; `NULL` for any module |
|  6 | `track`                          | CHAR(1)          | Y | N | `Y` = track; `N` = dont track; `Y` > `N` |
|  7 | `profiler`                       | CHAR(1)          | Y | N | `Y` = start DBMS_PROFILER |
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
