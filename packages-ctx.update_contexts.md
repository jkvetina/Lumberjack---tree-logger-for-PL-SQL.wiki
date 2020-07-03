# `ctx.update_contexts`

Repository spec: [`ctx.update_contexts`](../blob/master/packages/ctx.spec.sql#update_contexts),
body: [`ctx.update_contexts`](../blob/master/packages/ctx.sql#update_contexts)

This procedure stores current contexts into [`contexts`](./tables-contexts) table.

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

    -- store current contexts into contexts table
    ctx.update_contexts();
END;
```

Check `contexts` table:

```sql
SELECT c.*
FROM contexts c
ORDER BY c.updated_at DESC;
```

<br />
