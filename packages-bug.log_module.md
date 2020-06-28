# `bug.log_module`

Repository spec: [`bug.log_module`](../blob/master/packages/bug.spec.sql#log_module),
body: [`bug.log_module`](../blob/master/packages/bug.sql#log_module)

To make this whole project useful and see your logs as a tree you have to add `bug.log_module` calls to beginning of your every procedure.
You are supposed to call this procedure (or function) exactly once in each module.
You can skip functions called in SQL queries to avoid too many rows in [`debug_log`](./tables-debug_log).

There is an aid view [`debug_log_check_modules`](./views-debug_log_check_modules) which will help you to track missing occurrences.

<br />



#### Signature <!-- SIGNATURE -->
<!-- END -->

<!-- SOURCE_CODE -->
<!-- END -->
<br />



#### Overloaded variant used inside schedulers <!-- SIGNATURE 2 -->
<!-- END -->

<!-- SOURCE_CODE 2 -->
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
