# `ctx.get_session_apex`

Repository spec: [`ctx.get_session_apex`](../blob/master/packages/ctx.spec.sql#get_session_apex),
body: [`ctx.get_session_apex`](../blob/master/packages/ctx.sql#get_session_apex)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_session_apex
RETURN debug_log.session_apex%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (5 lines)</summary><p>

```sql
FUNCTION get_session_apex
RETURN debug_log.session_apex%TYPE AS
BEGIN
    RETURN SYS_CONTEXT('APEX$SESSION', 'APP_SESSION');
END;
```
</p></details>
<!-- END -->
<br />

