# `tree.create_dml_tables`

Repository spec: [`tree.purge_old`](../blob/master/packages/tree.spec.sql#create_dml_tables),
body: [`tree.purge_old`](../blob/master/packages/tree.sql#create_dml_tables)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE create_dml_tables (
    in_table_like       logs.module_name%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (38 lines)</summary><p>

```sql
PROCEDURE create_dml_tables (
    in_table_like       logs.module_name%TYPE
) AS
BEGIN
    tree.log_module(in_table_like);
    -- process existing data first
    bug_process_dml_errors(in_table_like);  -- it calls tree.process_dml_error

    -- drop existing tables
    tree.drop_dml_tables(in_table_like);

    -- create DML log tables for all tables
    FOR c IN (
        SELECT
            t.table_name                            AS data_table,
            t.table_name || tree.dml_tables_postfix  AS error_table
        FROM user_tables t
        WHERE t.table_name LIKE UPPER(in_table_like)
    ) LOOP
        tree.log_debug(c.data_table, c.error_table);
        --
        DBMS_ERRLOG.CREATE_ERROR_LOG (
            dml_table_name          => USER || '.' || c.data_table,
            err_log_table_owner     => tree.dml_tables_owner,
            err_log_table_name      => c.error_table,
            skip_unsupported        => TRUE
        );
        --
        IF tree.dml_tables_owner != USER THEN
            EXECUTE IMMEDIATE
                'GRANT ALL ON ' || tree.dml_tables_owner || '.' || c.error_table ||
                ' TO ' || USER;
        END IF;
    END LOOP;

    -- refresh view
    tree.create_dml_errors_view();
END;
```
</p></details>
<!-- END -->
<br />

