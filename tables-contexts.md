# `contexts` table

Source code: [`contexts`](../blob/master/tables/contexts.sql)

Description of table for application contexts storage.

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :------ |
|  1 | APP_ID                         | NUMBER(4)        | Y | Y | APEX application ID |
|  2 | USER_ID                        | VARCHAR2(30)     | Y | Y | User ID |
|  3 | SESSION_DB                     | NUMBER           | Y | Y | Database session ID |
|  4 | SESSION_APEX                   | NUMBER           | Y | Y | APEX session ID |
|  5 | PAYLOAD                        | VARCHAR2(2000)   | N | N | Payload |
|  6 | UPDATED_AT                     | DATE             | Y | N | Timestamp of last update |
<!-- END -->

<br />



#### `contexts.app_id`

`contexts.app_id` is your APEX application id, if available, retrieved by [`ctx.get_app_id`](./packages-ctx.get_app_id).

<br />



#### `contexts.user_id`

`contexts.user_id` is your APEX user id or `SYS_CONTEXT` or database user retrieved by [`ctx.get_user_id`](./packages-ctx.get_user_id).

<br />



#### `contexts.session_apex`, `contexts.session_db`

Session identifier for both APEX and DB (if available).

<br />



#### `contexts.payload`

Current application context (`ctx.app_namespace`) names and values stored as a string by [`ctx.get_payload`](./packages-ctx.get_payload).

<br />



### Retrieving and storing data

To get all data from `contexts` table for current app/user/session use [`ctx.get_contexts`](./packages-ctx.get_contexts).\
To set/store all current contexts back to the table use [`ctx.update_contexts`](./packages-ctx.update_contexts).

You may want to check [`ctx`](./packages-ctx) package for more functions.

<br />
