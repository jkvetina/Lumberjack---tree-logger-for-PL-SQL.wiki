# `sess.get_page_id`

Repository spec: [`sess.get_page_id`](../blob/master/packages/sess.spec.sql#get_page_id),
body: [`sess.get_page_id`](../blob/master/packages/sess.sql#get_page_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_page_id
RETURN sessions.page_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (9 lines)</summary><p>

```sql
FUNCTION get_page_id
RETURN sessions.page_id%TYPE AS
BEGIN
    $IF $$APEX_INSTALLED $THEN
        RETURN APEX_APPLICATION.G_FLOW_STEP_ID;
    $ELSE
        RETURN NULL;
    $END    
END;
```
</p></details>
<!-- END -->
<br />

