# `sess` package

Source code: [`packages/sess.spec.sql`](../blob/master/packages/sess.spec.sql), [`packages/sess.sql`](../blob/master/packages/sess.sql)

<br />



### Introduction

Best way to start is with [`sessions`](./tables-sessions) table.


<br />



### Initialization

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`init_session`](./packages-sess.init_session)&nbsp;<sup title="Overload">1</sup> | P |  | 12 | Initialize session |
| [`init_session`](./packages-sess.init_session)&nbsp;<sup title="Overload">2</sup> | P | 1 | 18 | Initialize session and keep resp. set user_id |
| [`create_session`](./packages-sess.create_session)&nbsp;<sup title="Overload">1</sup> | P | 2 | 36 | Set user_id and contexts from previous session |
| [`create_session`](./packages-sess.create_session)&nbsp;<sup title="Overload">2</sup> | P | 3 | 25 | Set user_id and apply contexts from `session` table |
| [`create_session`](./packages-sess.create_session)&nbsp;<sup title="Overload">3</sup> | P | 4 | 75 | Set user_id and mimic requested APEX page with items |
| [`load_session`](./packages-sess.load_session)&nbsp;<sup title="Overload"></sup> | P | 6 | 51 | Load/get contexts from `sessions` table and set them as current |
| [`update_session`](./packages-sess.update_session)&nbsp;<sup title="Overload"></sup> | P | 2 | 44 | Store current contexts and items to `sessions` and update `logs` table |

<br />



### Getters for `tree` package

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_user_id`](./packages-sess.get_user_id)&nbsp;<sup title="Overload"></sup> | F |  | 11 | Returns current user id (APEX, SYS_CONTEXT, DB...) |
| [`get_role_id_status`](./packages-sess.get_role_id_status)&nbsp;<sup title="Overload"></sup> | F | 3 | 19 | Returns `TRUE` if user has passed role |
| [`get_app_id`](./packages-sess.get_app_id)&nbsp;<sup title="Overload"></sup> | F |  | 9 | Returns APEX application id |
| [`get_page_id`](./packages-sess.get_page_id)&nbsp;<sup title="Overload"></sup> | F |  | 9 | Returns APEX page id |
| [`get_session_db`](./packages-sess.get_session_db)&nbsp;<sup title="Overload"></sup> | F |  | 17 | Returns database session id |
| [`get_session_apex`](./packages-sess.get_session_apex)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns APEX session id |
| [`get_session_id`](./packages-sess.get_session_id)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns recent `session_id` from `sessions` table |
| [`get_client_id`](./packages-sess.get_client_id)&nbsp;<sup title="Overload"></sup> | F | 1 | 9 | Returns client_id for `DBMS_SESSION` |

<br />



### Context functionality

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_context`](./packages-sess.get_context)&nbsp;<sup title="Overload"></sup> | F | 3 | 23 | Returns desired app context as string |
| [`get_context_number`](./packages-sess.get_context_number)&nbsp;<sup title="Overload"></sup> | F | 2 | 15 | Returns desired app context as `NUMBER` |
| [`get_context_date`](./packages-sess.get_context_date)&nbsp;<sup title="Overload"></sup> | F | 2 | 15 | Returns desired app context as `DATE` |
| [`set_context`](./packages-sess.set_context)&nbsp;<sup title="Overload">1</sup> | P | 2 | 33 | Set application context value |
| [`set_context`](./packages-sess.set_context)&nbsp;<sup title="Overload">2</sup> | P | 2 | 20 | Set application context value (date) |

<br />



### Storing and retrieving contexts and items

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_contexts`](./packages-sess.get_contexts)&nbsp;<sup title="Overload"></sup> | F |  | 17 | Prepare/get contexts payload from current values |
| [`get_apex_globals`](./packages-sess.get_apex_globals)&nbsp;<sup title="Overload"></sup> | F |  | 17 | Prepare/get APEX global items |
| [`get_apex_locals`](./packages-sess.get_apex_locals)&nbsp;<sup title="Overload"></sup> | F |  | 20 | Prepare/get current APEX page items |
| [`apply_contexts`](./packages-sess.apply_contexts)&nbsp;<sup title="Overload"></sup> | P | 2 | 40 | Set contexts from payload (available thru `SYS_CONTEXT`) |
| [`apply_items`](./packages-sess.apply_items)&nbsp;<sup title="Overload"></sup> | P | 1 | 23 | Parse/set APEX items |

<br />

