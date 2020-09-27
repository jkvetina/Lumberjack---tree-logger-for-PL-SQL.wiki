# `sess.update_session`

Repository spec: [`sess.update_session`](../blob/master/packages/sess.spec.sql#update_session),
body: [`sess.update_session`](../blob/master/packages/sess.sql#update_session)

This procedure stores current contexts into [`contexts`](./tables-contexts) table.

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
PROCEDURE update_session;
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (33 lines)</summary><p>

```sql
PROCEDURE update_session
AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    rec                 sessions%ROWTYPE;
    --
    -- DONT CALL BUG PACKAGE FROM THIS MODULE
    --
BEGIN
    rec.session_id      := session_id.NEXTVAL;
    recent_session_id   := rec.session_id;
    --
    rec.user_id         := sess.get_user_id();
    rec.app_id          := NVL(sess.get_app_id(),        0);
    rec.page_id         := NVL(sess.get_page_id(),       0);
    rec.session_db      := NVL(sess.get_session_db(),    0);
    rec.session_apex    := NVL(sess.get_session_apex(),  0);
    rec.contexts        := sess.get_contexts();
    rec.created_at      := SYSTIMESTAMP;
    --
    IF rec.page_id > 0 THEN
        rec.apex_globals    := sess.get_apex_globals();
        rec.apex_locals     := sess.get_apex_locals();
    END IF;

    -- store new values
    INSERT INTO sessions VALUES rec;
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(tree.app_exception_code, 'SAVE_SESSION_FAILED', TRUE);
END;
```
</p></details>
<!-- END -->
<br />



#### Signature (2) <!-- desc_spec($this, 2) -->

```sql
PROCEDURE update_session (
    in_log_id           logs.log_id%TYPE
);
```
<!-- END -->

<!-- desc_body($this, 2) -->
<details><summary>Show code (17 lines)</summary><p>

```sql
PROCEDURE update_session (
    in_log_id           logs.log_id%TYPE
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    sess.update_session();
    --
    UPDATE logs e
    SET e.session_id    = recent_session_id
    WHERE e.log_id      = in_log_id;
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(tree.app_exception_code, 'SAVE_SESSION_FAILED', TRUE);
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

#### 1) set some contexts

```sql
BEGIN
    tree.log_module();

    -- login user for anonymous blocks, otherwise user should be set by app
    sess.set_session('JKVETINA');

    -- set some contexts
    sess.set_context('STRING',   'Hello World');
    sess.set_context('NUMBER',   3.1415);
    sess.set_context('DATE',     SYSDATE);

    -- store current contexts into contexts table
    sess.save_contexts();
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
