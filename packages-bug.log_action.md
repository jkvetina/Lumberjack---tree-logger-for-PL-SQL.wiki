# `bug.log_action`

Repository spec: [`bug.log_action`](../blob/master/packages/bug.spec.sql#log_action),
body: [`bug.log_action`](../blob/master/packages/bug.sql#log_action)

The function/procedure is especially useful in long modules. You can think about it as an inner `bug.log_module`.\
It allows you to store passed `in_action` name in `debug_log.action_name` column with optional 8 arguments.

All following `bug` calls will be linked to this action (`debug_log.log_parent`) instead of last `bug.log_module` call.

<br />



#### Signature <!-- SIGNATURE -->
<!-- END -->

<details><summary>Show code</summary><p><!-- SOURCE_CODE -->
<!-- END -->
</p></details>
<br />



#### Split long procedure into several actions

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_action();
    bug.log_action('1ST_PART');

    -- your code
    NULL;

    bug.log_action('2ND_PART');

    -- your code
    NULL;

    bug.log_action('3RD_PART');

    -- your code
    NULL;
END;
```

<br />
