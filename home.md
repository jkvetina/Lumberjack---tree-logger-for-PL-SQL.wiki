# (de)BUG - simple to use yet powerful PL/SQL debugger

Purpose of this project is to track all errors (and debug messages) in ORACLE database as a tree
so you can quickly analyze what happened.\
It has automatic scope recognition, simple arguments passing and many interesting features.

[![Paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=EX68GXSFFWV2S&item_name=(de)BUG+-+PL/SQL+debugger&currency_code=EUR&source=url) &nbsp;
If you like my work, please consider donation.

<br />



### Describe objects
- [tables](../tables) overview
  - [`debug_log`](../tables-debug_log)
  - [`debug_log_lobs`](../tables-debug_log_lobs)
  - [`debug_log_tracking`](../tables-debug_log_tracking)
- [views](../views) overview
  - [`debug_log_tree`](../views-debug_log_tree)
  - [`debug_log_check_modules`](../views-debug_log_check_modules)
- [packages](../packages) overview
  - [`bug`](../packages-bug) overview
  - [`ctx`](../packages-ctx) overview

<br />



### Basic functionality

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`bug.log_module`](../packages-bug.log_module)   | Y | Y | Used at start of your every module |
| [`bug.log_action`](../packages-bug.log_action)   | Y | Y | Used in longer modules or to highlight something in log |
| [`bug.log_debug`](../packages-bug.log_debug)     | Y | Y | Used for any debug info |
| [`bug.log_result`](../packages-bug.log_result)   | Y | Y | Used to store results of your calculations |
| [`bug.log_warning`](../packages-bug.log_warning) | Y | Y | Used to log warning messages with callstacks attached |
| [`bug.log_error`](../packages-bug.log_error)     | Y | Y | User to store errors with callstacks attached |

<br />



### Tracking time and progress of long operations

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`bug.update_timer`](../packages-bug.update_timer)       |  | Y | Track time for current module/action or selected log record |
| [`bug.update_progress`](../packages-bug.update_progress) |  | Y | Track long operations progress with single call |

<br />



### Logging environment variables

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`bug.log_context`](../packages-bug.log_context) | Y | Y | Logging `SYS_CONTEXT` values with `LIKE` filter |
| [`bug.log_userenv`](../packages-bug.log_userenv) | Y | Y | Logging `USERENV` values with `LIKE` filter |
| [`bug.log_cgi`](../packages-bug.log_cgi)         | Y | Y | Logging `CGI_ENV` browser values with `LIKE` filter |

<br />



### Logging large objects

| Module name | Function | Procedure | Description |
| :---------- | :------: | :-------: | :---------- |
| [`bug.attach_clob`](../packages-bug.attach_clob) |  | Y | Attach `CLOB` or `XMLTYPE` payload to previous log record |
| [`bug.attach_blob`](../packages-bug.attach_blob) |  | Y | Attach `BLOB` payload to previous log record |

<br />




<!--
- raise application errors thru single point
  - [`bug.raise_error`]()
- log large objects
  - [`bug.attach_clob`](), [`bug.attach_blob`]()
- DML error support with bind variables
- supports app contexts, APEX...
-->
