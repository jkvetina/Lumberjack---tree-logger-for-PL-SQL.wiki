# `users` table

Source code: [`users`](../blob/master/tables/users.sql)

Description of table for list of users.

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | FK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :-: | :------ |
|  1 | `user_id`                        | VARCHAR2(30)     | Y | Y |  | User ID |
|  2 | `updated_by`                     | VARCHAR2(30)     | Y |  | Y | Recent user who updated row |
|  3 | `updated_at`                     | DATE             | Y |  |  | Timestamp of last update |
<!-- END -->

<br />



### sessions.user_id

`users.user_id` is user id retrieved by `sess.get_user_id` and used in `sessions.user_id` and `log.user_id` columns.

<br />
