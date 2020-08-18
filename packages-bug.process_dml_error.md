# `bug.process_dml_error`

Repository spec: [`bug.purge_old`](../blob/master/packages/bug.spec.sql#process_dml_error),
body: [`bug.purge_old`](../blob/master/packages/bug.sql#process_dml_error)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE process_dml_error (
    in_log_id           debug_log.log_id%TYPE,
    in_error_table      VARCHAR2,   -- remove references to debug_log_dml_errors view
    in_table_name       VARCHAR2,   -- because it can get invalidated too often
    in_table_rowid      VARCHAR2,
    in_action           VARCHAR2
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (36 lines)</summary><p>

```sql
PROCEDURE process_dml_error (
    in_log_id           debug_log.log_id%TYPE,
    in_error_table      VARCHAR2,   -- remove references to debug_log_dml_errors view
    in_table_name       VARCHAR2,   -- because it can get invalidated too often
    in_table_rowid      VARCHAR2,
    in_action           VARCHAR2
) AS
    payload             debug_log_lobs.payload_clob%TYPE;
    error_id            debug_log_lobs.log_id%TYPE;
BEGIN
    bug.log_module(in_log_id, in_error_table, in_table_name, in_table_rowid, in_action);
    --
    payload := bug.get_dml_query (
        in_log_id       => in_log_id,
        in_table_name   => in_table_name,
        in_table_rowid  => in_table_rowid,
        in_action       => in_action
    );
    --
    SELECT MIN(e.log_id) INTO error_id  -- find row with actual error
    FROM debug_log e
    WHERE e.created_at      >= TRUNC(SYSDATE)
        AND e.log_parent    = in_log_id
        AND e.flag          = bug.flag_error;
    --
    bug.attach_clob (
        in_payload      => payload,
        in_lob_name     => 'DML_ERROR',
        in_log_id       => NVL(error_id, in_log_id)
    );

    -- remove from DML ERR table
    EXECUTE IMMEDIATE
        'DELETE FROM ' || in_error_table ||
        ' WHERE ora_err_tag$ = ' || in_log_id;
END;
```
</p></details>
<!-- END -->
<br />

