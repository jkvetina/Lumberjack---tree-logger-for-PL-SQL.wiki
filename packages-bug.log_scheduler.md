# `bug.log_scheduler`

Repository spec: [`bug.log_scheduler`](../blob/master/packages/bug.spec.sql#log_scheduler),
body: [`bug.log_scheduler`](../blob/master/packages/bug.sql#log_scheduler)

This function is designed to store log record with job/scheduler name, `bug.flag_scheduler` flag
and returning `log_id` passed to `DBMS_SCHEDULER` so all logs from it can be linked to this record.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION log_scheduler (
    in_scheduler_id     debug_log.log_id%TYPE
)
RETURN debug_log.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (12 lines)</summary><p>

```sql
FUNCTION log_scheduler (
    in_scheduler_id     debug_log.log_id%TYPE
)
RETURN debug_log.log_id%TYPE AS
BEGIN
    RETURN bug.log__ (
        in_action_name  => NULL,
        in_flag         => bug.flag_scheduler,
        in_arguments    => 'LOG_SCHEDULER|' || in_scheduler_id,
        in_parent_id    => in_scheduler_id
    );
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

#### 1) create job procedure

```sql
CREATE OR REPLACE PROCEDURE run_job_something (
    in_log_id       debug_log.log_id%TYPE
) AS
BEGIN
    bug.log_scheduler(in_log_id);       -- in jobs use log_scheduler instead of log_module

    -- your code
    NULL;
    --
    bug.log_result('JOB_FINISHED');     -- optional
    bug.update_timer();                 -- optional
EXCEPTION
WHEN OTHERS THEN
    bug.raise_error();
END;
```


#### 2) create and start job by user

```sql
DECLARE
    log_id      debug_log.log_id%TYPE;
    job_name    debug_log.action_name%TYPE  := 'JOB_NAME';
BEGIN
    -- create log record, return assigned id and pass this to job to use it as parent
    log_id := bug.log_module('DEMO', job_name);

    -- login user for anonymous blocks, otherwise user should be set by app
    ctx.init('JKVETINA');

    -- setup contexts which can be accessed by different session (job)
    ctx.set_context('NAME', 'VALUE');
    ctx.update_contexts();              -- to have current contexts available in job
    COMMIT;                             -- commit is needed before starting job

    -- create and run job
    DBMS_SCHEDULER.CREATE_JOB(job_name || '_' || log_id,
        job_type            => 'PLSQL_BLOCK',
        job_action          => 'BEGIN run_job_something(' || log_id || '); END;',
        start_date          => SYSDATE,
        enabled             => TRUE,
        auto_drop           => TRUE
    );
    --
    bug.update_timer();                         -- optional
    bug.set_tree_id(bug.get_root_id(log_id));   -- optional to prepare debug_log_tree view
    COMMIT;
END;
```


#### 3) check log table

```sql
SELECT t.log_id, t.flag, t.module_name, t.line, t.arguments, t.contexts, t.session_db, t.timer
FROM debug_log_tree t;
```

| LOG_ID | FLAG | MODULE_NAME | LINE | ARGUMENTS | CONTEXTS | SESSION_DB | TIMER |
| -----: | :--: | :---------- | ---: | :-------- | :------- | ---------: | :---- |
| 719 | `M` | `__anonymous_block`               | 6   | DEMO&vert;JOB_NAME             | NAME=VALUE | 374.28818 | 00:00:00,035714 |
| 720 | `X` | &emsp; `CTX.INIT`                 | 12  | JKVETINA                       | NAME=VALUE | 374.28818 |  |
| 721 | `X` | &emsp; &emsp; `CTX.SET_USER_ID`   | 63  | JKVETINA                       |            | 374.28818 |  |
| 722 | `X` | &emsp; `CTX.UPDATE_CONTEXTS`      | 304 | JKVETINA&vert;0&vert;374.28818 | NAME=VALUE | 374.28818 |  |
| 723 | `S` | &emsp; `RUN_JOB_SOMETHING`        | 5   | LOG_SCHEDULER&vert;719         | NAME=VALUE | 266.39899 | 00:00:00,002160 |
| 724 | `R` | &emsp; &emsp; `RUN_JOB_SOMETHING` | 11  | JOB_FINISHED                   | NAME=VALUE | 266.39899 |  |

<br />
