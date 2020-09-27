# `tree.log_scheduler`

Repository spec: [`tree.log_scheduler`](../blob/master/packages/tree.spec.sql#log_scheduler),
body: [`tree.log_scheduler`](../blob/master/packages/tree.sql#log_scheduler)

This function/procedure is designed as a replacement of `tree.log_module` call at the start of the job/scheduler.
It uses `tree.flag_scheduler` flag and loads contexts and user_id from specified `log_id` record so `DBMS_SCHEDULER`
can continue within same boundaries as caller and tree is not broken.

To create one time job you can use [`tree.start_scheduler`](./packages-tree.start_scheduler).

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
    RETURN tree.log__ (
        in_action_name  => 'LOG_SCHEDULER',
        in_flag         => tree.flag_scheduler,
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
    out_log_id := tree.log__ (
        in_action_name  => 'LOG_SCHEDULER',
        in_flag         => tree.flag_scheduler,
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
    tree.log_scheduler(in_log_id);       -- in jobs use log_scheduler instead of log_module

    -- your code
    DBMS_SESSION.SLEEP(10);
    --
    tree.log_result('DONE');             -- optional
    tree.update_timer();                 -- optional
EXCEPTION
WHEN OTHERS THEN
    tree.raise_error();
END;
```


#### 2) create job and pass user_id and contexts

```sql
DECLARE
    log_id      logs.log_id%TYPE;
    job_name    logs.action_name%TYPE   := 'JOB_NAME';
BEGIN
    -- create log record, return assigned id and pass this to job to use it as parent
    log_id      := tree.log_module('DEMO', job_name);
    job_name    := job_name || '_' || log_id;

    -- set contexts passed to job anonymously
    sess.set_user_id('JKVETINA', '');    -- cleanup users contexts
    sess.set_context('NAME', 'VALUE');   -- set what you need in job
    sess.save_contexts(log_id);          -- store contexts and user_id for job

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
    tree.update_timer();                         -- optional
    tree.set_tree_id(tree.get_root_id(log_id));   -- optional to prepare logs_tree view
END;
/
```


#### 3) check log table

```sql
SELECT
    t.log_id, t.user_id, t.flag,
    t.action_name, t.module_name, t.line, t.arguments,
    t.timer, s.contexts, s.session_db, t.session_id
FROM logs_tree t
LEFT JOIN sessions s
    ON s.session_id = t.session_id;
```

| LOG_ID | USER_ID | FLAG | MODULE_NAME | LINE | CONTEXTS | SESSION_DB |
| :----- | :------ | :--- | :---------- | ---: | :------- | ---------: |
| 200 | JKVETINA | `M` | `__anonymous_block`                    |   6 | NAME=VALUE | 380.65013 |
| 201 | -        | `X` | &emsp; `SESS.SET_USER_ID`               |  58 |            | 380.65013 |
| 202 | JKVETINA | `I` | &emsp; &emsp; `SESS.SET_USER_ID`        | 100 |            | 380.65013 |
| 203 | JKVETINA | `X` | &emsp; `SESS.SAVE_CONTEXTS`             | 418 | NAME=VALUE | 380.65013 |
| 204 | JKVETINA | `S` | &emsp; `RUN_JOB_SOMETHING`             |   5 | NAME=VALUE | 256.31134 |
| 205 | -        | `X` | &emsp; &emsp; `SESS.SET_USER_ID`        |   0 |            | 256.31134 |
| 206 | JKVETINA | `I` | &emsp; &emsp; &emsp; `SESS.SET_USER_ID` |   0 |            | 256.31134 |
| 207 | JKVETINA | `R` | &emsp; &emsp; `RUN_JOB_SOMETHING`      |  10 | NAME=VALUE | 256.31134 |

<br />



### Alternative with `tree.start_scheduler`

```sql
DECLARE
    log_id      logs.log_id%TYPE;
    job_name    logs.action_name%TYPE   := 'JOB_NAME';
BEGIN
    -- create log record, return assigned id and pass this to job to use it as parent
    log_id      := tree.log_module('DEMO', job_name);
    job_name    := job_name || '_' || log_id;

    -- set contexts passed to job anonymously
    sess.set_user_id('JKVETINA', '');        -- cleanup users contexts
    sess.set_context('NAME', 'VALUE');       -- set what you need in job

    -- you may need to commit before starting job
    COMMIT;

    -- create and run job
    tree.start_scheduler (
        in_job_name     => job_name,
        in_statement    => 'DBMS_SESSION.SLEEP(10); tree.log_result(''DONE'');',
        in_comments     => NULL,
        in_priority     => NULL
    );
    --
    tree.update_timer(log_id);                   -- optional
    tree.set_tree_id(tree.get_root_id(log_id));   -- optional to prepare logs_tree view
END;
/
```
