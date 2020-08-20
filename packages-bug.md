# `bug` package

Source code: [`packages/bug.spec.sql`](../blob/master/packages/bug.spec.sql), [`packages/bug.sql`](../blob/master/packages/bug.sql)

<br />



### Introduction

Best way to start is with [`debug_log`](./tables-debug_log) table.


<br />



### Basic functionality

| Module name | Type | IN | OUT | Lines | Description |
| :---------- | :--: | -: | --: | ----: | :---------- |
| [`log_module`](./packages-bug.log_module)&nbsp;<sup title="Overload"></sup>                        | F + P | 8 |  | 18 | Main function called at the very start of every app module (procedure, function) |
| [`log_module`](./packages-bug.log_module)&nbsp;<sup title="Overload">3</sup>                       | P | 1 |  | 29 | Overloaded variant used in schedulers to link calls to proper tree branch |
| [`log_action`](./packages-bug.log_action)&nbsp;<sup title="Overload"></sup>                        | F + P | 9 |  | 19 | Main function used as marker in longer modules; make sure to call `log_module` first |
| [`log_debug`](./packages-bug.log_debug)&nbsp;<sup title="Overload"></sup>                          | F + P | 8 |  | 18 | Store record in log with `D` flag |
| [`log_result`](./packages-bug.log_result)&nbsp;<sup title="Overload"></sup>                        | F + P | 8 |  | 18 | Store record in log with `R` flag |
| [`log_warning`](./packages-bug.log_warning)&nbsp;<sup title="Overload"></sup>                      | F + P | 9 |  | 19 | Store record in log with `W` flag; pass `action_name` |
| [`log_error`](./packages-bug.log_error)&nbsp;<sup title="Overload"></sup>                          | F + P | 9 |  | 19 | Store record in log with `E` flag; pass `action_name` |
| [`raise_error`](./packages-bug.raise_error)&nbsp;<sup title="Overload"></sup>                      | P | 9 |  | 33 | Log error and `RAISE` app exception `action_name|log_id`; pass `error_name` for user in action |

<br />



### Tracking time and progress of long operations

| Module name | Type | IN | OUT | Lines | Description |
| :---------- | :--: | -: | --: | ----: | :---------- |
| [`update_timer`](./packages-bug.update_timer)&nbsp;<sup title="Overload"></sup>                    | P | 1 |  | 52 | Update `debug_log.timer` for current/requested record |
| [`log_progress`](./packages-bug.log_progress)&nbsp;<sup title="Overload"></sup>                    | P | 1 |  | 70 | Update/track progress for LONGOPS |

<br />



### Linking scheduler to correct `user_id` and `log_id`

| Module name | Type | IN | OUT | Lines | Description |
| :---------- | :--: | -: | --: | ----: | :---------- |
| [`log_scheduler`](./packages-bug.log_scheduler)&nbsp;<sup title="Overload"></sup>                  | F | 9 |  | 19 | Log scheduler call and link its logs to this `log_id` |

<br />



### Logging large objects

| Module name | Type | IN | OUT | Lines | Description |
| :---------- | :--: | -: | --: | ----: | :---------- |
| [`attach_clob`](./packages-bug.attach_clob)&nbsp;<sup title="Overload">1</sup>                     | P | 3 |  | 17 | Attach `CLOB` to current/requested `log_id` |
| [`attach_clob`](./packages-bug.attach_clob)&nbsp;<sup title="Overload">2</sup>                     | P | 3 |  | 17 | Attach `XML` to current/requested `log_id` |
| [`attach_blob`](./packages-bug.attach_blob)&nbsp;<sup title="Overload"></sup>                      | P | 3 |  | 17 | Attach `BLOB` to current/requested `log_id` |

<br />



### Procedures related to DML error handling

| Module name | Type | IN | OUT | Lines | Description |
| :---------- | :--: | -: | --: | ----: | :---------- |
| [`get_dml_query`](./packages-bug.get_dml_query)&nbsp;<sup title="Overload"></sup>                  | F | 4 |  | 94 | Creates `MERGE` query for selected `_E$` table and row |
| [`process_dml_error`](./packages-bug.process_dml_error)&nbsp;<sup title="Overload"></sup>          | P | 5 |  | 36 | Maps existing `DML` errors to proper row in `debug_log` table |
| [`drop_dml_tables`](./packages-bug.drop_dml_tables)&nbsp;<sup title="Overload"></sup>              | P | 1 |  | 21 | Drop `DML` error tables matching filter |
| [`create_dml_tables`](./packages-bug.create_dml_tables)&nbsp;<sup title="Overload"></sup>          | P | 1 |  | 42 | Recreates `DML` error tables matching filter |
| [`create_dml_errors_view`](./packages-bug.create_dml_errors_view)&nbsp;<sup title="Overload"></sup | P |  |  | 68 | Merge all `DML` error tables (`_E$`) into single view |

<br />



### Logging environment variables

| Module name | Type | IN | OUT | Lines | Description |
| :---------- | :--: | -: | --: | ----: | :---------- |
| [`log_context`](./packages-bug.log_context)&nbsp;<sup title="Overload"></sup>                      | F + P | 2 |  | 26 | Log requested `SYS_CONTEXT` values |
| [`log_nls`](./packages-bug.log_nls)&nbsp;<sup title="Overload"></sup>                              | F + P | 1 |  | 22 | Log session `NLS` parameters |
| [`log_userenv`](./packages-bug.log_userenv)&nbsp;<sup title="Overload"></sup>                      | F + P | 1 |  | 45 | Log `USERENV` values |
| [`log_cgi`](./packages-bug.log_cgi)&nbsp;<sup title="Overload"></sup>                              | F + P | 1 |  | 41 | Log `CGI_ENV` values (when called from web/APEX) |
| [`log_apex_items`](./packages-bug.log_apex_items)&nbsp;<sup title="Overload"></sup>                | F + P | 2 |  | 31 | Get `APEX` items for selected/current page |
| [`log_apex_globals`](./packages-bug.log_apex_globals)&nbsp;<sup title="Overload"></sup>            | F + P | 1 |  | 29 | Get `APEX` global/app items |

<br />



### Working with tree

| Module name | Type | IN | OUT | Lines | Description |
| :---------- | :--: | -: | --: | ----: | :---------- |
| [`get_log_id`](./packages-bug.get_log_id)&nbsp;<sup title="Overload"></sup>                        | F |  |  | 5 | Returns last `log_id` for any flag |
| [`get_error_id`](./packages-bug.get_error_id)&nbsp;<sup title="Overload"></sup>                    | F |  |  | 5 | Returns last `log_id` for `E` flag |
| [`get_root_id`](./packages-bug.get_root_id)&nbsp;<sup title="Overload"></sup>                      | F | 1 |  | 14 | Finds and returns root `log_id` for passed `log_id` |
| [`get_tree_id`](./packages-bug.get_tree_id)&nbsp;<sup title="Overload"></sup>                      | F |  |  | 5 | Returns `log_id` used by `LOGS_TREE` view |
| [`set_tree_id`](./packages-bug.set_tree_id)&nbsp;<sup title="Overload"></sup>                      | P | 1 |  | 6 | Set `log_id` for `LOGS_TREE` view |

<br />



### Others

| Module name | Type | Private | IN | OUT | Lines | Description |
| :---------- | :--: | :-----: | -: | --: | ----: | :---------- |
| [`get_caller_name`](./packages-bug.get_caller_name)&nbsp;<sup title="Overload"></sup>              | F |  | 3 |  | 29 | Returns procedure name which called this function with possible offset |
| [`get_caller`](./packages-bug.get_caller)&nbsp;<sup title="Overload"></sup>                        | P |  |  | 4 | 68 | Return detailed info about caller |
| [`get_call_stack`](./packages-bug.get_call_stack)&nbsp;<sup title="Overload"></sup>                | F |  |  |  | 24 | Returns clean call stack |
| [`get_error_stack`](./packages-bug.get_error_stack)&nbsp;<sup title="Overload"></sup>              | F |  |  |  | 23 | Returns error stack |
| [`get_arguments`](./packages-bug.get_arguments)&nbsp;<sup title="Overload"></sup>                  | F |  | 8 |  | 22 | Returns arguments merged into one string |
| [`update_map`](./packages-bug.update_map)&nbsp;<sup title="Overload"></sup>                        | P |  | 2 |  | 11 | Store `log_id` for current module |
| [`update_session`](./packages-bug.update_session)&nbsp;<sup title="Overload"></sup>                | P |  | 3 |  | 17 | Update `DBMS_SESSION` and `DBMS_APPLICATION_INFO` with current module and action |
| [`log__`](./packages-bug.log__)&nbsp;<sup title="Overload"></sup>                                  | F + P | Y | 5 |  | 211 | Internal function which creates records in logs table; returns assigned `log_id` |
| [`purge_old`](./packages-bug.purge_old)&nbsp;<sup title="Overload"></sup>                          | P |  | 1 |  | 47 | Purge old records from `debug_log` table |

<br />
