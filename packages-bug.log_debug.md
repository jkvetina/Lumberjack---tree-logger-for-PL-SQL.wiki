# `bug.log_debug`

Repository spec: [`bug.log_debug`](../blob/master/packages/bug.spec.sql#log_debug),
body: [`bug.log_debug`](../blob/master/packages/bug.sql#log_debug)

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
    bug.log_debug();
END;
```

<br />
