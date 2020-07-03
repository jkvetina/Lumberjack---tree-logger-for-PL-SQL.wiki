# `bug.update_session`

Repository spec: [`bug.update_session`](../blob/master/packages/bug.spec.sql#update_session),
body: [`bug.update_session`](../blob/master/packages/bug.sql#update_session)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE update_session (
    in_user_id          debug_log.user_id%TYPE,
    in_module_name      debug_log.module_name%TYPE,
    in_action_name      debug_log.action_name%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (17 lines)</summary><p>

```sql
PROCEDURE update_session (
    in_user_id          debug_log.user_id%TYPE,
    in_module_name      debug_log.module_name%TYPE,
    in_action_name      debug_log.action_name%TYPE
) AS
BEGIN
    DBMS_SESSION.SET_IDENTIFIER(in_user_id);                                -- CLIENT_IDENTIFIER
    DBMS_APPLICATION_INFO.SET_CLIENT_INFO(in_user_id);                      -- CLIENT_INFO
    --
    IF in_module_name IS NOT NULL THEN
        DBMS_APPLICATION_INFO.SET_MODULE(in_module_name, in_action_name);   -- MODULE, ACTION
    END IF;
    --
    IF in_action_name IS NOT NULL THEN
        DBMS_APPLICATION_INFO.SET_ACTION(in_action_name);                   -- ACTION
    END IF;
END;
```
</p></details>
<!-- END -->
<br />

