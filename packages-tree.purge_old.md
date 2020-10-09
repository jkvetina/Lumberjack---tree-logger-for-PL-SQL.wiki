# `tree.purge_old`

Repository spec: [`tree.purge_old`](../blob/master/packages/tree.spec.sql#purge_old),
body: [`tree.purge_old`](../blob/master/packages/tree.sql#purge_old)

Used to purge old records from `logs` table. Called by [`purge_old_logs`](../wiki/jobs-purge_old_logs) job.

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE purge_old (
    in_age          PLS_INTEGER := NULL
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (70 lines)</summary><p>

```sql
PROCEDURE purge_old (
    in_age          PLS_INTEGER         := NULL
) AS
    partition_date  VARCHAR2(10);   -- YYYY-MM-DD
    count_before    PLS_INTEGER;
    count_after     PLS_INTEGER;
BEGIN
    tree.log_module(in_age);

    -- purge all
    IF in_age < 0 THEN
        EXECUTE IMMEDIATE 'ALTER TABLE logs_lobs DISABLE CONSTRAINT fk_logs_lobs_logs';
        EXECUTE IMMEDIATE 'TRUNCATE TABLE sessions';
        EXECUTE IMMEDIATE 'TRUNCATE TABLE logs_lobs';
        EXECUTE IMMEDIATE 'TRUNCATE TABLE ' || tree.table_name || ' CASCADE';
        EXECUTE IMMEDIATE 'ALTER TABLE logs_lobs ENABLE CONSTRAINT fk_logs_lobs_logs';
    END IF;

    -- delete old LOBs
    DELETE FROM logs_lobs l
    WHERE l.log_id IN (
        SELECT l.log_id
        FROM logs e
        JOIN logs_lobs l
            ON l.log_parent = e.log_id
        WHERE e.created_at < TRUNC(SYSDATE) - COALESCE(in_age, tree.table_rows_max_age)
    );
    --
    DELETE FROM logs e
    WHERE e.created_at < TRUNC(SYSDATE) - COALESCE(in_age, tree.table_rows_max_age);

    -- purge whole partitions
    FOR c IN (
        SELECT table_name, partition_name, high_value, partition_position
        FROM user_tab_partitions p
        WHERE p.table_name = tree.table_name
            AND p.partition_position > 1
            AND p.partition_position < (
                SELECT MAX(partition_position) - COALESCE(in_age, tree.table_rows_max_age)
                FROM user_tab_partitions
                WHERE table_name = tree.table_name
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
        IF in_age >= 0 THEN
            tree.log_result(c.partition_name, partition_date, count_before - count_after);
        END IF;
    END LOOP;

    -- delete profiler data
    DELETE FROM plsql_profiler_data;
    DELETE FROM plsql_profiler_units;
    DELETE FROM plsql_profiler_runs;

    -- delete code coverage data
    DELETE FROM dbmspcc_blocks;
    DELETE FROM dbmspcc_units;
    DELETE FROM dbmspcc_runs;
END;
```
</p></details>
<!-- END -->
<br />

