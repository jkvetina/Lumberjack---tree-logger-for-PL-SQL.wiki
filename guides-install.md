# Install guide draft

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
@./procedures/bug_process_dml_errors.sql
--
@./packages/bug.spec.sql
@./packages/ctx.spec.sql
@./packages/ctx.sql
@./packages/bug.sql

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
@./jobs/bug_process_dml.sql
@./jobs/bug_purge_old.sql
```
