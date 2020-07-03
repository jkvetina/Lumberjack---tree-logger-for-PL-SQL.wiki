# `bug.get_call_stack`

Repository spec: [`bug.get_call_stack`](../blob/master/packages/bug.spec.sql#get_call_stack),
body: [`bug.get_call_stack`](../blob/master/packages/bug.sql#get_call_stack)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_call_stack
RETURN debug_log.message%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (24 lines)</summary><p>

```sql
FUNCTION get_call_stack
RETURN debug_log.message%TYPE
AS
    out_stack       VARCHAR2(32767);
    out_module      debug_log.module_name%TYPE;
BEGIN
    -- better version of DBMS_UTILITY.FORMAT_CALL_STACK
    FOR i IN REVERSE 2 .. UTL_CALL_STACK.DYNAMIC_DEPTH LOOP  -- 2 = ignore this function
        out_module := UTL_CALL_STACK.CONCATENATE_SUBPROGRAM(UTL_CALL_STACK.SUBPROGRAM(i));
        CONTINUE WHEN
            out_module LIKE $$PLSQL_UNIT || '.LOG__'    -- skip target function
            OR UTL_CALL_STACK.UNIT_LINE(i) IS NULL;     -- skip DML queries
        --
        out_stack := out_stack || --(UTL_CALL_STACK.DYNAMIC_DEPTH - i + 1) || ') ' ||
            out_module || ' [' || UTL_CALL_STACK.UNIT_LINE(i) || ']' || CHR(10);
    END LOOP;

    -- cleanup useless info
    out_stack := REGEXP_REPLACE(out_stack, '\s+DBMS_SQL.EXECUTE [[]\d+[]]\s+> BLOCK [[]\d+[]]', '');
    out_stack := REGEXP_REPLACE(out_stack, '\s+DBMS_SYS_SQL.EXECUTE(.*)', '');
    out_stack := REGEXP_REPLACE(out_stack, '\s+UT(\.|_[A-Z0-9_]*\.)[A-Z0-9_]+ [[]\d+[]]', '');   -- ut/plsql
    --
    RETURN SUBSTR(out_stack, 1, bug.length_message);
END;
```
</p></details>
<!-- END -->
<br />

