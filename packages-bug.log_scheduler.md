# `bug.log_scheduler`

Repository spec: [`bug.log_scheduler`](../blob/master/packages/bug.spec.sql#log_scheduler),
body: [`bug.log_scheduler`](../blob/master/packages/bug.sql#log_scheduler)

This function is designed to store log record with job/scheduler name, `bug.flag_scheduler` flag
and returning `log_id` passed to `DBMS_SCHEDULER` so all logs from it can be linked to this record.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION log_scheduler (
    in_action       debug_log.action_name%TYPE  := NULL,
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

<!-- SOURCE_CODE -->
<details><summary>Show code (19 lines)</summary><p>

```sql
FUNCTION log_scheduler (
    in_action       debug_log.action_name%TYPE  := NULL,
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
        in_flag         => bug.flag_scheduler,
        in_arguments    => bug.get_arguments(in_arg1, in_arg2, in_arg3, in_arg4, in_arg5, in_arg6, in_arg7, in_arg8)
    );
END;
```
</p></details>
<!-- END -->
<br />



#### Minimal example

```sql
```

<br />
