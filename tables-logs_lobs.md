# `logs_lobs` table

Source code: [`logs_lobs`](../blob/master/tables/logs_lobs.sql)

Description of table which holds large objects related to existing `logs` record (via `parent_log` column).

<!-- TABLE -->
| ID | Column name                    | Data type        | NN  | PK  | FK  | Comment |
| -: | :----------------------------- | :--------------- | :-: | :-: | :-: | :------ |
|  1 | `log_id`                         | NUMBER           | Y | Y |  | ID to have multiple LOBs attached to single row in LOGS |
|  2 | `log_parent`                     | NUMBER           | Y |  | Y | Referenced log_id in LOBS table |
|  3 | `lob_name`                       | VARCHAR2(255)    |  |  |  | Optional name of the object/file |
|  4 | `lob_length`                     | NUMBER           |  |  |  | Length in bytes |
|  5 | `payload_blob`                   | BLOB             |  |  |  | BLOB payload |
|  6 | `payload_clob`                   | CLOB             |  |  |  | CLOB payload |
|  7 | `payload_xml`                    | XMLTYPE          |  |  |  | XML payload |
|  8 | `payload_json`                   | CLOB             |  |  |  | JSON payload |
<!-- END -->

<br />



#### `logs_lobs.log_id`, `logs_lobs.log_parent` - to build the tree structure

`logs_lobs.log_id` is generated via [`log_id`](../blob/master/sequences/log_id.sql) sequence.

`logs_lobs.parent_log` is reference to related record in [`logs`](./tables-logs) table.

<br />



#### `logs_lobs.lob_name`

`logs_lobs.lob_name` is optional name of your LOB/file.

<br />



#### `logs_lobs.lob_length`

`logs_lobs.lob_length` is calculated automaticaly.

<br />



#### `logs_lobs.clob_content`, `logs_lobs.blob_content`

`logs_lobs.clob_content` can be populated via calls to overloaded
[`tree.attach_clob`](./packages-tree.attach_clob) procedure with `CLOB` or `XMLTYPE` arguments and optional `logs_lobs.lob_name`.

For binary LOBs use `logs_lobs.blob_content` resp. [`tree.attach_blob`](./packages-tree.attach_blob) procedure.

<br />
