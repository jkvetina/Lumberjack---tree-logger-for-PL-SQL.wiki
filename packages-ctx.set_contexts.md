# `ctx.set_contexts`

Repository spec: [`ctx.set_contexts`](../blob/master/packages/ctx.spec.sql#set_contexts),
body: [`ctx.set_contexts`](../blob/master/packages/ctx.sql#set_contexts)

This procedure parse input payload and store it in SYS_CONTEXT.

You might want to check also [`ctx.get_contexts`](./packages-ctx.get_contexts) procedure.

<br />



#### Signature <!-- SIGNATURE -->
<!-- END -->

<!-- SOURCE_CODE -->
<!-- END -->
<br />



### Minimal example

```sql
PROCEDURE your_procedure AS
    payload         contexts.payload%TYPE;
BEGIN
    bug.log_module();

    -- get payload
    SELECT c.payload INTO payload
    FROM contexts c
    WHERE c.payload     IS NOT NULL
        AND ROWNUM      = 1;

    -- set as current
    ctx.set_contexts(payload);
END;
```

Check current contexts:

```sql
SELECT s.*
FROM session_contexts s
ORDER BY 1, 2;
```

<br />
