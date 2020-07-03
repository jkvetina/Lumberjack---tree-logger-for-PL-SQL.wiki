# `ctx.get_session_db`

Repository spec: [`ctx.get_session_db`](../blob/master/packages/ctx.spec.sql#get_session_db),
body: [`ctx.get_session_db`](../blob/master/packages/ctx.sql#get_session_db)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_session_db
RETURN debug_log.session_db%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (13 lines)</summary><p>

```sql
FUNCTION get_session_db
RETURN debug_log.session_db%TYPE AS
    out_session     debug_log.session_db%TYPE;
BEGIN
    SELECT TO_NUMBER(s.sid || '.' || s.serial#) INTO out_session
    FROM v$session s
    WHERE s.audsid = SYS_CONTEXT('USERENV', 'SESSIONID');
    --
    RETURN out_session;
EXCEPTION
WHEN NO_DATA_FOUND THEN
    RETURN NULL;
END;
```
</p></details>
<!-- END -->
<br />

