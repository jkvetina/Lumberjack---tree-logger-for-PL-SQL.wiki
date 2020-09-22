# `ctx.set_context`

Repository spec: [`ctx.set_context`](../blob/master/packages/ctx.spec.sql#set_context),
body: [`ctx.set_context`](../blob/master/packages/ctx.sql#set_context)

For another example see also [`ctx.update_contexts`](./packages-ctx.update_contexts).

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
PROCEDURE set_context (
    in_name     VARCHAR2,
    in_value    VARCHAR2        := NULL
);
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (33 lines)</summary><p>

```sql
PROCEDURE set_context (
    in_name     VARCHAR2,
    in_value    VARCHAR2        := NULL
) AS
BEGIN
    IF SYS_CONTEXT(ctx.app_namespace, ctx.app_user_attr) IS NULL THEN
        RAISE_APPLICATION_ERROR(bug.app_exception_code, 'SET_CTX_USER_ID', TRUE);
    END IF;
    --
    IF in_name LIKE '%\_\_' ESCAPE '\' OR in_name IS NULL THEN
        RAISE_APPLICATION_ERROR(bug.app_exception_code, 'SET_CTX_FORBIDDEN', TRUE);
    END IF;
    --
    IF in_value IS NULL THEN
        DBMS_SESSION.CLEAR_CONTEXT (
            namespace           => ctx.app_namespace,
            --client_identifier   => ctx.get_client_id(),
            attribute           => UPPER(in_name)
        );
        RETURN;
    END IF;
    --
    DBMS_SESSION.SET_CONTEXT (
        namespace    => ctx.app_namespace,
        attribute    => UPPER(in_name),
        value        => in_value,
        username     => ctx.get_user_id(),
        client_id    => ctx.get_client_id()
    );
EXCEPTION
WHEN OTHERS THEN
    RAISE_APPLICATION_ERROR(bug.app_exception_code, 'SET_CTX_FAILED', TRUE);
END;
```
</p></details>
<!-- END -->
<br />



#### Signature (2) <!-- desc_spec($this, 2) -->

```sql
PROCEDURE set_context (
    in_name     VARCHAR2,
    in_value    DATE
);
```
<!-- END -->

<!-- desc_body($this, 2) -->
<details><summary>Show code (20 lines)</summary><p>

```sql
PROCEDURE set_context (
    in_name     VARCHAR2,
    in_value    DATE
) AS
    str_value   VARCHAR2(30);
BEGIN
    IF SYS_CONTEXT(ctx.app_namespace, ctx.app_user_attr) IS NULL THEN
        RAISE_APPLICATION_ERROR(bug.app_exception_code, 'SET_CTX_DATE_USER_ID', TRUE);
    END IF;
    --
    str_value := TO_CHAR(in_value, ctx.format_date_time);
    --
    ctx.set_context (
        in_name     => in_name,
        in_value    => str_value
    );
EXCEPTION
WHEN OTHERS THEN
    RAISE_APPLICATION_ERROR(bug.app_exception_code, 'SET_CTX_DATE_FAILED', TRUE);
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

#### 1) set contexts

```sql
BEGIN
    --bug.log_mobule();
    --
    ctx.set_context('STRING',   'Hello World');
    ctx.set_context('NUMBER',   3.1415);
    ctx.set_context('DATE',     SYSDATE);
    --
    ctx.update_contexts();
END;
/
```


#### 2) verify contexts

```sql
SELECT
    s.attribute,
    s.value,
    ctx.get_context(s.attribute)                        AS ctx_string,
    ctx.get_context_number(s.attribute, NULL)           AS ctx_number,
    ctx.get_context_date(s.attribute, NULL)             AS ctx_date,
    ctx.get_context(s.attribute, 'YYYY-MM-DD', NULL)    AS ctx_date_only
FROM session_context s
WHERE s.namespace = 'APP'  -- ctx.app_namespace
ORDER BY s.attribute;
```

| Attribute | Value | CTX String | CTX Number | CTX Date | CTX Date Only |
| :-------- | :---- | :--------- | ---------: | :------: | :-----------: |
| `DATE`    | 2020-07-06 08:15  | 2020-07-06 08:15  |           | 2020-07-06 08:15  | 2020-07-06    |
| `NUMBER`  | 3.1415            | 3.1415            | 3.1415    |                   |               |
| `STRING`  | Hello World       | Hello World       |           |                   |               |

<br />
