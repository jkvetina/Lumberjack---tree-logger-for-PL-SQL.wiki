# `sess.get_session_id`

Repository spec: [`sess.get_session_id`](../blob/master/packages/sess.spec.sql#get_session_id),
body: [`sess.get_session_id`](../blob/master/packages/sess.sql#get_session_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_session_id
RETURN sessions.session_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (5 lines)</summary><p>

```sql
FUNCTION get_session_id
RETURN sessions.session_id%TYPE AS
BEGIN
    RETURN recent_session_id;
END;
```
</p></details>
<!-- END -->
<br />

