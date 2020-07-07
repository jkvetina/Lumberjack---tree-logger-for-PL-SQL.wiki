# `bug.update_timer`

Repository spec: [`bug.update_timer`](../blob/master/packages/bug.spec.sql#update_timer),
body: [`bug.update_timer`](../blob/master/packages/bug.sql#update_timer)

This procedure allow you to easily track time spend on `log_module`/`log_action` or any passed `log_id`.

It also stops profilers (`DBMS_PROFILER`, `DBMS_HPROF`) and code coverage (`DBMS_PLSQL_CODE_COVERAGE`)\
initiated in [`bug.log_module`](./packages-bug.log_module) based on settings in [`debug_log_setup`](./tables-debug_log_setup) table.

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE update_timer (
    in_log_id           debug_log.log_id%TYPE := NULL
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (52 lines)</summary><p>

```sql
PROCEDURE update_timer (
    in_log_id           debug_log.log_id%TYPE := NULL
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    rec                 debug_log%ROWTYPE;
BEGIN
    IF in_log_id IS NULL THEN
        bug.get_caller (        -- basically who called this
            out_module_name     => rec.module_name,
            out_module_line     => rec.module_line,
            out_module_depth    => rec.module_depth,
            out_parent_id       => rec.log_parent
        );
    END IF;

    -- stop profilers
    $IF $$PROFILER_INSTALLED $THEN
        IF NVL(in_log_id, rec.log_parent) IN (curr_profiler_id, parent_profiler_id) THEN
            IF bug.output_enabled THEN
                DBMS_OUTPUT.PUT_LINE('  > STOP_PROFILER');
            END IF;
            DBMS_PROFILER.STOP_PROFILER;
        END IF;
    $END    
    --
    $IF $$COVERAGE_INSTALLED $THEN
        IF NVL(in_log_id, rec.log_parent) IN (curr_coverage_id, parent_coverage_id) THEN
            IF bug.output_enabled THEN
                DBMS_OUTPUT.PUT_LINE('  > STOP_COVERAGE');
            END IF;
            DBMS_PLSQL_CODE_COVERAGE.STOP_COVERAGE;
        END IF;
    $END    

    -- update timer
    UPDATE debug_log e
    SET e.timer =
        LPAD(EXTRACT(HOUR   FROM LOCALTIMESTAMP - e.created_at), 2, '0') || ':' ||
        LPAD(EXTRACT(MINUTE FROM LOCALTIMESTAMP - e.created_at), 2, '0') || ':' ||
        RPAD(REGEXP_REPLACE(
            REGEXP_REPLACE(EXTRACT(SECOND FROM LOCALTIMESTAMP - e.created_at), '^[\.,]', '00,'),
            '^(\d)[\.,]', '0\1,'
        ), 9, '0')
    WHERE e.log_id = NVL(in_log_id, rec.log_parent);
    --
    COMMIT;
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE;
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- your code
    NULL;

    -- update debug_log.timer for this module
    bug.update_timer();
END;
```

<br />



### Track time for specific log record

```sql
PROCEDURE your_procedure AS
    log_id debug_log.log_id%TYPE;
BEGIN
    bug.log_module();

    -- your code
    log_id := bug.log_debug('STARTING_SOMETHING_LONG');  -- any log_* function
    NULL;

    -- update debug_log.timer for specific log_id
    bug.update_timer(log_id);
END;
```

<br />
