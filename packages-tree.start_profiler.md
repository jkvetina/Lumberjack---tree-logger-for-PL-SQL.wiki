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
<details><summary>Show code (33 lines)</summary><p>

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
        IF tree.is_listed (
            in_list => rows_profiler,
            in_row  => rec
        ) THEN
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
        END IF;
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
        curr_profiler_id    := out_log_id;          -- store current and parent log_id so we can stop profiler later
        parent_profiler_id  := in_log_id;
    $ELSE
        NULL;
    $END
END;
```
</p></details>
<!-- END -->
<br />

