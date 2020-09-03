# `ctx.init`

Repository spec: [`ctx.init`](../blob/master/packages/ctx.spec.sql#init),
body: [`ctx.init`](../blob/master/packages/ctx.sql#init)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE init (
    in_user_id          logs.user_id%TYPE           := NULL,
    in_payload          contexts.payload%TYPE       := NULL
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (22 lines)</summary><p>

```sql
PROCEDURE init (
    in_user_id          logs.user_id%TYPE           := NULL,
    in_payload          contexts.payload%TYPE       := NULL
) AS
BEGIN
    bug.log_module(in_user_id, LENGTH(in_payload));
    --
    DBMS_SESSION.CLEAR_ALL_CONTEXT(ctx.app_namespace);
    DBMS_SESSION.CLEAR_IDENTIFIER();
    --
    DBMS_APPLICATION_INFO.SET_MODULE (
        module_name => NULL,
        action_name => NULL
    );
    --
    IF in_user_id IS NOT NULL THEN
        ctx.set_user_id (
            in_user_id  => in_user_id,
            in_payload  => in_payload
        );
    END IF;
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
