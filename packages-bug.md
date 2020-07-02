# `bug`

Source code: [`bug`](../blob/master/packages/bug.spec.sql)

<br />



### Basic functionality

Best way to start is with [`debug_log`](./tables-debug_log) table.

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`bug.log_module`](./packages-bug.log_module)   | Y | Y | Used at start of your every module |
| [`bug.log_action`](./packages-bug.log_action)   | Y | Y | Used in longer modules or to highlight something in log |
| [`bug.log_debug`](./packages-bug.log_debug)     | Y | Y | Used for any debug info |
| [`bug.log_result`](./packages-bug.log_result)   | Y | Y | Used to store results of your calculations |
| [`bug.log_warning`](./packages-bug.log_warning) | Y | Y | Used to log warning messages with callstacks attached |
| [`bug.log_error`](./packages-bug.log_error)     | Y | Y | Used to store errors with callstacks attached |
| [`bug.raise_error`](./packages-bug.raise_error) |   | Y | Used to log error and raise exception |

<br />



### Tracking time and progress of long operations

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`bug.update_timer`](./packages-bug.update_timer)  |  | Y | Track time for current module/action or selected log record |
| [`bug.log_progress`](./packages-bug.log_progress)  |  | Y | Track long operations progress with single call |

<br />



### Logging environment variables

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`bug.log_context`](./packages-bug.log_context)           | Y | Y | Logging `SYS_CONTEXT` values with `LIKE` filter |
| [`bug.log_nls`](./packages-bug.log_userenv)               | Y | Y | Logging `NLS` settings for current session |
| [`bug.log_userenv`](./packages-bug.log_userenv)           | Y | Y | Logging `USERENV` values with `LIKE` filter |
| [`bug.log_apex_items`](./packages-bug.log_apex_items)     | Y | Y | Logging APEX items for selected/current page |
| [`bug.log_apex_globals`](./packages-bug.log_apex_globals) | Y | Y | Logging APEX global items for current app |

<br />



### Logging large objects

Best way to start is with [`debug_log_lobs`](./tables-debug_log_lobs) table.

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`bug.attach_clob`](./packages-bug.attach_clob) |  | Y | Attach `CLOB` or `XMLTYPE` payload to previous log record |
| [`bug.attach_blob`](./packages-bug.attach_blob) |  | Y | Attach `BLOB` payload to previous log record |

<br />



### Linking scheduler to correct `user_id` and `log_id`

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`bug.log_scheduler`](./packages-bug.log_scheduler) | Y |  | Used to link `DBMS_SCHEDULER` calls to this `log_id` |

<br />



### Procedures related to DML error handling

Best way to start is with [`debug_log_dml_errors`](./views-debug_log_dml_errors) view.

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`get_dml_query`](./packages-bug.get_dml_query)                   | Y |   | Creates `MERGE` query for selected `_E$` table and row |
| [`process_dml_errors`](./packages-bug.process_dml_errors)         |   | Y | Maps existing DML errors to proper branches in `debug_log` table |
| [`drop_dml_tables`](./packages-bug.drop_dml_tables)               |   | Y | Drops DML ERR tables |
| [`create_dml_tables`](./packages-bug.create_dml_tables)           |   | Y | Recreates DML ERR tables |
| [`create_dml_errors_view`](./packages-bug.create_dml_errors_view) |   | Y | Recreates `debug_log_dml_errors` view for all `_E$` tables |

<br />
