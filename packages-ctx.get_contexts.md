# `ctx.get_contexts`

Repository spec: [`ctx.get_contexts`](../blob/master/packages/ctx.spec.sql#get_contexts),
body: [`ctx.get_contexts`](../blob/master/packages/ctx.sql#get_contexts)

This procedure retrieves latest payload for requested app/user/session and set it as current.

<br />



#### Signature <!-- SIGNATURE -->
<!-- END -->

<!-- SOURCE_CODE -->
<!-- END -->
<br />



### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- get latest payload for current app/user and set it as current
    ctx.get_contexts (
        in_app_id           => ctx.get_app_id(),
        in_user_id          => ctx.get_user_id(),
        in_session_db       => NULL,
        in_session_apex     => NULL
    );
END;
```

Check current contexts:

```sql
SELECT s.*
FROM session_contexts s
ORDER BY 1, 2;
```

<br />
