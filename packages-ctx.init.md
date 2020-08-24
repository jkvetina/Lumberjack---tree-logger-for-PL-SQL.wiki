# `ctx.init`

Repository spec: [`ctx.init`](../blob/master/packages/ctx.spec.sql#init),
body: [`ctx.init`](../blob/master/packages/ctx.sql#init)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE init (
    in_user_id    debug_log.user_id%TYPE := NULL
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (17 lines)</summary><p>

```sql
PROCEDURE init (
    in_user_id      debug_log.user_id%TYPE := NULL
) AS
    new_user_id     CONSTANT debug_log.user_id%TYPE := NVL(in_user_id, ctx.get_user_id());
BEGIN
    bug.log_module(new_user_id);
    --
    DBMS_SESSION.CLEAR_ALL_CONTEXT(ctx.app_namespace);
    DBMS_SESSION.CLEAR_IDENTIFIER();
    --
    DBMS_APPLICATION_INFO.SET_MODULE (
        module_name => NULL,
        action_name => NULL
    );
    --
    ctx.set_user_id(new_user_id);
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
BEGIN
    bug.log_module();

    -- initialize contexts when session starts
    ctx.init();

    -- your code
    NULL;
END;
/
```

<br />
