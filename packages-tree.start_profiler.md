# `tree.start_profiler`

Repository spec: [`tree.start_profiler`](../blob/master/packages/tree.spec.sql#start_profiler),
body: [`tree.start_profiler`](../blob/master/packages/tree.sql#start_profiler)

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->

```sql
PROCEDURE start_profiler (
    rec                 logs%ROWTYPE
);
```
<!-- END -->

<!-- desc_body($this, 1) -->
<details><summary>Show code (38 lines)</summary><p>

```sql
PROCEDURE start_profiler (
    rec                 logs%ROWTYPE
) AS
    out_log_id          logs.log_id%TYPE;
BEGIN
    -- avoid infinite loop
    IF (rec.flag = tree.flag_profiler OR rows_profiler.COUNT = 0 OR curr_profiler_id IS NOT NULL) THEN
        DBMS_OUTPUT.PUT_LINE('  > EXIT_PROFILER');
        RETURN;
    END IF;
    --
    $IF $$PROFILER_INSTALLED $THEN
        FOR i IN 1 .. rows_profiler.COUNT LOOP
            IF (rec.page_id             = rows_profiler(i).page_id         OR rows_profiler(i).page_id      IS NULL)
                AND (rec.user_id        LIKE rows_profiler(i).user_id      OR rows_profiler(i).user_id      IS NULL)
                AND (rec.module_name    LIKE rows_profiler(i).module_name  OR rows_profiler(i).module_name  IS NULL)
                AND (rec.flag           = rows_profiler(i).flag            OR rows_profiler(i).flag         IS NULL)
            THEN
                DBMS_PROFILER.START_PROFILER(rec.log_id, run_number => curr_profiler_id);
                $IF $$OUTPUT_ENABLED $THEN
                    DBMS_OUTPUT.PUT_LINE('  > START_PROFILER ' || curr_profiler_id);
                $END
                --
                out_log_id := tree.log__ (                  -- be aware that this may cause infinite loop
                    in_action_name  => 'START_PROFILER',    -- used in logs_profiler view
                    in_flag         => tree.flag_profiler,
                    in_arguments    => curr_profiler_id,
                    in_parent_id    => rec.log_id
                );
                --
                curr_profiler_id    := rec.log_id;          -- store current and parent log_id so we can stop profiler later
                parent_profiler_id  := rec.log_parent;
                --
                EXIT;  -- one profiler is enough
            END IF;
        END LOOP;
    $END
END;
```
</p></details>
<!-- END -->
<br />



#### Signature (2) <!-- desc_spec($this, 2) -->

```sql
PROCEDURE start_profiler (
    in_log_id           logs.log_id%TYPE
);
```
<!-- END -->

<!-- desc_body($this, 2) -->
<details><summary>Show code (24 lines)</summary><p>

```sql
PROCEDURE start_profiler (
    in_log_id           logs.log_id%TYPE
) AS
    out_log_id          logs.log_id%TYPE;
BEGIN
    $IF $$PROFILER_INSTALLED $THEN
        DBMS_PROFILER.START_PROFILER(in_log_id, run_number => curr_profiler_id);
        $IF $$OUTPUT_ENABLED $THEN
            DBMS_OUTPUT.PUT_LINE('  > START_PROFILER ' || curr_profiler_id);
        $END
        --
        out_log_id := tree.log__ (                  -- be aware that this may cause infinite loop
            in_action_name  => 'START_PROFILER',    -- used in logs_profiler view
            in_flag         => tree.flag_profiler,
            in_arguments    => curr_profiler_id,
            in_parent_id    => in_log_id
        );
        --
        curr_profiler_id    := out_log_parent;      -- store current and parent log_id so we can stop profiler later
        parent_profiler_id  := in_log_id;
    $ELSE
        NULL;
    $END
END;
```
</p></details>
<!-- END -->
<br />

