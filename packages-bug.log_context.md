# `bug.log_context`

Repository spec: [`bug.log_context`](../blob/master/packages/bug.spec.sql#log_context),
body: [`bug.log_context`](../blob/master/packages/bug.sql#log_context)

Store requested context values in `debug_log.message` with `bug.flag_info` flag.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION log_context (
    in_namespace        debug_log.arguments%TYPE    := '%',
    in_filter           debug_log.arguments%TYPE    := '%'
)
RETURN debug_log.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (26 lines)</summary><p>

```sql
FUNCTION log_context (
    in_namespace        debug_log.arguments%TYPE    := '%',
    in_filter           debug_log.arguments%TYPE    := '%'
)
RETURN debug_log.log_id%TYPE AS
    payload             VARCHAR2(32767);
BEGIN
    FOR c IN (
        SELECT
            x.namespace || bug.splitter_package ||
            x.attribute || bug.splitter_values || x.value AS key_value_pair
        FROM session_context x
        WHERE x.namespace   LIKE in_namespace
            AND x.attribute LIKE in_filter
        ORDER BY x.namespace, x.attribute
    ) LOOP
        payload := payload || c.key_value_pair || bug.splitter_rows;
    END LOOP;
    --
    RETURN bug.log__ (
        in_action_name  => bug.empty_action,
        in_flag         => bug.flag_info,
        in_arguments    => bug.get_arguments('LOG_CONTEXT', in_namespace, in_filter),
        in_message      => payload
    );
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- your code
    NULL;

    -- store context values in log
    bug.log_context (
        in_namespace    => '%',
        in_filter       => '%'
    );
END;
```

<br />
