# `sess.get_payload`

Repository spec: [`sess.get_payload`](../blob/master/packages/sess.spec.sql#get_payload),
body: [`sess.get_payload`](../blob/master/packages/sess.sql#get_payload)

This function converts current contexts into payload string.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_contexts
RETURN sessions.contexts%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (17 lines)</summary><p>

```sql
FUNCTION get_contexts
RETURN sessions.contexts%TYPE
AS
    out_payload     sessions.contexts%TYPE;
BEGIN
    SELECT
        LISTAGG(s.attribute || sess.splitter_values || s.value, sess.splitter_rows)
            WITHIN GROUP (ORDER BY s.attribute)
    INTO out_payload
    FROM session_context s
    WHERE s.namespace       = sess.app_namespace
        AND s.attribute     != sess.app_user_attr            -- user_id has dedicated column
        AND s.attribute     NOT LIKE '%\_\_' ESCAPE '\'     -- ignore private contexts
        AND s.value         IS NOT NULL;
    --
    RETURN out_payload;
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
BEGIN
    tree.log_module();

    -- print current contexts as string
    DBMS_OUTPUT.PUT_LINE(sess.get_payload());
END;
/
```

<br />
