# `bug.log_error`

Repository spec: [`bug.log_error`](../blob/master/packages/bug.spec.sql#log_error),
body: [`bug.log_error`](../blob/master/packages/bug.sql#log_error)

This function/procedure is similar to `bug.log_debug` but it uses `bug.flag_error` flag and takes optional `in_action` argument
which is stored as `debug_log.action_name` for easier identification when viewing logs.

<br />



#### Signature <!-- SIGNATURE -->
<!-- END -->

<details><summary>Show code</summary><p><!-- SOURCE_CODE -->
<!-- END -->
</p></details>
<br />



#### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- your code
    NULL;

    -- log error name/code and up to 8 arguments
    bug.log_error('ERROR_CODE');
END;
```

<br />
