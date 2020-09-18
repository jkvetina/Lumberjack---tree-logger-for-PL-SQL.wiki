# `ctx.init__`

Repository spec: [`ctx.init__`](../blob/master/packages/ctx.spec.sql#init__),
body: [`ctx.init__`](../blob/master/packages/ctx.sql#init__)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE init__
ACCESSIBLE BY (
    PACKAGE ctx,
    PACKAGE ctx_ut
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (16 lines)</summary><p>

```sql
PROCEDURE init__
ACCESSIBLE BY (
    PACKAGE ctx,
    PACKAGE ctx_ut
) AS
BEGIN
    DBMS_SESSION.CLEAR_ALL_CONTEXT(ctx.app_namespace);
    DBMS_SESSION.CLEAR_IDENTIFIER();
    --
    DBMS_APPLICATION_INFO.SET_MODULE (
        module_name => NULL,
        action_name => NULL
    );
    --
    recent_session_id := NULL;
END;
```
</p></details>
<!-- END -->
<br />

