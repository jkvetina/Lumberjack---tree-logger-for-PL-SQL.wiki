# `ctx.init`

Repository spec: [`ctx.init`](../blob/master/packages/ctx.spec.sql#init),
body: [`ctx.init`](../blob/master/packages/ctx.sql#init)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE init;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (12 lines)</summary><p>

```sql
PROCEDURE init AS
BEGIN
    bug.log_module();
    --
    DBMS_SESSION.CLEAR_ALL_CONTEXT(ctx.app_namespace);
    DBMS_SESSION.CLEAR_IDENTIFIER();
    --
    DBMS_APPLICATION_INFO.SET_MODULE (
        module_name => NULL,
        action_name => NULL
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

    -- initialize contexts when session starts
    ctx.init();

    -- your code
    NULL;
END;
```

<br />
