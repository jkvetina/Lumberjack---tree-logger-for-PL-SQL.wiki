# `tree.log_module`

Repository spec: [`tree.log_module`](../blob/master/packages/tree.spec.sql#log_module),
body: [`tree.log_module`](../blob/master/packages/tree.sql#log_module)

To make this whole project useful and see your logs as a tree you have to add `tree.log_module` calls to beginning of your every procedure.
You are supposed to call this procedure (or function) exactly once in each module.
You can skip functions called in SQL queries to avoid too many rows in [`logs`](./tables-logs).

There is an aid view [`logs_check_modules`](./views-logs_check_modules) which will help you to track missing occurrences.

Check [`logs_tree`](./views-logs_tree) view.

<br />



#### Signature <!-- SIGNATURE F -->

```sql
FUNCTION log_module (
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

<!-- SOURCE_CODE F -->
<details><summary>Show code (18 lines)</summary><p>

```sql
FUNCTION log_module (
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
    RETURN tree.log__ (
        in_action_name  => tree.empty_action,
        in_flag         => tree.flag_module,
        in_arguments    => tree.get_arguments(in_arg1, in_arg2, in_arg3, in_arg4, in_arg5, in_arg6, in_arg7, in_arg8)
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
    tree.log_module();

    -- your code
    NULL;
END;
```

<br />



### Track module with arguments and optional timer

```sql
PROCEDURE your_procedure (
    in_argument1    VARCHAR2,
    in_argument2    NUMBER,
    in_argument3    DATE
) AS
BEGIN
    tree.log_module(in_argument1, in_argument2, in_argument3);

    -- your code
    NULL;

    tree.update_timer();
END;
```

<br />



### Using assigned `log_id`

```sql
PROCEDURE your_procedure
AS
    log_id logs.log_id%TYPE;
BEGIN
    log_id := tree.log_module();

    -- your code
    NULL;
END;
```

<br />
