# (de)BUG - simple to use yet powerful PL/SQL debugger

Purpose of this project is to track all errors (and debug messages) in ORACLE database as a tree
so you can quickly analyze what happened.\
It has automatic scope recognition, simple arguments passing and many interesting features.

[![Paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=EX68GXSFFWV2S&item_name=(de)BUG+-+PL/SQL+debugger&currency_code=EUR&source=url) &nbsp;
If you like my work, please consider donation.

<br />



### Describe objects
- [tables]() overview
  - [`debug_log`]()
  - [`debug_log_lobs`]()
  - [`debug_log_tracking`]()
- [views]() overview
  - [`debug_log_tree`]()
  - [`debug_log_check_modules`]()
- [packages]() overview
  - [`bug`]() overview
  - [`ctx`]() overview

<br />



### Basic functionality

#### Log different kind of messages
  - [`bug.log_module`](), [`bug.log_action`]()
  - [`bug.log_debug`](), [`bug.log_result`]()
  - [`bug.log_warning`](), [`bug.log_error`]()

#### Log environment variables
  - [`bug.log_context`](), [`bug.log_userenv`](), [`bug.log_cgi`]()

#### Track time for current module/action or selected log record
  - [`bug.update_timer`]()

#### Track long operations with single call
  - [`bug.update_progress`]()

<br />



<!--
- raise application errors thru single point
  - [`bug.raise_error`]()
- log large objects
  - [`bug.attach_clob`](), [`bug.attach_blob`]()
- DML error support with bind variables
- supports app contexts, APEX...
-->
