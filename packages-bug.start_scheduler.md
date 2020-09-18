# `bug.start_scheduler`

Repository spec: [`bug.start_scheduler`](../blob/master/packages/bug.spec.sql#start_scheduler),
body: [`bug.start_scheduler`](../blob/master/packages/bug.sql#start_scheduler)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE start_scheduler (
    in_job_name     VARCHAR2,
    in_statement    VARCHAR2        := NULL,
    in_comments     VARCHAR2        := NULL,
    in_priority     PLS_INTEGER     := NULL
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (50 lines)</summary><p>

```sql
PROCEDURE start_scheduler (
    in_job_name     VARCHAR2,
    in_statement    VARCHAR2        := NULL,
    in_comments     VARCHAR2        := NULL,
    in_priority     PLS_INTEGER     := NULL
) AS
    PRAGMA AUTONOMOUS_TRANSACTION;
    --
    log_id          logs.log_id%TYPE;
BEGIN
    log_id := bug.log__ (
        in_action_name  => 'START_SCHEDULER',
        in_flag         => bug.flag_module,
        in_arguments    => bug.get_arguments(in_job_name, in_comments, in_priority),
        in_message      => in_statement,
        in_parent_id    => bug.recent_log_id
    );
    --
    ctx.update_session(log_id);                 -- store current contexts and user_id for job
    --
    DBMS_SCHEDULER.CREATE_JOB (
        in_job_name,
        job_type        => 'PLSQL_BLOCK',
        job_action      => 'BEGIN' || CHR(10) ||
                           '    bug.log_scheduler(' || log_id || ');' || CHR(10) ||
                           '    ' || in_statement || CHR(10) ||
                           '    bug.update_timer();' || CHR(10) ||
                           'EXCEPTION' || CHR(10) ||
                           'WHEN OTHERS THEN' || CHR(10) ||
                           '    bug.raise_error();' || CHR(10) ||
                           'END;',
        start_date      => SYSDATE,
        enabled         => FALSE,
        auto_drop       => TRUE,
        comments        => in_comments
    );
    --
    IF in_priority IS NOT NULL THEN
        DBMS_SCHEDULER.SET_ATTRIBUTE(in_job_name, 'JOB_PRIORITY', in_priority);
    END IF;
    --
    DBMS_SCHEDULER.ENABLE(in_job_name);
    COMMIT;
    --
    bug.update_timer(log_id);
EXCEPTION
WHEN OTHERS THEN
    ROLLBACK;
    RAISE_APPLICATION_ERROR(bug.app_exception_code, 'START_SCHEDULER_FAILED');
END;
```
</p></details>
<!-- END -->
<br />

