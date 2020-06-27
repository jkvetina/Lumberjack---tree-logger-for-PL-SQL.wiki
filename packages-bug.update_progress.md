# `bug.update_progress`

Repository spec: [`bug.update_progress`](../blob/master/packages/bug.spec.sql#update_progress),
body: [`bug.update_progress`](../blob/master/packages/bug.sql#update_progress)

This procedure allow you to easily track long operations thru `debug_log` records (`bug.flags_longops` flag) and also in system views `v$session` and `v$session_longops` as you would call `DBMS_APPLICATION_INFO.SET_SESSION_LONGOPS` yourself.

If you pass `0` or `NULL` as `in_progress` it starts new tracking. You will see percentage done in `debug_log.arguments` column and time spent in `debug_log.timer` column.

<br />



#### Signature <!-- SIGNATURE -->

```sql
    PROCEDURE update_progress (
        in_progress         NUMBER := NULL  -- in percent (0-1)
    );
```
<!-- END -->

<details><summary>Show code</summary><p><!-- SOURCE_CODE -->

```sql
    PROCEDURE update_progress (
        in_progress         NUMBER := NULL
    ) AS
        PRAGMA AUTONOMOUS_TRANSACTION;
        --
        slno                BINARY_INTEGER;
        rec                 debug_log%ROWTYPE;
    BEGIN
        bug.get_caller_info (   -- basically who called this
            out_module_name     => rec.module_name,
            out_module_line     => rec.module_line,
            out_module_depth    => rec.module_depth,
            out_parent_id       => rec.log_parent
        );
```
<!-- END -->
</p></details>
<br />



#### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- create as many steps you need
    FOR i IN 0 .. 100 LOOP
        bug.update_progress (
            in_progress => i / 100  -- track percentage
        );

        -- your code
        NULL;
        --DBMS_SESSION.SLEEP(DBMS_RANDOM.VALUE() / 1);
    END LOOP;
END;
```

<br />
