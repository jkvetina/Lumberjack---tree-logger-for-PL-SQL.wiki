# `bug.get_error_stack`

Repository spec: [`bug.get_error_stack`](../blob/master/packages/bug.spec.sql#get_error_stack),
body: [`bug.get_error_stack`](../blob/master/packages/bug.sql#get_error_stack)

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION get_error_stack
RETURN debug_log.message%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (23 lines)</summary><p>

```sql
FUNCTION get_error_stack
RETURN debug_log.message%TYPE
AS
    out_stack VARCHAR2(32767);
BEGIN
    -- switch NLS to get error message in english
    DBMS_SESSION.SET_NLS('NLS_LANGUAGE', '''ENGLISH''');

    -- better version of DBMS_UTILITY.FORMAT_ERROR_STACK, FORMAT_ERROR_BACKTRACE
    FOR i IN REVERSE 1 .. UTL_CALL_STACK.ERROR_DEPTH LOOP
        BEGIN
            out_stack := out_stack ||
                UTL_CALL_STACK.BACKTRACE_UNIT(i) || ' [' || UTL_CALL_STACK.BACKTRACE_LINE(i) || '] ' ||
                'ORA-' || LPAD(UTL_CALL_STACK.ERROR_NUMBER(i), 5, '0') || ' ' ||
                UTL_CALL_STACK.ERROR_MSG(i) || CHR(10);
        EXCEPTION
        WHEN BAD_DEPTH THEN
            NULL;
        END;
    END LOOP;
    --
    RETURN SUBSTR(out_stack, 1, bug.length_message);
END;
```
</p></details>
<!-- END -->
<br />

