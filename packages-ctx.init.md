# `ctx.init`

Repository spec: [`ctx.init`](../blob/master/packages/ctx.spec.sql#init),
body: [`ctx.init`](../blob/master/packages/ctx.sql#init)

<br />



#### Signature <!-- SIGNATURE -->
<!-- END -->

<!-- SOURCE_CODE -->
<!-- END -->
<br />



### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- initialize contexts when session starts
    ctx.init();

    -- your code
    NULL;
END;
```

<br />
