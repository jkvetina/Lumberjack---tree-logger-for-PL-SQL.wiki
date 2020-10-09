# `tree.is_listed`

Repository spec: [`tree.is_listed`](../blob/master/packages/tree.spec.sql#is_listed),
body: [`tree.is_listed`](../blob/master/packages/tree.sql#is_listed)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION is_listed (
    in_list         arr_log_setup,
    in_row          logs%ROWTYPE
)
RETURN BOOLEAN;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (19 lines)</summary><p>

```sql
FUNCTION is_listed (
    in_list         arr_log_setup,
    in_row          logs%ROWTYPE
)
RETURN BOOLEAN AS
BEGIN
    FOR i IN 1 .. in_list.COUNT LOOP
        IF (in_row.page_id              = in_list(i).page_id            OR in_list(i).page_id       IS NULL)
            AND (in_row.user_id         LIKE in_list(i).user_id         OR in_list(i).user_id       IS NULL)
            AND (in_row.module_name     LIKE in_list(i).module_name     OR in_list(i).module_name   IS NULL)
            AND (in_row.flag            = in_list(i).flag               OR in_list(i).flag          IS NULL)
            AND (sess.get_role_id_status(in_list(i).role_id)            OR in_list(i).role_id       IS NULL)
        THEN
            RETURN TRUE;
        END IF;
    END LOOP;
    --
    RETURN FALSE;
END;
```
</p></details>
<!-- END -->
<br />

