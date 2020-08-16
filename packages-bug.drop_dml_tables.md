# `bug.drop_dml_tables`

Repository spec: [`bug.purge_old`](../blob/master/packages/bug.spec.sql#drop_dml_tables),
body: [`bug.purge_old`](../blob/master/packages/bug.sql#drop_dml_tables)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE drop_dml_tables (
    in_table_like       debug_log.module_name%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (21 lines)</summary><p>

```sql
PROCEDURE drop_dml_tables (
    in_table_like       debug_log.module_name%TYPE
) AS
BEGIN
    bug.log_module(in_table_like);
    --
    FOR c IN (
        SELECT t.owner, t.table_name
        FROM all_tables t
        WHERE t.owner           = bug.dml_tables_owner
            AND t.table_name    LIKE UPPER(in_table_like) || bug.dml_tables_postfix
    ) LOOP
        bug.log_debug(c.table_name, c.owner);
        --
        EXECUTE IMMEDIATE
            'DROP TABLE ' || c.owner || '.' || c.table_name || ' PURGE';
    END LOOP;

    -- refresh view
    bug.create_dml_errors_view();
END;
```
</p></details>
<!-- END -->
<br />

