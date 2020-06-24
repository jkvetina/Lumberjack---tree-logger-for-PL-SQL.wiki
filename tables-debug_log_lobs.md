# `debug_log_lobs` table

Source code: [`debug_log_lobs`](../blob/master/tables/debug_log_lobs.sql)

Description of table which holds large objects related to existing `debug_log` record (via `parent_log` column).

| ID | Column name                    | Data type        | NN | PK | Comment |
| -: | :----------------------------- | :--------------- | -- | -- | :------ |
|  1 | `log_id`                       | NUMBER           | Y | Y | ID to have multiple LOBs attached to single row in LOGS |
|  2 | `parent_log`                   | NUMBER           | Y | N | Referenced log_id in LOBS table |
|  3 | `lob_name`                     | VARCHAR2(255)    | N | N | Optional name of the object/file |
|  4 | `lob_length`                   | NUMBER           | N | N | Length in bytes |
|  5 | `blob_content`                 | BLOB             | N | N | BLOB |
|  6 | `clob_content`                 | CLOB             | N | N | CLOB |

<br />



#### `debug_log_lobs.log_id`, `debug_log_lobs.log_parent` - to build the tree structure

`debug_log_lobs.log_id` is generated via [`log_id`](../blob/master/sequences/log_id.sql) sequence.

`debug_log_lobs.parent_log` is reference to related record in [`debug_log`](./tables-debug_log) table.

<br />



#### `debug_log_lobs.lob_name`

`debug_log_lobs.lob_name` is optional name of your LOB/file.

<br />



#### `debug_log_lobs.lob_length`

`debug_log_lobs.lob_length` is calculated automaticaly.

<br />



#### `debug_log_lobs.clob_content`, `debug_log_lobs.blob_content`

`debug_log_lobs.clob_content` can be populated via calls to overloaded
[`bug.attach_clob`](./packages-bug.attach_clob) procedure with `CLOB` or `XMLTYPE` arguments and optional `debug_log_lobs.lob_name`.

For binary LOBs use `debug_log_lobs.blob_content` resp. [`bug.attach_blob`](./packages-bug.attach_blob) procedure.

<br />
