# `debug_log` table

Source code: [`debug_log`](../blob/master/tables/debug_log.sql)

Description of main table with daily partitions based on `create_at` column.

| ID | Column name                    | Data type        | NN | PK | Comment |
| -: | :----------------------------- | :--------------- | -- | -- | :------ |
|  1 | `log_id`                       | NUMBER           | Y | Y | Error ID generated from sequence `log_id` |
|  2 | `log_parent`                   | NUMBER           | N | N | Parent error to easily create tree; dont use FK to avoid deadlocks |
|  3 | `app_id`                       | NUMBER(4)        | N | N | APEX Application ID |
|  4 | `page_id`                      | NUMBER(6)        | N | N | APEX Application PAGE ID |
|  5 | `user_id`                      | VARCHAR2(30)     | Y | N | User ID |
|  6 | `flag`                         | CHAR(1)          | Y | N | Type of error listed in `err` package specification; FK missing for performance reasons |
|  7 | `action_name`                  | VARCHAR2(32)     | Y | N | Action name to distinguish position in module or warning and error names |
|  8 | `module_name`                  | VARCHAR2(64)     | Y | N | Module name (procedure or function name) |
|  9 | `module_line`                  | NUMBER(8)        | Y | N | Line in the module |
| 10 | `module_depth`                 | NUMBER(4)        | Y | N | Depth of module in callstack |
| 11 | `arguments`                    | VARCHAR2(2000)   | N | N | Arguments passed to module |
| 12 | `message`                      | VARCHAR2(4000)   | N | N | Formatted call stack, error stack or query with DML error |
| 13 | `context_a`                    | VARCHAR2(30)     | N | N | Your APP context; use more descriptive name |
| 14 | `context_b`                    | VARCHAR2(30)     | N | N | Your APP context |
| 15 | `context_c`                    | VARCHAR2(30)     | N | N | Your APP context |
| 16 | `scheduler_name`               | VARCHAR2(30)     | N | N | Scheduler name when log was initiated from `DBMS_SCHEDULER` |
| 17 | `scheduler_id`                 | NUMBER           | N | N | Scheduler ID to track down details |
| 18 | `session_db`                   | NUMBER           | N | N | Database session ID |
| 19 | `session_apex`                 | NUMBER           | N | N | APEX session ID |
| 20 | `scn`                          | NUMBER           | N | N | System change number |
| 21 | `timer`                        | VARCHAR2(15)     | N | N | Timer for current row in seconds |
| 22 | `created_at`                   | TIMESTAMP        | Y | N | Timestamp of creation |

<br />



#### `debug_log.log_id`, `debug_log.log_parent` - to build the tree structure

`debug_log.log_id` is generated via [`log_id`](../blob/master/sequences/log_id.sql) sequence.

`debug_log.log_parent` is referencing current caller to visualize log records as a tree.

You dont need to worry about `debug_log.log_parent` value, it is retrieved automatically based on current callstack
using private `bug.map_modules` and `bug.map_actions` arrays.

> Set is done by [`bug.set_caller_module`](./packages-bug.set_caller_module) and [`bug.set_caller_action`](./packages-bug.set_caller_action) procedures.\
> Get is done by [`bug.get_caller_info`](./packages-bug.get_caller_info) function (resp. procedure with OUT parameters).

<br />



#### `debug_log.app_id`, `debug_log.page_id` - APEX app and page info

`debug_log.app_id` is your APEX application id, if available, retrieved by [`ctx.get_app_id`](./packages-ctx.get_app_id).

`debug_log.page_id` is your APEX page id retrieved by [`ctx.get_page_id`](./packages-ctx.get_page_id).

<br />



#### `debug_log.user_id` - APEX or `SYS_CONTEXT` or DB user id

`debug_log.user_id` is your APEX user id or `SYS_CONTEXT` or database user retrieved by [`ctx.get_user_id`](./packages-ctx.get_user_id).

<br />



#### `debug_log.flag` - available flags

Different flags are used to distinguish different types of logs.\
You can change or add new flags in [`bug`](../blob/master/packages/bug.spec.sql) package specification.\
Every flag has its own `bug.log_*` modules.

> Logging can be adjusted per flag, see [`debug_log_tracking`](./tables-debug_log_tracking) table.

|  Flag | Module name | Function | Procedure | Description | Action name |
| :---: | :---------- | :------: | :-------: | :---------- | :---------: |
|   `M` | [`bug.log_module`](./packages-bug.log_module)   | Y | Y | Called at start of you every procedure |  |
|   `A` | [`bug.log_action`](./packages-bug.log_action)   | Y | Y | To distinguish different parts of longer modules | Y |
|   `D` | [`bug.log_debug`](./packages-bug.log_debug)     | Y | Y | To store any debug info |  |
|   `I` | [`bug.log_context`](./packages-bug.log_context)<br />[`bug.log_userenv`](./packages-bug.log_userenv)<br />[`bug.log_cgi`](./packages-bug.log_cgi)                                  | Y | Y | To store various enviroment variables |  |
|   `R` | [`bug.log_result`](./packages-bug.log_result)   | Y | Y | To store your calculation results |  |
|   `W` | [`bug.log_warning`](./packages-bug.log_warning) | Y | Y | To store warning with optional action_name | Y |
|   `E` | [`bug.log_error`](./packages-bug.log_error)     | Y | Y | To store error with optional action_name | Y |
|   `L` | [`bug.update_progress`](./packages-bug.update_progress) |  | Y | To store progress of long operations |  |



<br />
