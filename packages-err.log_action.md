# `err.log_action`

The [`err.log_action`](../blob/master/packages/err.spec.sql#log_action) call is especially useful in long procedures. You can think about it as an inner `err.log_module`.\
It allows you to store passed `in_action` name in `logs.action_name` column with optional 8 arguments.

All following `err` calls will be linked to this action (`logs.log_parent`) instead of last `err.log_module` call.

<br />



#### Source code (18 lines)

```sql
FUNCTION log_action (
    in_action       logs.action_name%TYPE,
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
    RETURN err.log__ (
        in_action_name  => in_action,
        in_flag         => err.flag_action,
        in_arguments    => err.get_arguments(in_arg1, in_arg2, in_arg3, in_arg4, in_arg5, in_arg6, in_arg7, in_arg8)
    );
END;
```

> This function also exists as a procedure which calles this function but without returning `log_id` value.

<br />



#### Split long procedure into several actions

```sql
PROCEDURE your_procedure AS
BEGIN
    err.log_action();
    err.log_action('1ST_PART');

    -- your code
    NULL;

    err.log_action('2ND_PART');

    -- your code
    NULL;

    err.log_action('3RD_PART');

    -- your code
    NULL;
END;
```

<br />

