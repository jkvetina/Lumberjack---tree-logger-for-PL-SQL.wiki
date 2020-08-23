# `bug.log_cgi`

Repository spec: [`bug.log_cgi`](../blob/master/packages/bug.spec.sql#log_cgi),
body: [`bug.log_cgi`](../blob/master/packages/bug.sql#log_cgi)

Store requested CGI values (when called from browser) in `debug_log.message` with `bug.flag_info` flag.

<br />



#### Signature <!-- SIGNATURE -->

```sql
FUNCTION log_cgi (
    in_filter           debug_log.arguments%TYPE    := '%'
)
RETURN debug_log.log_id%TYPE;
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (41 lines)</summary><p>

```sql
FUNCTION log_cgi (
    in_filter           debug_log.arguments%TYPE    := '%'
)
RETURN debug_log.log_id%TYPE AS
    payload             VARCHAR2(32767);
BEGIN
    FOR c IN (
        WITH t AS (
            SELECT
                'QUERY_STRING,AUTHORIZATION,DAD_NAME,DOC_ACCESS_PATH,DOCUMENT_TABLE,' ||
                'HTTP_ACCEPT,HTTP_ACCEPT_ENCODING,HTTP_ACCEPT_CHARSET,HTTP_ACCEPT_LANGUAGE,' ||
                'HTTP_COOKIE,HTTP_HOST,HTTP_PRAGMA,HTTP_REFERER,HTTP_USER_AGENT,' ||
                'PATH_ALIAS,PATH_INFO,REMOTE_ADDR,REMOTE_HOST,REMOTE_USER,' ||
                'REQUEST_CHARSET,REQUEST_IANA_CHARSET,REQUEST_METHOD,REQUEST_PROTOCOL,' ||
                'SCRIPT_NAME,SCRIPT_PREFIX,SERVER_NAME,SERVER_PORT,SERVER_PROTOCOL' AS attributes
            FROM DUAL
        )
        SELECT c.name
        FROM (
            SELECT REGEXP_SUBSTR(t.attributes, '[^,]+', 1, LEVEL) AS name
            FROM t
            CONNECT BY LEVEL <= REGEXP_COUNT(t.attributes, ',')
        ) c
        WHERE c.name LIKE in_filter
        ORDER BY c.name
    ) LOOP
        BEGIN
            payload := payload || c.name || bug.splitter_values || OWA_UTIL.GET_CGI_ENV(c.name) || bug.splitter_rows;
        EXCEPTION
        WHEN VALUE_ERROR THEN
            NULL;
        END;
    END LOOP;
    --
    RETURN bug.log__ (
        in_action_name  => bug.empty_action,
        in_flag         => bug.flag_info,
        in_arguments    => bug.get_arguments('LOG_CGI', in_filter),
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
    bug.log_cgi (
        in_filter => '%'
    );
END;
```

<br />
