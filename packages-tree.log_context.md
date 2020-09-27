# `tree.log_context`

Repository spec: [`tree.log_context`](../blob/master/packages/tree.spec.sql#log_context),
body: [`tree.log_context`](../blob/master/packages/tree.sql#log_context)

Store requested context values in `logs.message` with `tree.flag_info` flag.

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE log_context (
    in_namespace        logs.arguments%TYPE     := '%',
    in_filter           logs.arguments%TYPE     := '%'
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (26 lines)</summary><p>

```sql
PROCEDURE log_context (
    in_namespace        logs.arguments%TYPE     := '%',
    in_filter           logs.arguments%TYPE     := '%'
) AS
    out_log_id          logs.log_id%TYPE;
    payload             VARCHAR2(32767);
BEGIN
    FOR c IN (
        SELECT
            x.namespace || tree.splitter_package ||
            x.attribute || tree.splitter_values || x.value AS key_value_pair
        FROM session_context x
        WHERE x.namespace   LIKE in_namespace
            AND x.attribute LIKE in_filter
        ORDER BY x.namespace, x.attribute
    ) LOOP
        payload := payload || c.key_value_pair || tree.splitter_rows;
    END LOOP;
    --
    out_log_id := tree.log__ (
        in_action_name  => 'LOG_CONTEXT',
        in_flag         => tree.flag_info,
        in_arguments    => tree.get_arguments(in_namespace, in_filter),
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
    tree.log_module();

    -- your code
    NULL;

    -- store context values in log
    tree.log_context (
        in_namespace    => '%',
        in_filter       => '%'
    );
END;
```

<br />
