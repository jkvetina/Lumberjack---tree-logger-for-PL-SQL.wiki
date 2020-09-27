# `sess.clear_session`

Repository spec: [`sess.clear_session`](../blob/master/packages/sess.spec.sql#clear_session),
body: [`sess.clear_session`](../blob/master/packages/sess.sql#clear_session)

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
PROCEDURE clear_session;
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (12 lines)</summary><p>

```sql
PROCEDURE clear_session AS
BEGIN
    DBMS_SESSION.CLEAR_ALL_CONTEXT(sess.app_namespace);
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



#### Signature (2) <!-- desc_spec($this, 2) -->

```sql
PROCEDURE clear_session (
    in_user_id          sessions.user_id%TYPE
);
```
<!-- END -->

<!-- desc_body($this, 2) -->
<details><summary>Show code (18 lines)</summary><p>

```sql
PROCEDURE clear_session (
    in_user_id          sessions.user_id%TYPE
) AS
BEGIN
    sess.clear_session();

    -- set session things
    DBMS_SESSION.SET_IDENTIFIER(in_user_id);                -- USERENV.CLIENT_IDENTIFIER
    DBMS_APPLICATION_INFO.SET_CLIENT_INFO(in_user_id);      -- CLIENT_INFO, v$
    --
    DBMS_SESSION.SET_CONTEXT (
        namespace   => sess.app_namespace,
        attribute   => sess.app_user_attr,
        value       => in_user_id,
        username    => in_user_id,
        client_id   => sess.get_client_id(in_user_id)
    );
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
BEGIN
    sess.clear_session();
    --sess.clear_session('JKVETINA');  -- to retain or set user_id
END;
/
```

```sql
SELECT * FROM session_context ORDER BY 1, 2;
```

<br />
