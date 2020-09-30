# `sess.get_session_db`

Repository spec: [`sess.get_session_db`](../blob/master/packages/sess.spec.sql#get_session_db),
body: [`sess.get_session_db`](../blob/master/packages/sess.sql#get_session_db)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_session_db
RETURN sessions.session_db%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (17 lines)</summary><p>

```sql
FUNCTION get_session_db
RETURN sessions.session_db%TYPE AS
BEGIN
    --
    -- @TODO: explore DBMS_SESSION.UNIQUE_SESSION_ID
    --
    IF recent_session_db IS NULL THEN
        SELECT TO_NUMBER(s.sid || '.' || s.serial#, '9999D999999', 'NLS_NUMERIC_CHARACTERS=''. ''') INTO recent_session_db
        FROM v$session s
        WHERE s.audsid = SYS_CONTEXT('USERENV', 'SESSIONID');
    END IF;
    --
    RETURN recent_session_db;
EXCEPTION
WHEN NO_DATA_FOUND THEN
    RETURN NULL;
END;
```
</p></details>
<!-- END -->
<br />

