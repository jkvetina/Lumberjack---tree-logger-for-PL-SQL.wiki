# `ctx.set_contexts`

Repository spec: [`ctx.set_contexts`](../blob/master/packages/ctx.spec.sql#set_contexts),
body: [`ctx.set_contexts`](../blob/master/packages/ctx.sql#set_contexts)

This procedure parse input payload and store it in SYS_CONTEXT.

You might want to check also [`ctx.get_contexts`](./packages-ctx.get_contexts) procedure.

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE apply_payload (
    in_payload          contexts.payload%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (31 lines)</summary><p>

```sql
PROCEDURE apply_payload (
    in_payload          contexts.payload%TYPE
) AS
BEGIN
    bug.log_module();
    --
    IF in_payload IS NULL THEN
        RETURN;
    END IF;

    -- parse payload and store it in SYS_CONTEXT
    FOR c IN (
        WITH r AS (
            SELECT REGEXP_SUBSTR(in_payload, '[^' || ctx.splitter_rows || ']+', 1, LEVEL) AS row_
            FROM DUAL
            CONNECT BY LEVEL <= REGEXP_COUNT(in_payload, '[' || ctx.splitter_rows || ']')
        )
        SELECT
            SUBSTR(r.row_, 1, INSTR(r.row_, ctx.splitter_values) - 1)   AS attribute,
            SUBSTR(r.row_, INSTR(r.row_, ctx.splitter_values) + 1)      AS value
        FROM r
    ) LOOP
        ctx.set_context (
            in_name     => c.attribute,
            in_value    => c.value
        );
    END LOOP;
EXCEPTION
WHEN NO_DATA_FOUND THEN
    NULL;
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
DECLARE
    payload         contexts.payload%TYPE;
BEGIN
    bug.log_module();
    ctx.init();

    -- get payload
    SELECT c.payload INTO payload
    FROM contexts c
    WHERE c.payload     IS NOT NULL
        AND ROWNUM      = 1;

    -- set as current
    ctx.set_contexts(payload);
END;
/
```

Check current contexts:

```sql
SELECT s.*
FROM session_contexts s
ORDER BY 1, 2;
```

<br />
