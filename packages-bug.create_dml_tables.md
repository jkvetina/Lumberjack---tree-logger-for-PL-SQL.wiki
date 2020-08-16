# `bug.create_dml_tables`

Repository spec: [`bug.purge_old`](../blob/master/packages/bug.spec.sql#create_dml_tables),
body: [`bug.purge_old`](../blob/master/packages/bug.sql#create_dml_tables)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE create_dml_tables (
    in_table_like       debug_log.module_name%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (42 lines)</summary><p>

```sql
PROCEDURE create_dml_tables (
    in_table_like       debug_log.module_name%TYPE
) AS
BEGIN
    bug.log_module(in_table_like);
    --
    -- @TODO check callstack from anon block
    --

    -- process existing data first
    bug_process_dml_errors(in_table_like);  -- it calls bug.process_dml_error

    -- drop existing tables
    bug.drop_dml_tables(in_table_like);

    -- create DML log tables for all tables
    FOR c IN (
        SELECT
            t.table_name                            AS data_table,
            t.table_name || bug.dml_tables_postfix  AS error_table
        FROM user_tables t
        WHERE t.table_name LIKE UPPER(in_table_like)
    ) LOOP
        bug.log_debug(c.data_table, c.error_table);
        --
        DBMS_ERRLOG.CREATE_ERROR_LOG (
            dml_table_name          => USER || '.' || c.data_table,
            err_log_table_owner     => bug.dml_tables_owner,
            err_log_table_name      => c.error_table,
            skip_unsupported        => TRUE
        );
        --
        IF bug.dml_tables_owner != USER THEN
            EXECUTE IMMEDIATE
                'GRANT ALL ON ' || bug.dml_tables_owner || '.' || c.error_table ||
                ' TO ' || USER;
        END IF;
    END LOOP;

    -- refresh view
    bug.create_dml_errors_view();
END;
```
</p></details>
<!-- END -->
<br />

