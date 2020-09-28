# Install guide

```
--
-- 1. create tables and sequences
--
@./tables/logs.sql.sql
@./tables/logs_lobs.sql
@./tables/logs_setup.sql
@./tables/users.sql
@./tables/sessions.sql
--
@./sequences/log_id.sql
@./sequences/session_id.sql

--
-- 2. create packages and procedures
--
@./procedures/recompile.sql
@./procedures/process_dml_errors.sql
--
@./packages/tree.spec.sql
@./packages/sess.spec.sql
@./packages/sess.sql
@./packages/tree.sql

--
-- 3. create views
--
@./views/logs_tree.sql
@./views/logs_dml_errors.sql
@./views/logs_profiler.sql
@./views/logs_profiler_sum.sql
@./views/logs_modules.sql

--
-- 4. create jobs
--
@./jobs/process_dml_errors_.sql
@./jobs/purge_old_logs.sql

--
-- 5. create context
--
CREATE CONTEXT APP USING &USER.sess;
```
