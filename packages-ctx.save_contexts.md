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

#### 1) set some contexts

```sql
BEGIN
    bug.log_module();

    -- login user for anonymous blocks, otherwise user should be set by app
    ctx.init();
    ctx.set_user_id('JKVETINA');

    -- set some contexts
    ctx.set_context('STRING',   'Hello World');
    ctx.set_context('NUMBER',   3.1415);
    ctx.set_context('DATE',     SYSDATE);

    -- store current contexts into contexts table
    ctx.update_contexts();
END;
/
```


#### 2) check `contexts` table

```sql
SELECT c.*
FROM contexts c
ORDER BY c.updated_at DESC;
```

| App ID | User ID | Session APEX | Session DB | Payload | Updated At |
| -----: | :------ | -----------: | ---------: | :------ | :--------: |
| 0 | `JKVETINA` | 0 | 263.56192 | DATE=2020-07-06 09:01;NUMBER=3.1415;STRING=Hello World; | `SYSTIMESTAMP` |

<br />
