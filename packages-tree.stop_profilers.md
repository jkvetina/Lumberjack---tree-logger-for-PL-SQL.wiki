# `tree.stop_profilers`

Repository spec: [`tree.stop_profilers`](../blob/master/packages/tree.spec.sql#stop_profilers),
body: [`tree.stop_profilers`](../blob/master/packages/tree.sql#stop_profilers)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE stop_profilers (
    in_log_id           logs.log_id%TYPE := NULL
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (21 lines)</summary><p>

```sql
PROCEDURE stop_profilers (
    in_log_id           logs.log_id%TYPE        := NULL
) AS
BEGIN
    $IF $$PROFILER_INSTALLED $THEN
        IF (in_log_id IN (curr_profiler_id, parent_profiler_id) OR in_log_id IS NULL) THEN
            $IF $$OUTPUT_ENABLED $THEN
                DBMS_OUTPUT.PUT_LINE('  > STOP_PROFILER');
            $END
            BEGIN
                DBMS_PROFILER.STOP_PROFILER;
            EXCEPTION
            WHEN OTHERS THEN
                NULL;
            END;
        END IF;
    $END
    --
    curr_profiler_id    := NULL;
    parent_profiler_id  := NULL;
END;
```
</p></details>
<!-- END -->
<br />

