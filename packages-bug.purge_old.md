# `bug.purge_old`

Repository spec: [`bug.purge_old`](../blob/master/packages/bug.spec.sql#purge_old),
body: [`bug.purge_old`](../blob/master/packages/bug.sql#purge_old)

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE purge_old;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (63 lines)</summary><p>

```sql
PROCEDURE purge_old AS
    partition_date  VARCHAR2(10);   -- YYYY-MM-DD
    count_before    PLS_INTEGER;
    count_after     PLS_INTEGER;
BEGIN
    bug.log_module();

    -- delete old LOBs
    DELETE FROM debug_log_lobs l
    WHERE l.log_id IN (
        SELECT l.log_id
        FROM debug_log e
        JOIN debug_log_lobs l
            ON l.parent_log = e.log_id
        WHERE e.created_at < TRUNC(SYSDATE) - bug.table_rows_max_age
    );

    -- purge whole partitions
    FOR c IN (
        SELECT table_name, partition_name, high_value, partition_position
        FROM user_tab_partitions p
        WHERE p.table_name = bug.table_name
            AND p.partition_position > 1
            AND p.partition_position < (
                SELECT MAX(partition_position) - bug.table_rows_max_age
                FROM user_tab_partitions
                WHERE table_name = bug.table_name
            )
    ) LOOP
        partition_date := SUBSTR(REPLACE(SUBSTR(c.high_value, 1, 100), 'TIMESTAMP'' '), 1, 10);
        --
        EXECUTE IMMEDIATE
            'SELECT COUNT(*) FROM ' || c.table_name INTO count_before;
        --
        EXECUTE IMMEDIATE
            'ALTER TABLE ' || c.table_name ||
            ' DROP PARTITION ' || c.partition_name ||
            ' UPDATE GLOBAL INDEXES';
        --
        EXECUTE IMMEDIATE
            'SELECT COUNT(*) FROM ' || c.table_name INTO count_after;
        --
        bug.log_result(c.partition_name, partition_date, count_before, count_after);
    END LOOP;
END;

BEGIN

-- prepare collections when session starts
-- load whitelist/blacklist data from logs_tracing table
SELECT t.*
BULK COLLECT INTO rows_whitelist
FROM debug_log_tracking t
WHERE t.track   = 'Y'
    AND ROWNUM  <= rows_limit;
--
SELECT t.*
BULK COLLECT INTO rows_blacklist
FROM debug_log_tracking t
WHERE t.track   = 'N'
    AND ROWNUM  <= rows_limit;

END;
```
</p></details>
<!-- END -->
<br />

