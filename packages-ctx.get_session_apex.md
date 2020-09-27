# `sess.get_session_apex`

Repository spec: [`sess.get_session_apex`](../blob/master/packages/sess.spec.sql#get_session_apex),
body: [`sess.get_session_apex`](../blob/master/packages/sess.sql#get_session_apex)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_session_apex
RETURN sessions.session_apex%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (5 lines)</summary><p>

```sql
FUNCTION get_session_apex
RETURN sessions.session_apex%TYPE AS
BEGIN
    RETURN SYS_CONTEXT('APEX$SESSION', 'APP_SESSION');
END;
```
</p></details>
<!-- END -->
<br />

