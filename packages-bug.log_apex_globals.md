# `bug.log_apex_globals`

Repository spec: [`bug.log_apex_globals`](../blob/master/packages/bug.spec.sql#log_apex_globals),
body: [`bug.log_apex_globals`](../blob/master/packages/bug.sql#log_apex_globals)

Store APEX global items for current application in `debug_log.message` with `bug.flag_info` flag.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION log_apex_globals (
    in_filter           debug_log.arguments%TYPE    := '%'
)
RETURN debug_log.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (29 lines)</summary><p>

```sql
FUNCTION log_apex_globals (
    in_filter           debug_log.arguments%TYPE    := '%'
)
RETURN debug_log.log_id%TYPE AS
    payload             VARCHAR2(32767);
BEGIN
    $IF $$APEX_INSTALLED $THEN
        FOR c IN (
            SELECT
                i.item_name                                 AS name,
                APEX_UTIL.GET_SESSION_STATE(i.item_name)    AS value
            FROM apex_application_items i
            WHERE i.application_id  = NV('APP_ID')
                AND i.item_name     LIKE in_filter
            ORDER BY i.item_name
        ) LOOP
            payload := payload || c.name || bug.splitter_values || c.value || bug.splitter_rows;
        END LOOP;
        --
        RETURN bug.log__ (
            in_action_name  => bug.empty_action,
            in_flag         => bug.flag_info,
            in_arguments    => bug.get_arguments('LOG_APEX_GLOBALS', in_filter),
            in_message      => payload
        );
    $ELSE
        RETURN NULL;
    $END    
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- your code
    NULL;

    -- store values in log
    bug.log_apex_globals (
        in_filter => '%'
    );
END;
```

<br />
