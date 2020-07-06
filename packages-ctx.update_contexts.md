# `ctx.update_contexts`

Repository spec: [`ctx.update_contexts`](../blob/master/packages/ctx.spec.sql#update_contexts),
body: [`ctx.update_contexts`](../blob/master/packages/ctx.sql#update_contexts)

This procedure stores current contexts into [`contexts`](./tables-contexts) table.

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE update_contexts;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (27 lines)</summary><p>

```sql
PROCEDURE update_contexts
AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    rec                 contexts%ROWTYPE;
BEGIN
    rec.app_id          := NVL(ctx.get_app_id(), 0);
    rec.user_id         := ctx.get_user_id();
    rec.session_apex    := NVL(ctx.get_session_apex(),  0);
    rec.session_db      := NVL(ctx.get_session_db(),    0);
    rec.payload         := ctx.get_payload();
    rec.updated_at      := SYSTIMESTAMP;
    --
    bug.log_module(rec.user_id, rec.session_apex, rec.session_db);
    --
    UPDATE contexts SET ROW = rec;
    --
    IF SQL%ROWCOUNT = 0 THEN
        INSERT INTO contexts VALUES rec;
    END IF;
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE;
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
BEGIN
    bug.log_module();

    -- set contexts
    ctx.set_context('STRING',   'Hello World');
    ctx.set_context('NUMBER',   3.1415);
    ctx.set_context('DATE',     SYSDATE);

    -- store current contexts into contexts table
    ctx.update_contexts();
END;
/
```

Check `contexts` table:

```sql
SELECT c.*
FROM contexts c
ORDER BY c.updated_at DESC;
```

<br />
