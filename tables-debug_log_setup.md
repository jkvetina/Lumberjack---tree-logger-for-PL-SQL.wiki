# `debug_log_setup` table

Source code: [`debug_log_setup`](../blob/master/tables/debug_log_setup.sql)

Description of table which is used to adjust what is logged and what not.

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :------ |
|  1 | APP_ID                         | NUMBER(4)        | Y | Y | App ID; 0 for no APEX, -1 for any app |
|  2 | USER_ID                        | VARCHAR2(30)     | Y | Y | User ID; % for any user |
|  3 | MODULE_NAME                    | VARCHAR2(30)     | Y | Y | Module name in debug_log table; % for any module |
|  4 | FLAG                           | CHAR(1)          | Y | Y | Flag used in debug_log table; % for any flag |
|  5 | TRACK                          | CHAR(1)          | Y | N | Y = track; N = dont track; Y > N |
|  6 | PROFILER                       | CHAR(1)          | Y | N | Y = start DBMS_PROFILER |
|  7 | HPROF                          | CHAR(1)          | Y | N | Y = start DBMS_HPROF |
|  8 | COVERAGE                       | CHAR(1)          | Y | N | Y = start DBMS_PLSQL_CODE_COVERAGE |
<!-- END -->

You can adjust tracking for specific users, flags and/or modules by using blacklisted or whitelisted records.\
Whitelisted row (`track = "Y"`) precedes blacklisted (`track = "N"`) row and you can use "`%`" as LIKE in SQL.

<br />



#### `debug_log_setup.user_id`

User id with `%` as possible wild flag (`LIKE` clause).

<br />



#### `debug_log_setup.module_name`

Module name (package.procedure/function) with `%` as possible wild flag (`LIKE` clause).

<br />



#### `debug_log_setup.flag`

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
