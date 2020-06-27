# `debug_log` table

Source code: [`debug_log`](../blob/master/tables/debug_log.sql)

Description of main table with daily partitions based on `create_at` column.

<!-- TABLE -->
<!-- END -->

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
