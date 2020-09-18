# `ctx.save_contexts`

Repository spec: [`ctx.save_contexts`](../blob/master/packages/ctx.spec.sql#save_contexts),
body: [`ctx.save_contexts`](../blob/master/packages/ctx.sql#save_contexts)

This procedure stores current contexts into [`contexts`](./tables-contexts) table.

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
PROCEDURE save_contexts;
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (42 lines)</summary><p>

```sql
PROCEDURE save_contexts
AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    rec                 contexts%ROWTYPE;
BEGIN
    rec.app_id          := NVL(ctx.get_app_id(), 0);
    rec.user_id         := ctx.get_user_id();

    -- dont store contexts for generic user
    IF rec.user_id = ctx.app_user THEN
        bug.log_module(rec.app_id, rec.user_id);
        --
        RAISE NO_DATA_FOUND;
    END IF;

    rec.session_db      := NVL(ctx.get_session_db(),    0);
    rec.session_apex    := NVL(ctx.get_session_apex(),  0);
    rec.payload         := ctx.get_payload();
    rec.updated_at      := SYSDATE;
    --
    bug.log_module(rec.app_id, rec.user_id, rec.session_db, rec.session_apex);

    -- store new values
    UPDATE contexts x
    SET x.payload           = rec.payload,
        x.updated_at        = rec.updated_at
    WHERE x.app_id          = rec.app_id
        AND x.user_id       = rec.user_id
        AND x.session_db    = rec.session_db
        AND x.session_apex  = rec.session_apex;
    --
    IF SQL%ROWCOUNT = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(bug.app_exception_code, 'SAVE_CONTEXTS_FAILED', TRUE);
END;
```
</p></details>
<!-- END -->
<br />



#### Signature (2) <!-- desc_spec($this, 2) -->

```sql
PROCEDURE save_contexts (
    in_log_id           logs.log_id%TYPE
);
```
<!-- END -->

<!-- desc_body($this, 2) -->
<details><summary>Show code (23 lines)</summary><p>

```sql
PROCEDURE save_contexts (
    in_log_id           logs.log_id%TYPE
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    bug.log_module(in_log_id);

    -- store new values
    UPDATE logs e
    SET e.contexts  = ctx.get_payload(),
        e.user_id   = ctx.get_user_id()
    WHERE e.log_id  = in_log_id;
    --
    IF SQL%ROWCOUNT = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(bug.app_exception_code, 'SAVE_CONTEXTS_FAILED', TRUE);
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
    ctx.set_user_id('JKVETINA');

    -- set some contexts
    ctx.set_context('STRING',   'Hello World');
    ctx.set_context('NUMBER',   3.1415);
    ctx.set_context('DATE',     SYSDATE);

    -- store current contexts into contexts table
    ctx.save_contexts();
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
| 0 | `JKVETINA` | 0 | 263.56192 | DATE=2020-07-06 09:01&vert;NUMBER=3.1415&vert;STRING=Hello World | `SYSTIMESTAMP` |

<br />
