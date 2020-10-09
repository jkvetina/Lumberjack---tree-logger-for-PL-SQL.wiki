# `sess.update_session`

Repository spec: [`sess.update_session`](../blob/master/packages/sess.spec.sql#update_session),
body: [`sess.update_session`](../blob/master/packages/sess.sql#update_session)

This procedure stores current contexts into [`contexts`](./tables-contexts) table.

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
PROCEDURE update_session (
    in_log_id           logs.log_id%TYPE            := NULL,
    in_src              sessions.src%TYPE           := NULL
);
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (44 lines)</summary><p>

```sql
PROCEDURE update_session (
    in_log_id           logs.log_id%TYPE            := NULL,
    in_src              sessions.src%TYPE           := NULL
)
AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    rec                 sessions%ROWTYPE;
    --
    -- DONT CALL TREE PACKAGE FROM THIS MODULE
    --
BEGIN
    rec.session_id      := session_id.NEXTVAL;
    recent_session_id   := rec.session_id;
    --
    rec.user_id         := sess.get_user_id();
    rec.app_id          := COALESCE(sess.get_app_id(),        0);
    rec.page_id         := COALESCE(sess.get_page_id(),       0);
    rec.session_db      := COALESCE(sess.get_session_db(),    0);
    rec.session_apex    := COALESCE(sess.get_session_apex(),  0);
    rec.contexts        := sess.get_contexts();
    rec.src             := in_src;
    rec.created_at      := SYSTIMESTAMP;
    --
    IF rec.page_id BETWEEN 1 AND 999 THEN
        rec.apex_globals    := sess.get_apex_globals();
        rec.apex_locals     := sess.get_apex_locals();
    END IF;

    -- store new values
    INSERT INTO sessions VALUES rec;
    --
    IF in_log_id IS NOT NULL THEN
        UPDATE logs e
        SET e.session_id    = recent_session_id
        WHERE e.log_id      = in_log_id;
    END IF;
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



#### Signature (2) <!-- desc_spec($this, 2) -->
<!-- END -->

<!-- desc_body($this, 2) -->
<!-- END -->
<br />



### Minimal example

#### 1) set some contexts

```sql
BEGIN
    --sess.create_session('JKVETINA');
    sess.create_session('JKVETINA', in_contexts => NULL);

    -- set some contexts
    sess.set_context('STRING',   'Hello World');
    sess.set_context('NUMBER',   3.1415);
    sess.set_context('DATE',     SYSDATE);

    -- store current contexts
    sess.update_session();
END;
/
```


#### 2) check `sessions` table

```sql
SELECT s.*
FROM sessions s
ORDER BY s.created_at DESC;
```

| SESSION_ID | USER_ID | CONTEXTS |
| ---------: | :------ | :------- |
| 17703 | JKVETINA | DATE=2020-09-27 19:42:31&vert;NUMBER=3.1415&vert;STRING=Hello World |
| 17702 | JKVETINA |                                                                     |

<br />
