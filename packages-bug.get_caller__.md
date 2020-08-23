# `bug.get_caller__`

Repository spec: [`bug.get_caller__`](../blob/master/packages/bug.spec.sql#get_caller__),
body: [`bug.get_caller__`](../blob/master/packages/bug.sql#get_caller__)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE get_caller__ (
    out_module_name     OUT debug_log.module_name%TYPE,
    out_module_line     OUT debug_log.module_line%TYPE,
    out_module_depth    OUT debug_log.module_depth%TYPE,
    out_parent_id       OUT debug_log.log_parent%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (68 lines)</summary><p>

```sql
PROCEDURE get_caller__ (
    out_module_name     OUT debug_log.module_name%TYPE,
    out_module_line     OUT debug_log.module_line%TYPE,
    out_module_depth    OUT debug_log.module_depth%TYPE,
    out_parent_id       OUT debug_log.log_parent%TYPE
) AS
    curr_module             debug_log.module_name%TYPE;
    curr_index              debug_log.module_name%TYPE;
    parent_index            debug_log.module_name%TYPE;
BEGIN
    -- better version of DBMS_UTILITY.FORMAT_CALL_STACK
    FOR i IN REVERSE 2 .. UTL_CALL_STACK.DYNAMIC_DEPTH LOOP  -- 2 = ignore this function
        curr_module := UTL_CALL_STACK.CONCATENATE_SUBPROGRAM(UTL_CALL_STACK.SUBPROGRAM(i));
        CONTINUE WHEN
            curr_module LIKE $$PLSQL_UNIT || '.LOG__'    -- skip target function
            OR UTL_CALL_STACK.UNIT_LINE(i) IS NULL;     -- skip DML queries
        --
        IF bug.output_enabled THEN
            DBMS_OUTPUT.PUT_LINE('  CALLSTACK: ' ||
                (UTL_CALL_STACK.DYNAMIC_DEPTH - i + 1) || '|' ||
                UTL_CALL_STACK.CONCATENATE_SUBPROGRAM(UTL_CALL_STACK.SUBPROGRAM(i))
            );
        END IF;

        -- first call to this package stops the search
        IF curr_module LIKE $$PLSQL_UNIT || '.%' THEN
            -- set current module
            out_module_name     := UTL_CALL_STACK.CONCATENATE_SUBPROGRAM(UTL_CALL_STACK.SUBPROGRAM(i + 1));
            out_module_line     := UTL_CALL_STACK.UNIT_LINE(i + 1);
            out_module_depth    := UTL_CALL_STACK.DYNAMIC_DEPTH - i;
            curr_index          := out_module_depth || '|' || out_module_name;
            parent_index        := curr_index;
            --
            IF bug.output_enabled THEN
                DBMS_OUTPUT.PUT_LINE('  CURRENT = ' || curr_index);
            END IF;

            -- create child
            IF curr_module IN (fn_log_module, fn_log_action) THEN
                bug.update_map (
                    in_map_index    => curr_index,
                    in_log_id       => recent_log_id
                );

                -- recover parent index
                BEGIN
                    parent_index := (UTL_CALL_STACK.DYNAMIC_DEPTH - i - 1) || '|' || UTL_CALL_STACK.CONCATENATE_SUBPROGRAM(UTL_CALL_STACK.SUBPROGRAM(i + 2));
                    IF bug.output_enabled THEN
                        DBMS_OUTPUT.PUT_LINE('  PARENT  = ' || parent_index);
                    END IF;
                EXCEPTION
                WHEN BAD_DEPTH THEN
                    NULL;
                END;
            END IF;

            -- recover parent_id
            IF map_modules.EXISTS(parent_index) THEN
                out_parent_id := NULLIF(map_modules(parent_index), recent_log_id);
                IF bug.output_enabled THEN
                    DBMS_OUTPUT.PUT_LINE('  PARENT  = ' || out_parent_id);
                END IF;
            END IF;
            --
            EXIT;  -- break
        END IF;
    END LOOP;
END;
```
</p></details>
<!-- END -->
<br />
