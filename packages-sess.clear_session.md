# `sess.clear_session`

Repository spec: [`sess.clear_session`](../blob/master/packages/sess.spec.sql#clear_session),
body: [`sess.clear_session`](../blob/master/packages/sess.sql#clear_session)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE clear_session;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (12 lines)</summary><p>

```sql
PROCEDURE clear_session AS
BEGIN
    DBMS_SESSION.CLEAR_ALL_CONTEXT(sess.app_namespace);
    DBMS_SESSION.CLEAR_IDENTIFIER();
    --
    DBMS_APPLICATION_INFO.SET_MODULE (
        module_name => NULL,
        action_name => NULL
    );
    --
    recent_session_id := NULL;
END;
```
</p></details>
<!-- END -->
<br />

