# (de)BUG - simple to use yet powerful PL/SQL debugger

Purpose of this project is to track all errors (and debug messages) in ORACLE database as a tree
so you can quickly analyze what happened.\
It has automatic scope recognition, simple arguments passing and many interesting features.

[![Paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=EX68GXSFFWV2S&item_name=(de)BUG+-+PL/SQL+debugger&currency_code=EUR&source=url) &nbsp;
If you like my work, please consider donation.

<br />



### Overview

- log different kind of messages
  - [`debug_log`]() table, flags...
  - [`bug.log_module`](), [`bug.log_action`]()
  - [`bug.log_debug`](), [`bug.log_result`]()
  - [`bug.log_warning`](), [`bug.log_error`]()
- log environment variables
  - [`bug.log_context`](), [`bug.log_userenv`](), [`bug.log_cgi`]()
- simple time tracker for selected operations
  - [`bug.update_timer`]()
- track longops with single call
  - [`bug.update_progress`]()
- raise application errors thru single point
  - [`bug.raise_error`]()
- log large objects
  - [`bug.attach_clob`](), [`bug.attach_blob`]()
- DML error support with bind variables
- supports app contexts, APEX...

