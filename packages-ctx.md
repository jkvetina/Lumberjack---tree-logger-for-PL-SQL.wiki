# `ctx` package

Source code: [`packages/ctx.spec.sql`](../blob/master/packages/ctx.spec.sql), [`packages/ctx.sql`](../blob/master/packages/ctx.sql)

<br />



### Introduction

Best way to start is with [`sessions`](./tables-sessions) table.


<br />



### Initialization

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`clear_session`](./packages-ctx.clear_session)&nbsp;<sup title="Overload">1</sup> | P |  | 12 | Initialize session |
| [`clear_session`](./packages-ctx.clear_session)&nbsp;<sup title="Overload">2</sup> | P | 1 | 18 | Initialize session and keep resp. set user_id |
| [`set_session`](./packages-ctx.set_session)&nbsp;<sup title="Overload">1</sup> | P | 2 | 29 | Set user_id and contexts from previous session |
| [`set_session`](./packages-ctx.set_session)&nbsp;<sup title="Overload">2</sup> | P | 3 | 25 | Set user_id and apply contexts from `session` table |
| [`set_session`](./packages-ctx.set_session)&nbsp;<sup title="Overload">3</sup> | P | 4 | 59 | Set user_id and mimic requested APEX page with items |
| [`load_session`](./packages-ctx.load_session)&nbsp;<sup title="Overload"></sup> | P | 6 | 51 | Load/get contexts from `sessions` table and set them as current |
| [`update_session`](./packages-ctx.update_session)&nbsp;<sup title="Overload">1</sup> | P |  | 33 | Store current contexts and items to `sessions` table |
| [`update_session`](./packages-ctx.update_session)&nbsp;<sup title="Overload">2</sup> | P | 1 | 17 | Store current contexts and update logs table |

<br />



### Basic functionality

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_context`](./packages-ctx.get_context)&nbsp;<sup title="Overload"></sup> | F | 3 | 23 | Returns desired app context as string |
| [`get_context_number`](./packages-ctx.get_context_number)&nbsp;<sup title="Overload"></sup> | F | 2 | 15 | Returns desired app context as `NUMBER` |
| [`get_context_date`](./packages-ctx.get_context_date)&nbsp;<sup title="Overload"></sup> | F | 2 | 15 | Returns desired app context as `DATE` |
| [`set_context`](./packages-ctx.set_context)&nbsp;<sup title="Overload">1</sup> | P | 2 | 33 | Set application context value |
| [`set_context`](./packages-ctx.set_context)&nbsp;<sup title="Overload">2</sup> | P | 2 | 20 | Set application context value (date) |

<br />



### Getters for `bug` package

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_user_id`](./packages-ctx.get_user_id)&nbsp;<sup title="Overload"></sup> | F |  | 11 | Returns current user id (APEX user, CONTEXT user, DB user..., whatever fits your needs) |
| [`get_app_id`](./packages-ctx.get_app_id)&nbsp;<sup title="Overload"></sup> | F |  | 9 | Returns APEX application id |
| [`get_page_id`](./packages-ctx.get_page_id)&nbsp;<sup title="Overload"></sup> | F |  | 9 | Returns APEX page id |
| [`get_session_db`](./packages-ctx.get_session_db)&nbsp;<sup title="Overload"></sup> | F |  | 17 | Returns database session id |
| [`get_session_apex`](./packages-ctx.get_session_apex)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns APEX session id |
| [`get_session_id`](./packages-ctx.get_session_id)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns recent session_id |
| [`get_client_id`](./packages-ctx.get_client_id)&nbsp;<sup title="Overload"></sup> | F | 1 | 9 | Returns client_id for `DBMS_SESSION` |

<br />



### Storing and retrieving contexts and items

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_contexts`](./packages-ctx.get_contexts)&nbsp;<sup title="Overload"></sup> | F |  | 17 | Prepare/get contexts payload from current values |
| [`get_apex_globals`](./packages-ctx.get_apex_globals)&nbsp;<sup title="Overload"></sup> | F |  | 16 | Prepare/get APEX global items |
| [`get_apex_locals`](./packages-ctx.get_apex_locals)&nbsp;<sup title="Overload"></sup> | F |  | 19 | Prepare/get current APEX page items |
| [`apply_contexts`](./packages-ctx.apply_contexts)&nbsp;<sup title="Overload"></sup> | P | 2 | 40 | Set contexts from payload (available thru `SYS_CONTEXT`) |
| [`apply_items`](./packages-ctx.apply_items)&nbsp;<sup title="Overload"></sup> | P | 1 | 23 | Parse/set APEX items |

<br />

