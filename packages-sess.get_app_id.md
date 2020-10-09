# `sess.get_app_id`

Repository spec: [`sess.get_app_id`](../blob/master/packages/sess.spec.sql#get_app_id),
body: [`sess.get_app_id`](../blob/master/packages/sess.sql#get_app_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_app_id
RETURN sessions.app_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (9 lines)</summary><p>

```sql
FUNCTION get_app_id
RETURN sessions.app_id%TYPE AS
BEGIN
    $IF $$APEX_INSTALLED $THEN
        RETURN COALESCE(APEX_APPLICATION.G_FLOW_ID, 0);
    $ELSE
        RETURN 0;
    $END    
END;
```
</p></details>
<!-- END -->
<br />

