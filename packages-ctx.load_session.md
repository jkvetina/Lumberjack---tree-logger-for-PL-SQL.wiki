# `ctx.load_contexts`

Repository spec: [`ctx.load_contexts`](../blob/master/packages/ctx.spec.sql#load_contexts),
body: [`ctx.load_contexts`](../blob/master/packages/ctx.sql#load_contexts)

This procedure retrieves latest payload for requested app/user/session and set it as current.

<br />



#### Signature <!-- SIGNATURE -->

```sql
PROCEDURE load_contexts (
    in_user_id          contexts.user_id%TYPE       := NULL,
    in_app_id           contexts.app_id%TYPE        := NULL,
    in_session_db       contexts.session_db%TYPE    := NULL,
    in_session_apex     contexts.session_apex%TYPE  := NULL
);
```
<!-- END -->

<!-- SOURCE_CODE -->
<details><summary>Show code (44 lines)</summary><p>

```sql
PROCEDURE load_contexts (
    in_user_id          contexts.user_id%TYPE       := NULL,
    in_app_id           contexts.app_id%TYPE        := NULL,
    in_session_db       contexts.session_db%TYPE    := NULL,
    in_session_apex     contexts.session_apex%TYPE  := NULL
) AS
    rec                 contexts%ROWTYPE;
BEGIN
    rec.app_id          := COALESCE(in_app_id,          ctx.get_app_id(),       0);
    rec.user_id         := COALESCE(in_user_id,         ctx.get_user_id());
    rec.session_db      := COALESCE(in_session_db,      ctx.get_session_db(),   0);
    rec.session_apex    := COALESCE(in_session_apex,    ctx.get_session_apex(), 0);
    --
    bug.log_module(rec.app_id, rec.user_id, rec.session_db, rec.session_apex);

    -- find best session
    BEGIN
        -- try exact match first
        SELECT x.payload INTO rec.payload
        FROM contexts x
        WHERE x.app_id          = rec.app_id
            AND x.user_id       = rec.user_id
            AND x.session_db    = rec.session_db
            AND x.session_apex  = rec.session_apex;
    EXCEPTION
    WHEN NO_DATA_FOUND THEN
        -- try partial match and use latest session
        SELECT MIN(x.payload) KEEP (DENSE_RANK FIRST
            ORDER BY CASE
                    WHEN x.session_apex = rec.session_apex  THEN 1
                    WHEN x.session_db   = rec.session_db    THEN 2
                    END NULLS LAST,
                x.updated_at DESC
            )
        INTO rec.payload
        FROM contexts x
        WHERE x.app_id          = rec.app_id
            AND x.user_id       = rec.user_id;
    END;
    --
    IF rec.payload IS NOT NULL THEN
        ctx.apply_payload(rec.payload);
    END IF;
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
