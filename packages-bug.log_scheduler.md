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

##### 1) create job procedure

```sql
CREATE OR REPLACE PROCEDURE run_job_something (
    in_log_id       debug_log.log_id%TYPE
) AS
BEGIN
    bug.log_module (  -- mandatory part to link job to existing log_id
        in_scheduler_id => in_log_id
    );

    -- your code
    bug.log_result('YOUR_CODE');
    --
    bug.update_timer();  -- optional
EXCEPTION
WHEN OTHERS THEN
    bug.raise_error();
END;
```



##### 2) create and start job by user

```sql
DECLARE
    log_id      debug_log.log_id%TYPE;
    job_name    debug_log.action_name%TYPE  := 'JUST_CHILLING';
BEGIN
    bug.log_module('CREATE_ONE_TIME_JOB_BY_USER');

    -- login and store store contexts to table so they can be accessed by different session
    ctx.set_user_id('JKVETINA');
    ctx.update_contexts();

    -- create log record, return assigned id and pass this to job to use it as parent
    log_id := bug.log_scheduler(job_name);
    --
    DBMS_SCHEDULER.CREATE_JOB(job_name || '_' || log_id,
        job_type            => 'PLSQL_BLOCK',
        job_action          => 'BEGIN run_job_something(' || log_id || '); END;',
        start_date          => SYSDATE,
        enabled             => TRUE,
        auto_drop           => TRUE
    );
    COMMIT;
    --
    bug.update_timer();
    bug.set_tree_id(bug.get_root_id(log_id));
END;
```



##### 3) check log table

```sql
SELECT t.log_id, t.user_id, t.flag, t.action_name, t.module_name, t.arguments, t.contexts, t.session_db
FROM debug_log_tree t;
```

| LOG_ID | USER_ID | FLAG | ACTION_NAME | MODULE_NAME | ARGUMENTS | CONTEXTS | SESSION_DB |
| -----: | :------ | :--: | :---------- | :---------- | :-------- | :------- | ---------: |
| 10000 | JKVETINA | M |                | `__anonymous_block`                       | CREATE_ONE_TIME_JOB_BY_USER   | Y | 29.31589  |
| 10001 | JKVETINA | M |                | &emsp; `CTX.SET_USER_ID`                  | JKVETINA                      | Y | 29.31589  |
| 10002 | JKVETINA | M |                | &emsp; `CTX.UPDATE_CONTEXTS`              | JKVETINA|0|29.31589           | Y | 29.31589  |
| 10003 | JKVETINA | S | JUST_CHILLING  | &emsp; `__anonymous_block`                |                               |   | 29.31589  |
| 10006 | JKVETINA | M | JUST_CHILLING  | &emsp; &emsp; `RUN_JOB_SOMETHING`         | JUST_CHILLING_10003           | Y | 369.24997 |
| 10007 | JKVETINA | R |                | &emsp; &emsp; &emsp; `RUN_JOB_SOMETHING`  | YOUR_CODE                     | Y | 369.24997 |

<br />
