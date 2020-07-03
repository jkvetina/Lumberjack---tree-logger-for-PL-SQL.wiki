# `ctx.get_payload`

Repository spec: [`ctx.get_payload`](../blob/master/packages/ctx.spec.sql#get_payload),
body: [`ctx.get_payload`](../blob/master/packages/ctx.sql#get_payload)

This function converts current contexts into payload string.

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

    -- print current contexts as string
    DBMS_OUTPUT.PUT_LINE(ctx.get_payload());
END;
```

<br />
