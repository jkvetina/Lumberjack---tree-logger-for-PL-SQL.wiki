# `ctx.load_contexts`

Repository spec: [`ctx.load_contexts`](../blob/master/packages/ctx.spec.sql#load_contexts),
body: [`ctx.load_contexts`](../blob/master/packages/ctx.sql#load_contexts)

This procedure retrieves latest payload for requested app/user/session and set it as current.

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE load_session (
    in_user_id          sessions.user_id%TYPE       := NULL,
    in_app_id           sessions.app_id%TYPE        := NULL,
    in_page_id          sessions.page_id%TYPE       := NULL,
    in_session_db       sessions.session_db%TYPE    := NULL,
    in_session_apex     sessions.session_apex%TYPE  := NULL,
    in_created_at_min   sessions.created_at%TYPE    := NULL
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (56 lines)</summary><p>

```sql
PROCEDURE load_session (
    in_user_id          sessions.user_id%TYPE       := NULL,
    in_app_id           sessions.app_id%TYPE        := NULL,
    in_page_id          sessions.page_id%TYPE       := NULL,
    in_session_db       sessions.session_db%TYPE    := NULL,
    in_session_apex     sessions.session_apex%TYPE  := NULL,
    in_created_at_min   sessions.created_at%TYPE    := NULL
) AS
    rec                 sessions%ROWTYPE;
BEGIN
    rec.user_id         := COALESCE(in_user_id,         ctx.get_user_id());
    rec.app_id          := COALESCE(in_app_id,          ctx.get_app_id(),       0);
    rec.page_id         := COALESCE(in_page_id,         ctx.get_page_id(),      0);
    rec.session_db      := COALESCE(in_session_db,      ctx.get_session_db(),   0);
    rec.session_apex    := COALESCE(in_session_apex,    ctx.get_session_apex(), 0);
    --
    --bug.log_module(rec.user_id, rec.app_id, rec.page_id, rec.session_db, rec.session_apex);

    -- find best session, try exact match first
    SELECT MIN(s.contexts) KEEP (DENSE_RANK FIRST ORDER BY s.session_id DESC)
    INTO rec.contexts
    FROM sessions s
    WHERE s.user_id         = rec.user_id
        AND s.app_id        = rec.app_id
        AND s.page_id       = rec.page_id
        AND s.session_db    = rec.session_db
        AND s.session_apex  = rec.session_apex
        AND s.created_at    >= NVL(in_created_at_min, TRUNC(SYSDATE));

    -- try partial match, use latest session
    IF rec.contexts IS NULL THEN
        SELECT
            MIN(s.contexts) KEEP (DENSE_RANK FIRST
                ORDER BY CASE
                        WHEN s.session_apex = rec.session_apex  THEN 1
                        WHEN s.session_db   = rec.session_db    THEN 2
                        END NULLS LAST,
                    s.session_id DESC
                )
        INTO rec.contexts
        FROM sessions s
        WHERE s.user_id         = rec.user_id
            AND s.app_id        = rec.app_id
            AND s.created_at    >= NVL(in_created_at_min, TRUNC(SYSDATE));
    END IF;

    -- prepare contexts
    IF rec.contexts IS NOT NULL THEN
        ctx.apply_contexts(rec.contexts);
    END IF;

    --
    -- @TODO: prepare APEX items
    --
    NULL;
END;
```
</p></details>
<!-- END -->
<br />



### Minimal example

```sql
BEGIN
    bug.log_module();
    ctx.init();

    -- get latest payload for current app/user and set it as current
    ctx.load_contexts (
        in_app_id           => ctx.get_app_id(),
        in_user_id          => ctx.get_user_id(),
        in_session_db       => NULL,
        in_session_apex     => NULL
    );
END;
/
```

Check current contexts:

```sql
SELECT s.*
FROM session_contexts s
ORDER BY 1, 2;
```

<br />
