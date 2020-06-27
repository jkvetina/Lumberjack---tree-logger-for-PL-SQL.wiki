# `bug.attach_clob`

Repository spec: [`bug.attach_clob`](../blob/master/packages/bug.spec.sql#attach_clob),
body: [`bug.attach_clob`](../blob/master/packages/bug.sql#attach_clob)

If you want to investigate large objects you want be able to do that with 4000 chars limit on `debug_log.message` nor `debug_log.arguments`.
For this purposes you can call `bug.attach_clob` with `CLOB` or `XMLTYPE` payload and optional name and it will be attached to your recent `debug_log.log_id`.

<br />



#### Signature <!-- SIGNATURE -->
<!-- END -->

<details><summary>Show code</summary><p><!-- SOURCE_CODE -->
<!-- END -->
</p></details>
<br />



#### Signature for overloaded variant with `XMLTYPE` <!-- SIGNATURE 2 -->
<!-- END -->

<details><summary>Show code</summary><p><!-- SOURCE_CODE 2 -->
<!-- END -->
</p></details>
<br />



#### Minimal example

```sql
PROCEDURE your_procedure AS
BEGIN
    bug.log_module();

    -- your code
    NULL;

    -- attaching file to recent log (in this case log_module call)
    bug.attach_clob (
        in_payload  => XMLTYPE('<root></root>'),
        in_name     => 'FILE_NAME'  -- optional name
    );
END;
```

<br />
