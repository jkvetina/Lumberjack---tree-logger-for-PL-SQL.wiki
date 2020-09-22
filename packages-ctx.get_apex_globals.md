# `ctx.get_apex_globals`

Repository spec: [`ctx.get_apex_globals`](../blob/master/packages/ctx.spec.sql#get_apex_globals),
body: [`ctx.get_apex_globals`](../blob/master/packages/ctx.sql#get_apex_globals)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_apex_globals
RETURN sessions.apex_globals%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (16 lines)</summary><p>

```sql
FUNCTION get_apex_globals
RETURN sessions.apex_globals%TYPE
AS
    out_items       sessions.apex_globals%TYPE;
BEGIN
    $IF $$APEX_INSTALLED $THEN
        SELECT
            LISTAGG(t.item_name || ctx.splitter_values || APEX_UTIL.GET_SESSION_STATE(t.item_name), ctx.splitter_rows)
                WITHIN GROUP (ORDER BY s.attribute)
        INTO out_items
        FROM apex_application_items t
        WHERE t.application_id = ctx.get_app_id();
    $END    
    --
    RETURN out_items;
END;
```
</p></details>
<!-- END -->
<br />

