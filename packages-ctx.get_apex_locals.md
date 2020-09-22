# `ctx.get_apex_locals`

Repository spec: [`ctx.get_apex_locals`](../blob/master/packages/ctx.spec.sql#get_apex_locals),
body: [`ctx.get_apex_locals`](../blob/master/packages/ctx.sql#get_apex_locals)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_apex_locals
RETURN sessions.apex_locals%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (19 lines)</summary><p>

```sql
FUNCTION get_apex_locals
RETURN sessions.apex_locals%TYPE
AS
    out_items       sessions.apex_locals%TYPE;
BEGIN
    $IF $$APEX_INSTALLED $THEN
        SELECT
            LISTAGG(t.item_name || ctx.splitter_values || APEX_UTIL.GET_SESSION_STATE(t.item_name), ctx.splitter_rows)
                WITHIN GROUP (ORDER BY s.attribute)
        INTO out_items
        FROM apex_application_page_items t
        WHERE t.application_id  = ctx.get_app_id()
            AND t.page_id       = ctx.get_page_id();
    $END    
    --
    RETURN out_items;
END;

END;
```
</p></details>
<!-- END -->
<br />

