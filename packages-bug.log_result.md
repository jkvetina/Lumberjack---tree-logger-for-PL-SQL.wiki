# `bug.log_result`

Repository spec: [`bug.log_result`](../blob/master/packages/bug.spec.sql#log_result),
body: [`bug.log_result`](../blob/master/packages/bug.sql#log_result)

This function/procedure is same as `bug.log_debug` but designed to distinguish more important rows in `debug_log` by using `bug.flag_result` flag.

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

    -- log up to 8 arguments
    bug.log_result();
END;
```

<br />
