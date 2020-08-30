# `bug.log_warning`

Repository spec: [`bug.log_warning`](../blob/master/packages/bug.spec.sql#log_warning),
body: [`bug.log_warning`](../blob/master/packages/bug.sql#log_warning)

This function/procedure is similar to `bug.log_debug` but it uses `bug.flag_warning` flag and takes optional `in_action` argument
which is stored as `logs.action_name` for easier identification when viewing logs.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION log_warning (
    in_action       logs.action_name%TYPE   := NULL,
    in_arg1         logs.arguments%TYPE     := NULL,
    in_arg2         logs.arguments%TYPE     := NULL,
    in_arg3         logs.arguments%TYPE     := NULL,
    in_arg4         logs.arguments%TYPE     := NULL,
    in_arg5         logs.arguments%TYPE     := NULL,
    in_arg6         logs.arguments%TYPE     := NULL,
    in_arg7         logs.arguments%TYPE     := NULL,
    in_arg8         logs.arguments%TYPE     := NULL
)
RETURN logs.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (19 lines)</summary><p>

```sql
FUNCTION log_warning (
    in_action       logs.action_name%TYPE   := NULL,
    in_arg1         logs.arguments%TYPE     := NULL,
    in_arg2         logs.arguments%TYPE     := NULL,
    in_arg3         logs.arguments%TYPE     := NULL,
    in_arg4         logs.arguments%TYPE     := NULL,
    in_arg5         logs.arguments%TYPE     := NULL,
    in_arg6         logs.arguments%TYPE     := NULL,
    in_arg7         logs.arguments%TYPE     := NULL,
    in_arg8         logs.arguments%TYPE     := NULL
)
RETURN logs.log_id%TYPE AS
BEGIN
    RETURN bug.log__ (
        in_action_name  => in_action,
        in_flag         => bug.flag_warning,
        in_arguments    => bug.get_arguments(in_arg1, in_arg2, in_arg3, in_arg4, in_arg5, in_arg6, in_arg7, in_arg8)
    );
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

    -- log warning name/code and up to 8 arguments
    bug.log_warning('WARNING_CODE');
END;
```

<br />
