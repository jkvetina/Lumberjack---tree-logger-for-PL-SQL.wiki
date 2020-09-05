# `ctx` package

Source code: [`packages/ctx.spec.sql`](../blob/master/packages/ctx.spec.sql), [`packages/ctx.sql`](../blob/master/packages/ctx.sql)

<br />



### Introduction

Best way to start is with [`contexts`](./tables-contexts) table.


<br />



### Initialization

| Module name | Type | Private | IN | Lines | Description |
| :---------- | :--: | :-----: | -: | ----: | :---------- |
| [`init__`](./packages-ctx.init__)&nbsp;<sup title="Overload"></sup> | P | Y |  | 14 | Initialize contexts and `DBMS_SESSION` things |
| [`set_user_id`](./packages-ctx.set_user_id)&nbsp;<sup title="Overload">1</sup> | P |  | 1 | 21 | Set user_id and contexts from previous session |
| [`set_user_id`](./packages-ctx.set_user_id)&nbsp;<sup title="Overload">2</sup> | P |  | 2 | 61 | Set user_id and set contexts from payload |
| [`save_contexts`](./packages-ctx.save_contexts)&nbsp;<sup title="Overload">1</sup> | P |  |  | 42 | Store current contexts to `contexts` table |
| [`save_contexts`](./packages-ctx.save_contexts)&nbsp;<sup title="Overload">2</sup> | P |  | 1 | 23 | Store contexts into `logs.log_id` for `bug.log_scheduler` |

<br />



### Basic functionality

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_context`](./packages-ctx.get_context)&nbsp;<sup title="Overload"></sup> | F | 3 | 20 | Returns desired app context as string |
| [`get_context_number`](./packages-ctx.get_context_number)&nbsp;<sup title="Overload"></sup> | F | 2 | 15 | Returns desired app context as `NUMBER` |
| [`get_context_date`](./packages-ctx.get_context_date)&nbsp;<sup title="Overload"></sup> | F | 2 | 15 | Returns desired app context as `DATE` |
| [`set_context`](./packages-ctx.set_context)&nbsp;<sup title="Overload">1</sup> | P | 2 | 29 | Set application context value |
| [`set_context`](./packages-ctx.set_context)&nbsp;<sup title="Overload">2</sup> | P | 2 | 16 | Set application context value (date) |

<br />



### Getters for `bug` package

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_user_id`](./packages-ctx.get_user_id)&nbsp;<sup title="Overload"></sup> | F |  | 9 | Returns current user id (APEX user, CONTEXT user, DB user..., whatever fits your needs) |
| [`get_app_id`](./packages-ctx.get_app_id)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns APEX application id |
| [`get_page_id`](./packages-ctx.get_page_id)&nbsp;<sup title="Overload"></sup> | F |  | 9 | Returns APEX page id |
| [`get_session_db`](./packages-ctx.get_session_db)&nbsp;<sup title="Overload"></sup> | F |  | 17 | Returns database session id |
| [`get_session_apex`](./packages-ctx.get_session_apex)&nbsp;<sup title="Overload"></sup> | F |  | 5 | Returns APEX session id |
| [`get_client_id`](./packages-ctx.get_client_id)&nbsp;<sup title="Overload"></sup> | F | 1 | 9 | Returns client_id for `DBMS_SESSION` |

<br />



### Storing and retrieving contexts, more like for internal use

| Module name | Type | IN | Lines | Description |
| :---------- | :--: | -: | ----: | :---------- |
| [`get_payload`](./packages-ctx.get_payload)&nbsp;<sup title="Overload"></sup> | F |  | 19 | Prepare/get payload from current contexts |
| [`apply_payload`](./packages-ctx.apply_payload)&nbsp;<sup title="Overload"></sup> | P | 1 | 24 | Parse/set payload as current contexts (available thru `SYS_CONTEXT`) |
| [`load_contexts`](./packages-ctx.load_contexts)&nbsp;<sup title="Overload"></sup> | P | 4 | 44 | Load/get contexts from `contexts` table and set them as current |

<br />

