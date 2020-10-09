# `sess.get_client_id`

Repository spec: [`sess.get_client_id`](../blob/master/packages/sess.spec.sql#get_client_id),
body: [`sess.get_client_id`](../blob/master/packages/sess.sql#get_client_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_client_id (
    in_user_id          sessions.user_id%TYPE       := NULL
)
RETURN VARCHAR2;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (9 lines)</summary><p>

```sql
FUNCTION get_client_id (
    in_user_id          sessions.user_id%TYPE := NULL
)
RETURN VARCHAR2 AS      -- mimic APEX client_id
BEGIN
    RETURN
        COALESCE(in_user_id, sess.get_user_id()) || ':' ||
        COALESCE(sess.get_session_apex(), SYS_CONTEXT('USERENV', 'SESSIONID'));
END;
```
</p></details>
<!-- END -->
<br />

