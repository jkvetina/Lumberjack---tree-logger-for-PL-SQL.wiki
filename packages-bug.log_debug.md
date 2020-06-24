# `bug.log_debug`

Source code: [`bug.log_debug`](../blob/master/packages/bug.spec.sql#log_debug)

<br />



#### Source code

```sql
FUNCTION log_debug (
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
        in_action_name  => NULL,
        in_flag         => bug.flag_debug,
        in_arguments    => bug.get_arguments(in_arg1, in_arg2, in_arg3, in_arg4, in_arg5, in_arg6, in_arg7, in_arg8)
    );
END;
```

> This function also exists as a procedure which calles this function but without returning `log_id` value.

<br />



#### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- your code
    NULL;

    -- log up to 8 arguments
    bug.log_debug();
END;
```

<br />
