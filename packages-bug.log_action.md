# `bug.log_action`

Repository spec: [`bug.log_action`](../blob/master/packages/bug.spec.sql#log_action),
body: [`bug.log_action`](../blob/master/packages/bug.sql#log_action)

The function/procedure is especially useful in long modules. You can think about it as an inner `bug.log_module`.\
It allows you to store passed `in_action` name in `debug_log.action_name` column with optional 8 arguments.

All following `bug` calls will be linked to this action (`debug_log.log_parent`) instead of last `bug.log_module` call.

<br />



#### Signature <!-- SIGNATURE -->

```sql
    FUNCTION log_action (
        in_action       debug_log.action_name%TYPE,
        in_arg1         debug_log.arguments%TYPE    := NULL,
        in_arg2         debug_log.arguments%TYPE    := NULL,
        in_arg3         debug_log.arguments%TYPE    := NULL,
        in_arg4         debug_log.arguments%TYPE    := NULL,
        in_arg5         debug_log.arguments%TYPE    := NULL,
        in_arg6         debug_log.arguments%TYPE    := NULL,
        in_arg7         debug_log.arguments%TYPE    := NULL,
        in_arg8         debug_log.arguments%TYPE    := NULL
    )
    RETURN debug_log.log_id%TYPE;
```
<!-- END -->

<details><summary>Show code</summary><p><!-- SOURCE_CODE -->

```sql
    FUNCTION log_action (
        in_action       debug_log.action_name%TYPE,
        in_arg1         debug_log.arguments%TYPE    := NULL,
        in_arg2         debug_log.arguments%TYPE    := NULL,
        in_arg3         debug_log.arguments%TYPE    := NULL,
        in_arg4         debug_log.arguments%TYPE    := NULL,
        in_arg5         debug_log.arguments%TYPE    := NULL,
        in_arg6         debug_log.arguments%TYPE    := NULL,
        in_arg7         debug_log.arguments%TYPE    := NULL,
        in_arg8         debug_log.arguments%TYPE    := NULL
    )
    RETURN debug_log.log_id%TYPE AS
    BEGIN
        RETURN bug.log__ (
            in_action_name  => in_action,
            in_flag         => bug.flag_action,
            in_arguments    => bug.get_arguments(in_arg1, in_arg2, in_arg3, in_arg4, in_arg5, in_arg6, in_arg7, in_arg8)
        );
    END;
```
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
