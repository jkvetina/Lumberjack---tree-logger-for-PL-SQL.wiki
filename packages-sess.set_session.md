# `sess.set_session`

Repository spec: [`sess.set_session`](../blob/master/packages/sess.spec.sql#set_session),
body: [`sess.set_session`](../blob/master/packages/sess.sql#set_session)

This is a trusted procedure. There is no user verification. If you set a user_id, it is set.

Current user_id can be retrieved by [`sess.get_user_id`](./packages-sess.get_user_id).

<br />



#### Signature (1) <!-- desc_spec($this, 1) -->
<!-- END -->

<!-- desc_body($this, 1) -->
<!-- END -->
<br />



#### Signature (2) <!-- desc_spec($this, 2) -->
<!-- END -->

<!-- desc_body($this, 2) -->
<!-- END -->
<br />



#### Signature (3) <!-- desc_spec($this, 3) -->
<!-- END -->

<!-- desc_body($this, 3) -->
<!-- END -->
<br />



### Minimal example

```sql
BEGIN
    tree.log_module();

    -- option a) clear all contexts
    -- you cant use sess.update_session without proper user_id
    sess.clear_session();

    -- option b) set user_id and clear all contexts
    sess.set_session('JKVETINA', in_contexts => NULL);

    -- option c) set user_id and load contexts from previous session
    sess.set_session('JKVETINA');

    -- your code
    NULL;
END;
/
```

<br />
