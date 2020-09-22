# `ctx.get_page_id`

Repository spec: [`ctx.get_page_id`](../blob/master/packages/ctx.spec.sql#get_page_id),
body: [`ctx.get_page_id`](../blob/master/packages/ctx.sql#get_page_id)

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

