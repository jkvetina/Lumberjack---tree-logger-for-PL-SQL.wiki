# `ctx.get_page_id`

Repository spec: [`ctx.get_page_id`](../blob/master/packages/ctx.spec.sql#get_page_id),
body: [`ctx.get_page_id`](../blob/master/packages/ctx.sql#get_page_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_page_id
RETURN debug_log.page_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (9 lines)</summary><p>

```sql
FUNCTION get_page_id
RETURN debug_log.page_id%TYPE AS
BEGIN
    $IF $$APEX_INSTALLED $THEN
        RETURN NV('APP_PAGE_ID');
    $ELSE
        RETURN NULL;
    $END    
END;
```
</p></details>
<!-- END -->
<br />

