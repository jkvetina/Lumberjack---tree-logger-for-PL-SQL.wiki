# `bug.log_scheduler`

Repository spec: [`bug.log_scheduler`](../blob/master/packages/bug.spec.sql#log_scheduler),
body: [`bug.log_scheduler`](../blob/master/packages/bug.sql#log_scheduler)

This function/procedure is designed as a replacement of `bug.log_module` call at the start of the job/scheduler.
It uses `bug.flag_scheduler` flag and loads contexts and user_id from specified `log_id` record so `DBMS_SCHEDULER`
can continue within same boundaries as caller and tree is not broken.

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
FUNCTION log_scheduler (
    in_log_id           logs.log_id%TYPE
)
RETURN logs.log_id%TYPE;
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (12 lines)</summary><p>

```sql
FUNCTION log_scheduler (
    in_log_id           logs.log_id%TYPE
)
RETURN logs.log_id%TYPE AS
BEGIN
    RETURN bug.log__ (
        in_action_name  => 'LOG_SCHEDULER',
        in_flag         => bug.flag_scheduler,
        in_arguments    => in_log_id,
        in_parent_id    => in_log_id
    );
END;
```
</p></details>
<!-- END -->
<br />



#### Signature (2) <!-- desc_spec($this, 2) -->

```sql
PROCEDURE log_scheduler (
    in_log_id           logs.log_id%TYPE
);
```
<!-- END -->

<!-- desc_body($this, 2) -->
<details><summary>Show code (12 lines)</summary><p>

```sql
PROCEDURE log_scheduler (
    in_log_id           logs.log_id%TYPE
) AS
    out_log_id          logs.log_id%TYPE;
BEGIN
    out_log_id := bug.log__ (
        in_action_name  => 'LOG_SCHEDULER',
        in_flag         => bug.flag_scheduler,
        in_arguments    => in_log_id,
        in_parent_id    => in_log_id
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
    in_log_id       logs.log_id%TYPE
) AS
BEGIN
    bug.log_scheduler(in_log_id);       -- in jobs use log_scheduler instead of log_module

    -- your code
    DBMS_SESSION.SLEEP(10);
    --
    bug.log_result('DONE');             -- optional
    bug.update_timer();                 -- optional
EXCEPTION
WHEN OTHERS THEN
    bug.raise_error();
END;
```


#### 2) create job and pass user_id and contexts

```sql
DECLARE
    log_id      logs.log_id%TYPE;
    job_name    logs.action_name%TYPE   := 'JOB_NAME';
BEGIN
    -- create log record, return assigned id and pass this to job to use it as parent
    log_id      := bug.log_module('DEMO', job_name);
    job_name    := job_name || '_' || log_id;

    -- set contexts passed to job anonymously
    ctx.set_user_id('JKVETINA', '');    -- cleanup users contexts
    ctx.set_context('NAME', 'VALUE');   -- set what you need in job
    ctx.save_contexts(log_id);          -- store contexts and user_id for job

    -- you may need to commit before starting job
    COMMIT;

    -- create and run job
    DBMS_SCHEDULER.CREATE_JOB (
        job_name,
        job_type            => 'STORED_PROCEDURE',
        job_action          => 'RUN_JOB_SOMETHING',
        number_of_arguments => 1,
        start_date          => SYSDATE,
        enabled             => FALSE,
        auto_drop           => TRUE
    );
    --
    DBMS_SCHEDULER.SET_JOB_ARGUMENT_VALUE(job_name, argument_position => 1, argument_value => log_id);
    --
    DBMS_SCHEDULER.ENABLE(job_name);
    COMMIT;
    --
    bug.update_timer();                         -- optional
    bug.set_tree_id(bug.get_root_id(log_id));   -- optional to prepare logs_tree view
END;
/
```


#### 3) check log table

```sql
SELECT t.log_id, t.flag, t.module_name, t.line, t.arguments, t.contexts, t.session_db
FROM logs_tree t;
```

| LOG_ID | FLAG | MODULE_NAME | LINE | ARGUMENTS | CONTEXTS | SESSION_DB |
| -----: | :--: | :---------- | ---: | :-------- | :------- | ---------: |
| 719 | `M` | `__anonymous_block`               | 6   | DEMO&vert;JOB_NAME             | NAME=VALUE | 374.28818 |
| 720 | `X` | &emsp; `CTX.INIT`                 | 12  | JKVETINA                       | NAME=VALUE | 374.28818 |
| 721 | `X` | &emsp; &emsp; `CTX.SET_USER_ID`   | 63  | JKVETINA                       |            | 374.28818 |
| 722 | `X` | &emsp; `CTX.SAVE_CONTEXTS`        | 304 | JKVETINA&vert;0&vert;374.28818 | NAME=VALUE | 374.28818 |
| 723 | `S` | &emsp; `RUN_JOB_SOMETHING`        | 5   | LOG_SCHEDULER&vert;719         | NAME=VALUE | 266.39899 |
| 724 | `R` | &emsp; &emsp; `RUN_JOB_SOMETHING` | 11  | DONE                           | NAME=VALUE | 266.39899 |

<br />
