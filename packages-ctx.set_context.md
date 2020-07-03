# `ctx.set_context`

Repository spec: [`ctx.set_context`](../blob/master/packages/ctx.spec.sql#set_context),
body: [`ctx.set_context`](../blob/master/packages/ctx.sql#set_context)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE set_context (
    in_name     VARCHAR2,
    in_value    VARCHAR2
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (30 lines)</summary><p>

```sql
PROCEDURE set_context (
    in_name     VARCHAR2,
    in_value    VARCHAR2
) AS
BEGIN
    IF in_name = ctx.app_user_id OR in_name IS NULL THEN
        RETURN;  -- cant update this directly
    END IF;
    --
    IF in_value IS NULL THEN
        DBMS_SESSION.CLEAR_CONTEXT (
            namespace           => ctx.app_namespace,
            --client_identifier   => ctx.get_client_id(),
            attribute           => in_name
        );
        RETURN;
    END IF;
    --
    DBMS_SESSION.SET_CONTEXT (
        namespace    => ctx.app_namespace,
        attribute    => in_name,
        value        => in_value,
        username     => ctx.get_user_id(),
        client_id    => ctx.get_client_id()
    );
EXCEPTION
WHEN OTHERS THEN
    bug.log_error();
    RAISE;
END;
```
</p></details>
<!-- END -->
<br />

