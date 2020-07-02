# `ctx`

Source code: [`ctx`](../blob/master/packages/ctx.spec.sql)

<br />



### Basic functionality

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`get_app_id`](./packages-ctx.get_app_id)                     | Y |  | Get APEX application ID |
| [`get_page_id`](./packages-ctx.get_page_id)                   | Y |  | Get current APEX page ID |
| [`get_user_id`](./packages-ctx.get_user_id)                   | Y |  | Get current user_id (APEX preferred) |
| [`get_session_db`](./packages-ctx.get_session_db)             | Y |  | Get database session ID |
| [`get_session_apex`](./packages-ctx.get_session_apex)         | Y |  | Get APEX session ID |
| [`get_client_id`](./packages-ctx.get_client_id)               | Y |  | Get current client_id |
| [`get_context`](./packages-ctx.get_context)                   | Y |  | Get app context value |
| [`get_context_number`](./packages-ctx.get_context_number)     | Y |  | Get app context value as `NUMBER` |
| [`get_context_date`](./packages-ctx.get_context_date)         | Y |  | Get app context value as `DATE` |

<br />



### Setting things

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`init`](./packages-ctx.init)                 |   | Y | Initialize app contexts and `DBMS_SESSION` |
| [`set_user_id`](./packages-ctx.set_user_id)   | Y |   | Set user_id |
| [`set_context`](./packages-ctx.set_context)   | Y |   | Set app context value |

<br />



### Storing and retrieving

Best way to start is with [`contexts`](./tables-contexts) table.

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`get_contexts`](./packages-ctx.get_contexts)         |   | Y | Get contexts from `contexts` table and set them as current |
| [`set_contexts`](./packages-ctx.set_contexts)         |   | Y | Set payload as current contexts |
| [`update_contexts`](./packages-ctx.update_contexts)   |   | Y | Store current contexts to `contexts` table |
| [`get_payload`](./packages-ctx.get_payload)           | Y |   | Get payload from current contexts |

<br />
