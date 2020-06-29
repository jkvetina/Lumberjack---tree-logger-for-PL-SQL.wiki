# `bug.log_module`

Repository spec: [`bug.log_module`](../blob/master/packages/bug.spec.sql#log_module),
body: [`bug.log_module`](../blob/master/packages/bug.sql#log_module)

To make this whole project useful and see your logs as a tree you have to add `bug.log_module` calls to beginning of your every procedure.
You are supposed to call this procedure (or function) exactly once in each module.
You can skip functions called in SQL queries to avoid too many rows in [`debug_log`](./tables-debug_log).

There is an aid view [`debug_log_check_modules`](./views-debug_log_check_modules) which will help you to track missing occurrences.

<br />



#### Signature <!-- SIGNATURE F -->

```sql
FUNCTION log_module (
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

<!-- SOURCE_CODE F -->
<details><summary>Show code (18 lines)</summary><p>

```sql
FUNCTION log_module (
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
        in_action_name  => bug.empty_action,
        in_flag         => bug.flag_module,
        in_arguments    => bug.get_arguments(in_arg1, in_arg2, in_arg3, in_arg4, in_arg5, in_arg6, in_arg7, in_arg8)
    );
END;
```
</p></details>
<!-- END -->
<br />



#### Overloaded variant used inside schedulers <!-- SIGNATURE P 3 -->

```sql
PROCEDURE log_module (
    in_scheduler_id     debug_log.log_id%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE P 3 -->
<details><summary>Show code (29 lines)</summary><p>

```sql
PROCEDURE log_module (
    in_scheduler_id     debug_log.log_id%TYPE
) AS
    rec_user_id         debug_log.user_id%TYPE;
    rec_action_name     debug_log.action_name%TYPE;
    rec_contexts        debug_log.contexts%TYPE;
    out_log_id          debug_log.log_id%TYPE;
BEGIN
    SELECT e.user_id, e.action_name, e.contexts
    INTO rec_user_id, rec_action_name, rec_contexts
    FROM debug_log e
    WHERE e.log_id = in_scheduler_id;

    -- recover app context values from log and set user
    ctx.apply_contexts(rec_contexts);
    ctx.set_user_id(rec_user_id);
    --
    -- FIX THIS SHIT^ missing parent_id
    -- cant put it after out_log_id either because it break tree
    --

    -- create log as the last action in this procedure
    out_log_id := bug.log__ (
        in_action_name  => rec_action_name,
        in_flag         => bug.flag_module,
        in_arguments    => rec_action_name || '_' || in_scheduler_id,
        in_parent_id    => in_scheduler_id
    );
END;
```
</p></details>
<!-- END -->

For scheduler demo see [`bug.log_scheduler`](./packages-bug.log_scheduler).

<br />



#### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- your code
    NULL;
END;
```

<br />



#### Track module with arguments and optional timer

```sql
PROCEDURE your_procedure (
    in_argument1    VARCHAR2,
    in_argument2    NUMBER,
    in_argument3    DATE
) AS
BEGIN
    bug.log_module(in_argument1, in_argument2, in_argument3);

    -- your code
    NULL;

    bug.update_timer();
END;
```

<br />



#### Using assigned `log_id`

```sql
PROCEDURE your_procedure
AS
    log_id debug_log.log_id%TYPE;
BEGIN
    log_id := bug.log_module();

    -- your code
    NULL;
END;
```

<br />
