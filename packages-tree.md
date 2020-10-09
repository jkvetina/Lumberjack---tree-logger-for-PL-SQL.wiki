# `tree` package

Source code: [`packages/tree.spec.sql`](../blob/master/packages/tree.spec.sql), [`packages/tree.sql`](../blob/master/packages/tree.sql)

<br />



### Introduction

Best way to start is with [`logs`](./tables-logs) table.


<br />



### Basic functionality

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`log_module`](./packages-tree.log_module)&nbsp;<sup title="Overload"></sup> | F + P | 8 | 18 | Main function called at the very start of every app module (procedure, function) |
| [`log_action`](./packages-tree.log_action)&nbsp;<sup title="Overload"></sup> | F + P | 9 | 19 | Main function used as marker in longer modules; make sure to call `log_module` first |
| [`log_debug`](./packages-tree.log_debug)&nbsp;<sup title="Overload"></sup> | F + P | 8 | 18 | Store record in log with `D` flag |
| [`log_result`](./packages-tree.log_result)&nbsp;<sup title="Overload"></sup> | F + P | 8 | 18 | Store record in log with `R` flag |
| [`log_warning`](./packages-tree.log_warning)&nbsp;<sup title="Overload"></sup> | F + P | 9 | 19 | Store record in log with `W` flag; pass `action_name` |
| [`log_error`](./packages-tree.log_error)&nbsp;<sup title="Overload"></sup> | F + P | 9 | 19 | Store record in log with `E` flag; pass `action_name` |
| [`raise_error`](./packages-tree.raise_error)&nbsp;<sup title="Overload"></sup> | P | 9 | 35 | Log error and `RAISE` app exception `action_name|log_id`; pass `error_name` for user in action |

<br />



### Tracking time and progress of long operations

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`update_timer`](./packages-tree.update_timer)&nbsp;<sup title="Overload"></sup> | P | 1 | 47 | Update `logs.timer` for current/requested record |
| [`log_progress`](./packages-tree.log_progress)&nbsp;<sup title="Overload"></sup> | P | 1 | 69 | Update/track progress for LONGOPS |

<br />



### Linking scheduler to correct `user_id` and `log_id`

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`log_scheduler`](./packages-tree.log_scheduler)&nbsp;<sup title="Overload"></sup> | F + P | 1 | 12 | Log scheduler call and link its logs to this `log_id` |
| [`start_scheduler`](./packages-tree.start_scheduler)&nbsp;<sup title="Overload"></sup> | P | 4 | 50 | Create and start one time scheduler |

<br />



### Logging large objects

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`attach_clob`](./packages-tree.attach_clob)&nbsp;<sup title="Overload">1</sup> | P | 3 | 19 | Attach `CLOB` to current/requested `log_id` |
| [`attach_clob`](./packages-tree.attach_clob)&nbsp;<sup title="Overload">2</sup> | P | 3 | 19 | Attach `XML` to current/requested `log_id` |
| [`attach_blob`](./packages-tree.attach_blob)&nbsp;<sup title="Overload"></sup> | P | 3 | 19 | Attach `BLOB` to current/requested `log_id` |

<br />



### Procedures related to DML error handling

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_dml_query`](./packages-tree.get_dml_query)&nbsp;<sup title="Overload"></sup> | F | 4 | 94 | Creates `MERGE` query for selected `_E$` table and row |
| [`process_dml_error`](./packages-tree.process_dml_error)&nbsp;<sup title="Overload"></sup> | P | 5 | 36 | Maps existing `DML` errors to proper row in `logs` table |
| [`drop_dml_tables`](./packages-tree.drop_dml_tables)&nbsp;<sup title="Overload"></sup> | P | 1 | 21 | Drop `DML` error tables matching filter |
| [`create_dml_tables`](./packages-tree.create_dml_tables)&nbsp;<sup title="Overload"></sup> | P | 1 | 38 | Recreates `DML` error tables matching filter |
| [`create_dml_errors_view`](./packages-tree.create_dml_errors_view)&nbsp;<sup title="Overload"></sup> | P |  | 68 | Merge all `DML` error tables (`_E$`) into single view |

<br />



### Logging environment variables

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`log_context`](./packages-tree.log_context)&nbsp;<sup title="Overload"></sup> | P | 2 | 26 | Log requested `SYS_CONTEXT` values |
| [`log_nls`](./packages-tree.log_nls)&nbsp;<sup title="Overload"></sup> | P | 1 | 22 | Log session `NLS` parameters |
| [`log_userenv`](./packages-tree.log_userenv)&nbsp;<sup title="Overload"></sup> | P | 1 | 45 | Log `USERENV` values |
| [`log_cgi`](./packages-tree.log_cgi)&nbsp;<sup title="Overload"></sup> | P | 1 | 41 | Log `CGI_ENV` values (when called from web/APEX) |
| [`log_apex_items`](./packages-tree.log_apex_items)&nbsp;<sup title="Overload"></sup> | P | 2 | 31 | Get `APEX` items for selected/current page |
| [`log_apex_globals`](./packages-tree.log_apex_globals)&nbsp;<sup title="Overload"></sup> | P | 1 | 29 | Get `APEX` global/app items |

<br />



### Working with tree

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_log_id`](./packages-tree.get_log_id)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns last `log_id` for any flag |
| [`get_error_id`](./packages-tree.get_error_id)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns last `log_id` for `E` flag |
| [`get_root_id`](./packages-tree.get_root_id)&nbsp;<sup title="Overload"></sup> | F | 1 | 14 | Finds and returns root `log_id` for passed `log_id` |
| [`get_tree_id`](./packages-tree.get_tree_id)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns `log_id` used by `LOGS_TREE` view |
| [`set_tree_id`](./packages-tree.set_tree_id)&nbsp;<sup title="Overload"></sup> | P | 1 | 6 | Set `log_id` for `LOGS_TREE` view |

<br />



### Working with `DBMS_PROFILER`

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`start_profiler`](./packages-tree.start_profiler)&nbsp;<sup title="Overload">1</sup> | P | 1 | 33 | Start profiler (based on trigger in `logs_setup` table) |
| [`start_profiler`](./packages-tree.start_profiler)&nbsp;<sup title="Overload">2</sup> | P | 1 | 24 | Start profiler manually |
| [`stop_profiler`](./packages-tree.stop_profiler)&nbsp;<sup title="Overload"></sup> | P | 1 | 27 | Stop running profiler |
| [`get_profiler_id`](./packages-tree.get_profiler_id)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns `log_id` used by `LOGS_PROFILER` view |
| [`set_profiler_id`](./packages-tree.set_profiler_id)&nbsp;<sup title="Overload"></sup> | P | 1 | 19 | Set `log_id` for `LOGS_PROFILER` view |
| [`get_coverage_id`](./packages-tree.get_coverage_id)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns `log_id` used by `LOGS_PROFILER` view |
| [`set_coverage_id`](./packages-tree.set_coverage_id)&nbsp;<sup title="Overload"></sup> | P | 1 | 19 | Set `log_id` for `LOGS_PROFILER` view |

<br />



### Call stack parsers

| Module name | Type | Private | IN | OUT | Lines | Description |
| :---------- | :--: | :-----: | -: | --: | ----: | :---------- |
| [`get_caller_name`](./packages-tree.get_caller_name)&nbsp;<sup title="Overload"></sup> | F |  | 3 |  | 29 | Returns procedure name which called this function with possible offset |
| [`get_caller__`](./packages-tree.get_caller__)&nbsp;<sup title="Overload"></sup> | P | Y | 3 | 3 | 85 | Return detailed info about caller |
| [`get_call_stack`](./packages-tree.get_call_stack)&nbsp;<sup title="Overload"></sup> | F |  |  |  | 20 | Returns clean call stack |
| [`get_error_stack`](./packages-tree.get_error_stack)&nbsp;<sup title="Overload"></sup> | F |  |  |  | 23 | Returns error stack |

<br />



### Others

| Module name | Type | Private | IN | Lines | Description |
| :---------- | :--: | :-----: | -: | ----: | :---------- |
| [`get_arguments`](./packages-tree.get_arguments)&nbsp;<sup title="Overload"></sup> | F |  | 8 | 22 | Returns arguments merged into one string |
| [`set_session`](./packages-tree.set_session)&nbsp;<sup title="Overload"></sup> | P |  | 2 | 13 | Update `DBMS_SESSION` and `DBMS_APPLICATION_INFO` with current module and action |
| [`log__`](./packages-tree.log__)&nbsp;<sup title="Overload"></sup> | F | Y | 5 | 152 | Internal function which creates records in logs table; returns assigned `log_id` |
| [`is_listed`](./packages-tree.is_listed)&nbsp;<sup title="Overload"></sup> | F |  | 2 | 19 | Check if we log current record or not |

<br />



### Purging

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`purge_old`](./packages-tree.purge_old)&nbsp;<sup title="Overload"></sup> | P | 1 | 75 | Purge old records from `logs` table |

<br />

