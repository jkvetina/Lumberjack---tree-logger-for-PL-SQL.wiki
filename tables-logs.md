# `logs` table

Source code: [`logs`](../blob/master/tables/logs.sql)

Description of main table with daily partitions based on `create_at` column.

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :------ |
|  1 | `log_id`                         | NUMBER           | Y | Y | Log ID generated from `LOG_ID` sequence |
|  2 | `log_parent`                     | NUMBER           | Y |  | Parent log record; dont use FK to avoid deadlocks |
|  3 | `user_id`                        | VARCHAR2(30)     | Y |  | User ID |
|  4 | `app_id`                         | NUMBER(4)        | Y |  | APEX Application ID |
|  5 | `page_id`                        | NUMBER(6)        | Y |  | APEX Application PAGE ID |
|  6 | `flag`                           | CHAR(1)          | Y |  | Type of error listed in `tree` package specification; FK missing for performance reasons |
|  7 | `action_name`                    | VARCHAR2(32)     | Y |  | Action name to distinguish position in module or use it as warning/error names |
|  8 | `module_name`                    | VARCHAR2(64)     | Y |  | Module name (procedure or function name) |
|  9 | `module_line`                    | NUMBER(8)        | Y |  | Line in the module |
| 10 | `arguments`                      | VARCHAR2(1000)   | Y |  | Arguments passed to module |
| 11 | `message`                        | VARCHAR2(4000)   | Y |  | Formatted call stack, error stack or query with DML error |
| 12 | `session_id`                     | NUMBER           | Y |  | Session id from `sessions` table |
| 13 | `timer`                          | VARCHAR2(15)     | Y |  | Timer for current row in seconds |
| 14 | `created_at`                     | TIMESTAMP        | Y |  | Timestamp of creation |
<!-- END -->

<br />



#### `logs.log_id`, `logs.log_parent` - to build the tree structure

`logs.log_id` is generated via [`log_id`](../blob/master/sequences/log_id.sql) sequence.

`logs.log_parent` is referencing current caller to visualize log records as a tree.

You dont need to worry about `logs.log_parent` value, it is retrieved automatically based on current callstack
using private `tree.map_modules` and `tree.map_actions` arrays.

> Set is done by [`tree.update_map`](./packages-tree.update_map).\
> Get is done by [`tree.get_caller`](./packages-tree.get_caller) function (resp. procedure with `OUT` parameters).

<br />



#### `logs.app_id`, `logs.page_id` - APEX app and page info

`logs.app_id` is your APEX application id, if available, retrieved by [`sess.get_app_id`](./packages-sess.get_app_id).

`logs.page_id` is your APEX page id retrieved by [`sess.get_page_id`](./packages-sess.get_page_id).

<br />



#### `logs.user_id` - APEX or `SYS_CONTEXT` or DB user id

`logs.user_id` is your APEX user id or `SYS_CONTEXT` or database user retrieved by [`sess.get_user_id`](./packages-sess.get_user_id).

<br />



#### `logs.flag` - available flags

Different flags are used to distinguish different types of logs.\
You can change or add new flags in [`tree`](../blob/master/packages/tree.spec.sql) package specification.\
Every flag has its own `tree.log_*` modules.

> Logging can be adjusted per flag, see [`logs_setup`](./tables-logs_setup) table.

<br />



### Available flags

|  Flag | Module name | Function | Procedure | Description | Action name |
| :---: | :---------- | :------: | :-------: | :---------- | :---------: |
|   `M` | [`tree.log_module`](./packages-tree.log_module)   | Y | Y | Called at start of you every procedure |  |
|   `A` | [`tree.log_action`](./packages-tree.log_action)   | Y | Y | To distinguish different parts of longer modules | Y |
|   `D` | [`tree.log_debug`](./packages-tree.log_debug)     | Y | Y | To store any debug info |  |
|   `I` | [`tree.log_context`](./packages-tree.log_context)<br />[`tree.log_userenv`](./packages-tree.log_userenv)<br />[`tree.log_cgi`](./packages-tree.log_cgi)                                  | Y | Y | To store various enviroment variables |  |
|   `R` | [`tree.log_result`](./packages-tree.log_result)   | Y | Y | To store your calculation results |  |
|   `W` | [`tree.log_warning`](./packages-tree.log_warning) | Y | Y | To store warning with optional action_name | Y |
|   `E` | [`tree.log_error`](./packages-tree.log_error)     | Y | Y | To store error with optional action_name | Y |
|   `L` | [`tree.log_progress`](./packages-tree.log_progress) |  | Y | To store progress of long operations |  |
|   `S` | [`tree.log_scheduler`](./packages-tree.log_scheduler) | Y | Y | To flag current `log_id` for `DBMS_SCHEDULER` |  |
|   `X` | [`tree.log_module`](./packages-tree.log_module)*  | Y | Y | To mark `sess` package calls with special flag |  |
|   `P` | [`tree.log_module`](./packages-tree.log_module)*  | Y | Y | To store assigned profiler_id | Y |

<br />
