# `tree.log_nls`

Repository spec: [`tree.log_nls`](../blob/master/packages/tree.spec.sql#log_nls),
body: [`tree.log_nls`](../blob/master/packages/tree.sql#log_nls)

Store requested NLS values for current session in `logs.message` with `tree.flag_info` flag.

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE log_nls (
    in_filter           logs.arguments%TYPE     := '%'
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (22 lines)</summary><p>

```sql
PROCEDURE log_nls (
    in_filter           logs.arguments%TYPE     := '%'
) AS
    out_log_id          logs.log_id%TYPE;
    payload             VARCHAR2(32767);
BEGIN
    FOR c IN (
        SELECT n.parameter || tree.splitter_values || n.value AS key_value_pair
        FROM nls_session_parameters n
        WHERE n.parameter LIKE in_filter
        ORDER BY n.parameter
    ) LOOP
        payload := payload || c.key_value_pair || tree.splitter_rows;
    END LOOP;
    --
    out_log_id := tree.log__ (
        in_action_name  => 'LOG_NLS',
        in_flag         => tree.flag_info,
        in_arguments    => tree.get_arguments(in_filter),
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

    -- store values in log
    tree.log_nls (
        in_filter => '%'
    );
END;
```

<br />
