# `tree.update_timer`

Repository spec: [`tree.update_timer`](../blob/master/packages/tree.spec.sql#update_timer),
body: [`tree.update_timer`](../blob/master/packages/tree.sql#update_timer)

This procedure allow you to easily track time spend on `log_module`/`log_action` or any passed `log_id`.

It also stops profiler (`DBMS_PROFILER`, `DBMS_HPROF`) and code coverage (`DBMS_PLSQL_CODE_COVERAGE`)\
initiated in [`tree.log_module`](./packages-tree.log_module) based on settings in [`logs_setup`](./tables-logs_setup) table.

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE update_timer (
    in_log_id           logs.log_id%TYPE    := NULL
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (47 lines)</summary><p>

```sql
PROCEDURE update_timer (
    in_log_id           logs.log_id%TYPE        := NULL
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    rec                 logs%ROWTYPE;
BEGIN
    IF in_log_id IS NULL THEN
        tree.get_caller__ (
            in_parent_id        => in_log_id,
            out_module_name     => rec.module_name,
            out_module_line     => rec.module_line,
            out_parent_id       => rec.log_parent
        );
    END IF;

    -- when updating timer for same module which initiated start_profiler
    $IF $$PROFILER_INSTALLED $THEN
        IF rec.flag != tree.flag_profiler
            AND rows_profiler.COUNT > 0
            AND curr_profiler_id IS NOT NULL
            AND (
                in_log_id           IN (curr_profiler_id, parent_profiler_id)
                OR rec.log_parent   IN (curr_profiler_id, parent_profiler_id)
            )
        THEN
            tree.stop_profiler(COALESCE(in_log_id, rec.log_parent));
        END IF;
    $END

    -- update timer
    UPDATE logs e
    SET e.timer =
        LPAD(EXTRACT(HOUR   FROM LOCALTIMESTAMP - e.created_at), 2, '0') || ':' ||
        LPAD(EXTRACT(MINUTE FROM LOCALTIMESTAMP - e.created_at), 2, '0') || ':' ||
        RPAD(REGEXP_REPLACE(
            REGEXP_REPLACE(EXTRACT(SECOND FROM LOCALTIMESTAMP - e.created_at), '^[\.,]', '00,'),
            '^(\d)[\.,]', '0\1,'
        ), 9, '0')
    WHERE e.log_id = COALESCE(in_log_id, rec.log_parent);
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
    tree.log_module();

    -- your code
    NULL;

    -- update logs.timer for this module
    tree.update_timer();
END;
```

<br />



### Track time for specific log record

```sql
PROCEDURE your_procedure AS
    log_id logs.log_id%TYPE;
BEGIN
    tree.log_module();

    -- get log_id before your code (log_module, log_action, log_detree...)
    log_id := tree.log_debug('STARTING_SOMETHING_LONG');  -- any log_[flag] function

    -- run your code
    NULL;

    -- update logs.timer for specific log_id
    tree.update_timer(log_id);
END;
```

<br />
