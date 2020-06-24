# `debug_log_tracking` table

Source code: [`debug_log_tracking`](../blob/master/tables/debug_log_tracking.sql)

Description of table which is used to adjust what is logged and what not.

| ID | Column name                    | Data type        | NN | PK | Comment |
| -: | :----------------------------- | :--------------- | -- | -- | :------ |
|  1 | `user_id`                      | VARCHAR2(30)     | Y | Y | User ID; % for any user |
|  2 | `module_name`                  | VARCHAR2(30)     | Y | Y | Module name in LOGS table; % for any module |
|  3 | `flag`                         | CHAR(1)          | Y | Y | Flag used in LOGS table; % for any flag |
|  4 | `track`                        | CHAR(1)          | Y | N | Y = track; N = dont track; Y > N |

You can adjust tracking for specific users, flags and/or modules by using blacklisted or whitelisted records.\
Whitelisted row (`track = "Y"`) precedes blacklisted (`track = "N"`) row and you can use "`%`" as LIKE in SQL.

<br />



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
