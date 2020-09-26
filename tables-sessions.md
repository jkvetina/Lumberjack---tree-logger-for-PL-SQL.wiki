# `sessions` table

Source code: [`sessions`](../blob/master/tables/sessions.sql)

Description of table for application contexts storage.

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | UQ  | FK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :-: | :-: | :------ |
|  1 | `session_id`                     | NUMBER           | Y | Y |  |  | Session ID used as a reference in `logs.session_id` |
|  2 | `user_id`                        | VARCHAR2(30)     | Y |  | Y | Y | User ID |
|  3 | `app_id`                         | NUMBER(4)        | Y |  | Y |  | APEX application ID |
|  4 | `page_id`                        | NUMBER(6)        | Y |  | Y |  | APEX page ID |
|  5 | `contexts`                       | VARCHAR2(1000)   | Y |  |  |  | `SYS_CONTEXT` items |
|  6 | `apex_globals`                   | VARCHAR2(1000)   | Y |  |  |  | APEX global items |
|  7 | `apex_locals`                    | VARCHAR2(1000)   | Y |  |  |  | APEX local items |
|  8 | `session_db`                     | NUMBER           | Y |  | Y |  | Database session ID |
|  9 | `session_apex`                   | NUMBER           | Y |  | Y |  | APEX session ID |
| 10 | `created_at`                     | TIMESTAMP        | Y |  | Y |  | Timestamp of creation |
<!-- END -->

<br />



#### `sessions.session_id`

`sessions.session_id` is generated via [`session_id`](../blob/master/sequences/session_id.sql) sequence, retrieved by [`ctx.get_session_id`](./packages-ctx.get_session_id).

<br />



#### `sessions.user_id`

`contexts.user_id` is your APEX user id or `SYS_CONTEXT` or database user retrieved by [`ctx.get_user_id`](./packages-ctx.get_user_id).

<br />



#### `sessions.app_id`

`contexts.app_id` is your APEX application id, if available, retrieved by [`ctx.get_app_id`](./packages-ctx.get_app_id).

<br />



#### `sessions.page_id`

`contexts.page_id` is your APEX application page id, if available, retrieved by [`ctx.get_page_id`](./packages-ctx.get_page_id).

<br />



#### `sessions.session_apex`, `sessions.session_db`

Session identifier for both APEX and DB (if available).

<br />



#### `sessions.contexts`

Current application context (`ctx.app_namespace`) names and values stored as a string by [`ctx.get_contexts`](./packages-ctx.get_contexts).

<br />



### Retrieving and storing data

To get all data from `contexts` table for current app/user/session use [`ctx.load_session`](./packages-ctx.load_session).\
To save/store all current contexts back to the table use [`ctx.update_session`](./packages-ctx.update_session).

You may want to check [`ctx`](./packages-ctx) package for more functions.

<br />
