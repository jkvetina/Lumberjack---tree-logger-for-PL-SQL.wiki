# `sess.get_user_id`

Repository spec: [`sess.get_user_id`](../blob/master/packages/sess.spec.sql#get_user_id),
body: [`sess.get_user_id`](../blob/master/packages/sess.sql#get_user_id)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_user_id
RETURN sessions.user_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (11 lines)</summary><p>

```sql
FUNCTION get_user_id
RETURN sessions.user_id%TYPE AS
BEGIN
    RETURN COALESCE(NULLIF(
        COALESCE (                                              -- APEX first, because it is more reliable
            SYS_CONTEXT('APEX$SESSION', 'APP_USER'),            -- APEX_APPLICATION.G_USER
            SYS_CONTEXT(sess.app_namespace, sess.app_user_attr),
            sess.app_user
        ),
        tree.dml_tables_owner), tree.empty_user);        
END;
```
</p></details>
<!-- END -->
<br />

