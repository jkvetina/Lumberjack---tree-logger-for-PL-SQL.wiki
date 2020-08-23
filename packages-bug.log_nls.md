# `bug.log_nls`

Repository spec: [`bug.log_nls`](../blob/master/packages/bug.spec.sql#log_nls),
body: [`bug.log_nls`](../blob/master/packages/bug.sql#log_nls)

Store requested NLS values for current session in `debug_log.message` with `bug.flag_info` flag.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION log_nls (
    in_filter           debug_log.arguments%TYPE    := '%'
)
RETURN debug_log.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (22 lines)</summary><p>

```sql
FUNCTION log_nls (
    in_filter           debug_log.arguments%TYPE    := '%'
)
RETURN debug_log.log_id%TYPE AS
    payload             VARCHAR2(32767);
BEGIN
    FOR c IN (
        SELECT n.parameter || bug.splitter_values || n.value AS key_value_pair
        FROM nls_session_parameters n
        WHERE n.parameter LIKE in_filter
        ORDER BY n.parameter
    ) LOOP
        payload := payload || c.key_value_pair || bug.splitter_rows;
    END LOOP;
    --
    RETURN bug.log__ (
        in_action_name  => bug.empty_action,
        in_flag         => bug.flag_info,
        in_arguments    => bug.get_arguments('LOG_NLS', in_filter),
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

    -- store values in log
    bug.log_nls (
        in_filter => '%'
    );
END;
```

<br />
