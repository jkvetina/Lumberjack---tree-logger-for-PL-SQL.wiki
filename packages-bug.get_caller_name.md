# `bug.get_caller_name`

Repository spec: [`bug.get_caller_name`](../blob/master/packages/bug.spec.sql#get_caller_name),
body: [`bug.get_caller_name`](../blob/master/packages/bug.sql#get_caller_name)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_caller_name (
    in_offset           debug_log.module_depth%TYPE     := 0,
    in_skip_this        BOOLEAN                         := TRUE,
    in_attach_line      BOOLEAN                         := FALSE
)
RETURN debug_log.module_name%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (29 lines)</summary><p>

```sql
FUNCTION get_caller_name (
    in_offset           debug_log.module_depth%TYPE     := 0,
    in_skip_this        BOOLEAN                         := TRUE,
    in_attach_line      BOOLEAN                         := FALSE
)
RETURN debug_log.module_name%TYPE
AS
    module_name         debug_log.module_name%TYPE;
    offset              debug_log.module_depth%TYPE     := NVL(in_offset, 0);
BEGIN
    -- find first caller before this package
    FOR i IN 2 .. UTL_CALL_STACK.DYNAMIC_DEPTH LOOP
        module_name := UTL_CALL_STACK.CONCATENATE_SUBPROGRAM(UTL_CALL_STACK.SUBPROGRAM(i));
        --
        IF in_skip_this AND module_name LIKE $$PLSQL_UNIT || '.%' THEN
            CONTINUE;
        END IF;
        --
        IF offset > 0 THEN
            offset := offset - 1;
            CONTINUE;
        END IF;
        --
        RETURN module_name ||
            CASE WHEN in_attach_line THEN bug.splitter || UTL_CALL_STACK.UNIT_LINE(i) END;
    END LOOP;
    --
    RETURN NULL;
END;
```
</p></details>
<!-- END -->
<br />

