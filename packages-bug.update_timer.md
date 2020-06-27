# `bug.update_timer`

Repository spec: [`bug.update_timer`](../blob/master/packages/bug.spec.sql#update_timer),
body: [`bug.update_timer`](../blob/master/packages/bug.sql#update_timer)

This procedure allow you to easily track time spend on `log_module`/`log_action` or any passed `log_id`.

<br />



#### Signature <!-- SIGNATURE -->

```sql
    PROCEDURE update_timer (
        in_log_id           debug_log.log_id%TYPE := NULL
    );
```
<!-- END -->

<details><summary>Show code</summary><p><!-- SOURCE_CODE -->

```sql
    PROCEDURE update_timer (
        in_log_id           debug_log.log_id%TYPE := NULL
    ) AS
        PRAGMA AUTONOMOUS_TRANSACTION;
        --
        rec                 debug_log%ROWTYPE;
    BEGIN
        IF in_log_id IS NULL THEN
            bug.get_caller_info (   -- basically who called this
                out_module_name     => rec.module_name,
                out_module_line     => rec.module_line,
                out_module_depth    => rec.module_depth,
                out_parent_id       => rec.log_parent
            );
        END IF;
        --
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
<!-- END -->
</p></details>
<br />



#### Minimal example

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



#### Track time for specific log record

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
