# `tree.log_apex_items`

Repository spec: [`tree.log_apex_items`](../blob/master/packages/tree.spec.sql#log_apex_items),
body: [`tree.log_apex_items`](../blob/master/packages/tree.sql#log_apex_items)

Store APEX items for selected or current page in `logs.message` with `tree.flag_info` flag.

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE log_apex_items (
    in_page_id          logs.page_id%TYPE       := NULL,
    in_filter           logs.arguments%TYPE     := '%'
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (31 lines)</summary><p>

```sql
PROCEDURE log_apex_items (
    in_page_id          logs.page_id%TYPE       := NULL,
    in_filter           logs.arguments%TYPE     := '%'
) AS
    out_log_id          logs.log_id%TYPE;
    payload             VARCHAR2(32767);
BEGIN
    $IF $$APEX_INSTALLED $THEN
        FOR c IN (
            SELECT
                i.item_name                                 AS name,
                APEX_UTIL.GET_SESSION_STATE(i.item_name)    AS value
            FROM apex_application_page_items i
            WHERE i.application_id  = sess.get_app_id()
                AND i.page_id       = COALESCE(in_page_id, sess.get_page_id())
                AND i.item_name     LIKE in_filter
            ORDER BY i.item_name
        ) LOOP
            payload := payload || c.name || tree.splitter_values || c.value || tree.splitter_rows;
        END LOOP;
        --
        out_log_id := tree.log__ (
            in_action_name  => 'LOG_APEX_ITEMS',
            in_flag         => tree.flag_info,
            in_arguments    => tree.get_arguments(in_page_id, in_filter),
            in_message      => payload
        );
    $ELSE
        NULL;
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
    tree.log_module();

    -- your code
    NULL;

    -- store values in log
    tree.log_apex_items (
        in_page_id  => NULL,    -- current page
        in_filter   => '%'
    );
END;
```

<br />
