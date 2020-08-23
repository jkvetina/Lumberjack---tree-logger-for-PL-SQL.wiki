# `bug.raise_error`

Repository spec: [`bug.raise_error`](../blob/master/packages/bug.spec.sql#raise_error),
body: [`bug.raise_error`](../blob/master/packages/bug.sql#raise_error)

This function/procedure is used when you need to log error
and raise application exception with `in_action|log_id` as name.\
`SQL%CODE` defined in `bug.app_exception_code` is used.

<br />



#### Signature <!-- SIGNATURE FUNCTION -->

```sql
PROCEDURE raise_error (
    in_action       debug_log.action_name%TYPE  := NULL,
    in_arg1         debug_log.arguments%TYPE    := NULL,
    in_arg2         debug_log.arguments%TYPE    := NULL,
    in_arg3         debug_log.arguments%TYPE    := NULL,
    in_arg4         debug_log.arguments%TYPE    := NULL,
    in_arg5         debug_log.arguments%TYPE    := NULL,
    in_arg6         debug_log.arguments%TYPE    := NULL,
    in_arg7         debug_log.arguments%TYPE    := NULL,
    in_arg8         debug_log.arguments%TYPE    := NULL
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (33 lines)</summary><p>

```sql
PROCEDURE raise_error (
    in_action       debug_log.action_name%TYPE  := NULL,
    in_arg1         debug_log.arguments%TYPE    := NULL,
    in_arg2         debug_log.arguments%TYPE    := NULL,
    in_arg3         debug_log.arguments%TYPE    := NULL,
    in_arg4         debug_log.arguments%TYPE    := NULL,
    in_arg5         debug_log.arguments%TYPE    := NULL,
    in_arg6         debug_log.arguments%TYPE    := NULL,
    in_arg7         debug_log.arguments%TYPE    := NULL,
    in_arg8         debug_log.arguments%TYPE    := NULL
) AS
    log_id          debug_log.log_id%TYPE;
    action_name     debug_log.action_name%TYPE;
BEGIN
    action_name     := COALESCE(in_action, bug.get_caller_name(), 'UNEXPECTED_ERROR');
    log_id          := bug.log_error (
        in_action   => action_name,
        in_arg1     => in_arg1,
        in_arg2     => in_arg2,
        in_arg3     => in_arg3,
        in_arg4     => in_arg4,
        in_arg5     => in_arg5,
        in_arg6     => in_arg6,
        in_arg7     => in_arg7,
        in_arg8     => in_arg8
    );
    --
    --RAISE bug.app_exception;
    -- we could raise this^, but without custom message
    -- so we append same code but with message to current err_stack
    -- and we can intercept this code in calls above
    RAISE_APPLICATION_ERROR(bug.app_exception_code, action_name || bug.splitter || log_id, TRUE);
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

    -- log error name/code with up to 8 arguments and raise exception
    bug.raise_error('ERROR_CODE');
END;
```

<br />



### Intercept app exceptions to avoid stacking in log

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- call code with raise_error inside
    BEGIN
        bug.log_module();
        bug.raise_error('ERROR_CODE');
    END;
EXCEPTION
WHEN bug.app_exception THEN  -- intercept app exception
    NULL;
    DBMS_OUTPUT.PUT_LINE('ALREADY STORED IN LOG');
END;
```

<br />
