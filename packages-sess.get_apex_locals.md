# `sess.get_apex_locals`

Repository spec: [`sess.get_apex_locals`](../blob/master/packages/sess.spec.sql#get_apex_locals),
body: [`sess.get_apex_locals`](../blob/master/packages/sess.sql#get_apex_locals)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_apex_locals
RETURN sessions.apex_locals%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (20 lines)</summary><p>

```sql
FUNCTION get_apex_locals
RETURN sessions.apex_locals%TYPE
AS
    out_items       sessions.apex_locals%TYPE;
BEGIN
    $IF $$APEX_INSTALLED $THEN
        SELECT
            LISTAGG(t.item_name || sess.splitter_values || APEX_UTIL.GET_SESSION_STATE(t.item_name), sess.splitter_rows)
                WITHIN GROUP (ORDER BY t.item_name)
        INTO out_items
        FROM apex_application_page_items t
        WHERE t.application_id  = sess.get_app_id()
            AND t.page_id       = sess.get_page_id()
            AND APEX_UTIL.GET_SESSION_STATE(t.item_name) IS NOT NULL;
    $END    
    --
    RETURN out_items;
END;

END;
```
</p></details>
<!-- END -->
<br />

