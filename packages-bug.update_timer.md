# `bug.update_timer`

Repository spec: [`bug.update_timer`](../blob/master/packages/bug.spec.sql#update_timer),
body: [`bug.update_timer`](../blob/master/packages/bug.sql#update_timer)

This procedure allow you to easily track time spend on `log_module`/`log_action` or any passed `log_id`.

<br />



#### Signature <!-- SIGNATURE -->
<!-- END -->

<details><summary>Show code</summary><p><!-- SOURCE_CODE -->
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
