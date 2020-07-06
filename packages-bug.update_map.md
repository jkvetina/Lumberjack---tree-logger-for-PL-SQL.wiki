# `bug.update_map`

Repository spec: [`bug.update_map`](../blob/master/packages/bug.spec.sql#update_map),
body: [`bug.update_map`](../blob/master/packages/bug.sql#update_map)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE update_map (
    in_map_index    debug_log.module_name%TYPE,
    in_log_id       debug_log.log_id%TYPE
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (11 lines)</summary><p>

```sql
PROCEDURE update_map (
    in_map_index    debug_log.module_name%TYPE,
    in_log_id       debug_log.log_id%TYPE
) AS
BEGIN
    IF bug.output_enabled THEN
        DBMS_OUTPUT.PUT_LINE('  UPDATE_MAP: ' || in_map_index || ' = ' || in_log_id);
    END IF;
    --
    map_modules(in_map_index) := in_log_id;
END;
```
</p></details>
<!-- END -->
<br />

