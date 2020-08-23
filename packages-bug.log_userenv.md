# `bug.log_userenv`

Repository spec: [`bug.log_userenv`](../blob/master/packages/bug.spec.sql#log_userenv),
body: [`bug.log_userenv`](../blob/master/packages/bug.sql#log_userenv)

Store requested context values in `debug_log.message` with `bug.flag_info` flag.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION log_userenv (
    in_filter           debug_log.arguments%TYPE    := '%'
)
RETURN debug_log.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (45 lines)</summary><p>

```sql
FUNCTION log_userenv (
    in_filter           debug_log.arguments%TYPE    := '%'
)
RETURN debug_log.log_id%TYPE AS
    payload             VARCHAR2(32767);
BEGIN
    FOR c IN (
        WITH t AS (
            SELECT
                'CLIENT_IDENTIFIER,CLIENT_INFO,ACTION,MODULE,' ||
                'CURRENT_SCHEMA,CURRENT_USER,CURRENT_EDITION_ID,CURRENT_EDITION_NAME,' ||
                'OS_USER,POLICY_INVOKER,' ||
                'SESSION_USER,SESSIONID,SID,SESSION_EDITION_ID,SESSION_EDITION_NAME,' ||
                'AUTHENTICATED_IDENTITY,AUTHENTICATION_DATA,AUTHENTICATION_METHOD,IDENTIFICATION_TYPE,' ||
                'ENTERPRISE_IDENTITY,PROXY_ENTERPRISE_IDENTITY,PROXY_USER,' ||
                'GLOBAL_CONTEXT_MEMORY,GLOBAL_UID,' ||
                'AUDITED_CURSORID,ENTRYID,STATEMENTID,CURRENT_SQL,CURRENT_BIND,' ||
                'HOST,SERVER_HOST,SERVICE_NAME,IP_ADDRESS,' ||
                'DB_DOMAIN,DB_NAME,DB_UNIQUE_NAME,DBLINK_INFO,DATABASE_ROLE,ISDBA,' ||
                'INSTANCE,INSTANCE_NAME,NETWORK_PROTOCOL,' ||
                'LANG,LANGUAGE,NLS_TERRITORY,NLS_CURRENCY,NLS_SORT,NLS_DATE_FORMAT,NLS_DATE_LANGUAGE,NLS_CALENDAR,' ||
                'BG_JOB_ID,FG_JOB_ID' AS attributes
            FROM DUAL
        )
        SELECT c.name || bug.splitter_values || c.value AS key_value_pair
        FROM (
            SELECT
                REGEXP_SUBSTR(t.attributes, '[^,]+', 1, LEVEL)                            AS name,
                SYS_CONTEXT('USERENV', REGEXP_SUBSTR(t.attributes, '[^,]+', 1, LEVEL))    AS value
            FROM t
            CONNECT BY LEVEL <= REGEXP_COUNT(t.attributes, ',')
        ) c
        WHERE c.name LIKE in_filter
        ORDER BY c.name
    ) LOOP
        payload := payload || c.key_value_pair || bug.splitter_rows;
    END LOOP;
    --
    RETURN bug.log__ (
        in_action_name  => bug.empty_action,
        in_flag         => bug.flag_info,
        in_arguments    => bug.get_arguments('LOG_USERENV', in_filter),
        in_message      => payload
    );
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
    bug.log_userenv (
        in_filter => '%'
    );
END;
```

<br />
