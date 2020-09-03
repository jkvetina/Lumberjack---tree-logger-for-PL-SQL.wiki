# `ctx.get_payload`

Repository spec: [`ctx.get_payload`](../blob/master/packages/ctx.spec.sql#get_payload),
body: [`ctx.get_payload`](../blob/master/packages/ctx.sql#get_payload)

This function converts current contexts into payload string.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_payload
RETURN contexts.payload%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (19 lines)</summary><p>

```sql
FUNCTION get_payload
RETURN contexts.payload%TYPE
AS
    out_payload     contexts.payload%TYPE;
BEGIN
    SELECT
        LISTAGG(s.attribute || ctx.splitter_values || s.value, ctx.splitter_rows)
            WITHIN GROUP (ORDER BY s.attribute)
    INTO out_payload
    FROM session_context s
    WHERE s.namespace       = ctx.app_namespace
        AND s.attribute     != ctx.app_user_id              -- user_id has dedicated column
        AND s.attribute     NOT LIKE '%\_\_' ESCAPE '\'     -- ignore private contexts
        AND s.value         IS NOT NULL;
    --
    RETURN out_payload;
END;

END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
BEGIN
    bug.log_module();

    -- print current contexts as string
    DBMS_OUTPUT.PUT_LINE(ctx.get_payload());
END;
/
```

<br />
