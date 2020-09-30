# `tree.attach_clob`

Repository spec: [`tree.attach_clob`](../blob/master/packages/tree.spec.sql#attach_clob),
body: [`tree.attach_clob`](../blob/master/packages/tree.sql#attach_clob)

If you want to investigate large objects you want be able to do that with 4000 chars limit on `logs.message` nor `logs.arguments`.
For this purposes you can call `tree.attach_clob` with `CLOB` or `XMLTYPE` payload and optional name and it will be attached to your recent `logs.log_id`.

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->
<!-- END -->

<!-- desc_body($this, 1) -->
</p></details>
<!-- END -->
<br />



#### Signature (2) <!-- desc_spec($this, 2) -->
<!-- END -->

<!-- desc_body($this, 2) -->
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

    -- attaching file to recent log (in this case log_module call)
    tree.attach_clob (
        in_payload  => XMLTYPE('<root></root>'),    -- your XML
        in_name     => 'FILE_NAME'                  -- optional name
    );
END;
```

<br />
