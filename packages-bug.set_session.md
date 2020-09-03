# `bug.set_session`

Repository spec: [`bug.set_session`](../blob/master/packages/bug.spec.sql#set_session),
body: [`bug.set_session`](../blob/master/packages/bug.sql#set_session)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE set_session (
    in_module_name      logs.module_name%TYPE,
    in_action_name      logs.action_name%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (13 lines)</summary><p>

```sql
PROCEDURE set_session (
    in_module_name      logs.module_name%TYPE,
    in_action_name      logs.action_name%TYPE
) AS
BEGIN
    IF in_module_name IS NOT NULL THEN
        DBMS_APPLICATION_INFO.SET_MODULE(in_module_name, in_action_name);   -- USERENV.MODULE, ACTION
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
