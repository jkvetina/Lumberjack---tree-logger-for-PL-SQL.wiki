# `bug.attach_blob`

Repository spec: [`bug.attach_blob`](../blob/master/packages/bug.spec.sql#attach_blob),
body: [`bug.attach_blob`](../blob/master/packages/bug.sql#attach_blob)

If you want to investigate large objects you want be able to do that with 4000 chars limit on `debug_log.message` nor `debug_log.arguments`.
For this purposes you can call `bug.attach_blob` with binary payload and optional name and it will be attached to your recent `debug_log.log_id`.

<br />



#### Signature <!-- SIGNATURE -->

```sql
    PROCEDURE attach_blob (
        in_payload          BLOB,
        in_lob_name         debug_log_lobs.lob_name%TYPE    := NULL,
        in_log_id           debug_log_lobs.log_id%TYPE      := NULL
    );
```
<!-- END -->

<details><summary>Show code</summary><p><!-- SOURCE_CODE -->

```sql
    PROCEDURE attach_blob (
        in_payload          BLOB,
        in_lob_name         debug_log_lobs.lob_name%TYPE    := NULL,
        in_log_id           debug_log_lobs.log_id%TYPE      := NULL
    ) AS
        rec                 debug_log_lobs%ROWTYPE;
    BEGIN
        bug.log_module(in_log_id, in_lob_name);
        --
        rec.log_id          := log_id.NEXTVAL;
        rec.parent_log      := NVL(in_log_id, recent_log_id);
        rec.payload_blob    := in_payload;
        rec.lob_name        := in_lob_name;
        rec.lob_length      := DBMS_LOB.GETLENGTH(rec.payload_blob);
        --
        INSERT INTO debug_log_lobs VALUES rec;
    END;
```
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
    bug.attach_blob (
        in_payload  => NULL,
        in_name     => 'FILE_NAME'  -- optional name
    );
END;
```

<br />
