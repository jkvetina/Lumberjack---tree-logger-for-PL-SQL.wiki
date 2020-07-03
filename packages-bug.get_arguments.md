# `bug.get_arguments`

Repository spec: [`bug.get_arguments`](../blob/master/packages/bug.spec.sql#get_arguments),
body: [`bug.get_arguments`](../blob/master/packages/bug.sql#get_arguments)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_arguments (
    in_arg1         debug_log.arguments%TYPE    := NULL,
    in_arg2         debug_log.arguments%TYPE    := NULL,
    in_arg3         debug_log.arguments%TYPE    := NULL,
    in_arg4         debug_log.arguments%TYPE    := NULL,
    in_arg5         debug_log.arguments%TYPE    := NULL,
    in_arg6         debug_log.arguments%TYPE    := NULL,
    in_arg7         debug_log.arguments%TYPE    := NULL,
    in_arg8         debug_log.arguments%TYPE    := NULL
)
RETURN debug_log.arguments%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (22 lines)</summary><p>

```sql
FUNCTION get_arguments (
    in_arg1         debug_log.arguments%TYPE    := NULL,
    in_arg2         debug_log.arguments%TYPE    := NULL,
    in_arg3         debug_log.arguments%TYPE    := NULL,
    in_arg4         debug_log.arguments%TYPE    := NULL,
    in_arg5         debug_log.arguments%TYPE    := NULL,
    in_arg6         debug_log.arguments%TYPE    := NULL,
    in_arg7         debug_log.arguments%TYPE    := NULL,
    in_arg8         debug_log.arguments%TYPE    := NULL
)
RETURN debug_log.arguments%TYPE AS
BEGIN
    RETURN SUBSTR(RTRIM(
        in_arg1 || bug.splitter ||
        in_arg2 || bug.splitter ||
        in_arg3 || bug.splitter ||
        in_arg4 || bug.splitter ||
        in_arg5 || bug.splitter ||
        in_arg6 || bug.splitter ||
        in_arg7 || bug.splitter ||
        in_arg8, bug.splitter), 1, bug.length_arguments);
END;
```
</p></details>
<!-- END -->
<br />

