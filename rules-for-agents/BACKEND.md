# Backend Rules, Audit Checklist and Hardening Guide (BACKEND.md)

General backend rulebook for **every codebase I build or review**, for any product, stack or client. Use it in two ways:

1. **Building a new backend**: follow sections 1 to 17 from the first commit so the known problems below never appear.
2. **Auditing an existing codebase**: walk the checklist in section 18, rank findings by severity, fix them, and test each fix (section 16).
3. **Structuring any backend the way I do**: Part II (sections 20 to 39) describes my house architecture and design patterns (layers, config, clients, services, errors, tasks, API, Redis state, Docker, tests, docs), extracted from my FastAPI + Huey + Redis projects. When an AI builds or extends a backend for me it must follow Part II as well as Part I.
4. **Reusing my own code and infrastructure**: Part III (sections 40 to 45) points to my reusable module library (`python-playground`), my hardened compose templates (`Compose-Files`), and the rules for logging, debugging and production. **Always check them before writing new code.**

It was distilled from real audits and fixes of a Flask + MongoDB + MQTT scheduler (long-running process) and a Flask + MongoDB + EMQX web panel (Vercel serverless). Examples use Python/Flask/Mongo, but every rule is stack-independent; section 17 adds Flask, FastAPI and Django notes. The sibling file `THEME.md` covers front-end design.

---

## 0. Read the project first (mandatory)

Never audit or change a backend blindly.

1. Read `AGENTS.md`, `README.md`, `.env.sample`, API docs and any `CLAUDE.md` in full. Learn what the product does, who uses it, the structure, entry point, how routes are registered, how config is loaded, data model, auth model, background jobs, external services and deployment target (long-running container vs serverless).
2. Read the code that matters before judging it: config loading, app factory/entry file, auth, every route file, the data-access layer, background/scheduler code, external clients (broker, SMTP, payment, APIs).
3. **Find the process model.** Long-running single process, multi-worker server, or serverless? Many rules (rate limits, revocation, locks, caches, scheduler) depend on it (section 9).
4. Run it locally against throwaway infrastructure (section 16) and look at real requests and responses before changing anything.
5. Project rules about behaviour, security and deployment win over defaults here; ask when something is unclear instead of guessing. Update the project's `AGENTS.md` / `README.md` in the same commit as the fix.
6. Before writing a helper, client, wrapper or compose file, `git pull` and check `python-playground` and `Compose-Files` (section 40); prefer the newest copy among them and my latest projects (`mst-ytdl`, `wms`). `MCP-HUB` is older: where it differs from `mst-ytdl`/`wms`, follow the newer ones.

---

## 1. Principles

1. **Validate before you write.** Reject bad input with a 4xx before anything touches the database or a device. Never half-apply a request.
2. **Whitelist, never pass through.** Build documents from named, validated fields. Never store or update with a raw request body.
3. **The server decides identity and permission**, never the client. A flag in a request body ("verified", "admin", "owner") is data, not truth.
4. **State must survive the process model.** No security state (rate limits, revocation lists, OTP attempts, locks) in process memory unless there is exactly one process and it never restarts.
5. **Same answer for known and unknown.** Do not reveal whether an account, email or id exists.
6. **Fail loudly in logs, quietly to users.** Log the cause with context (no secrets); return a short generic message and the right status code.
7. **Never leak secrets**: not to the browser, not to logs, not in URLs, not in error text, not in git.
8. **Everything external has a timeout** and a bounded retry. A hung dependency must not hang the app.
9. **Idempotent and recoverable.** Retrying a request or restarting the process must not duplicate work or lose it.
10. **No side effects at import time.** Importing a module only defines things; a start function connects, starts threads and loads state.
11. **Small, boring, testable.** One place for each concern (validators, auth helpers, data access). Prove every fix with a test that failed before.

---

## 2. Project structure and startup

- Entry file only wires the app: config, extensions, route registration, error handlers, start/stop. **No business logic in the entry file.**
- One shared-helpers module (config, DB handles, auth helpers, validators) that does **not** import route modules (avoid circular imports). Routes import from it.
- **No work at import time**: no connecting to brokers, starting threads or schedulers, running network checks, `os.system(...)`, `sys.exit(...)`, creating indexes, or loading jobs on import. Put it in `start_background_services()` (called by the entry point) and a matching `stop_...()`.
- Frameworks with auto-reloaders import the app twice (debug watcher + child): guard startup so only the serving process starts services.
- **Library code never calls `sys.exit()`.** Raise exceptions; callers decide. A `sys.exit` inside a job thread kills the process (or silently does nothing).
- Create indexes on startup (or first request, once per instance) and **report failure without crashing** (for example a unique index failing because duplicates already exist).
- Shared handles (DB client, HTTP session) are created **once** and reused. Never create a second database client "just for this module".
- Never mutate a shared object to switch context (for example `db.switch_collection()` that changes the shared instance used by other threads). Return a new lightweight view instead.
- Add a health endpoint (sections 12 and 13). Handle SIGTERM/SIGINT: stop services, close connections.

---

## 3. Configuration and secrets

- All config comes from environment variables with documented defaults in `.env.sample`. Required secrets (`SECRET_KEY`, DB URL, API keys) must be present in production; **refuse to start without them** (dev may generate a random fallback and log a warning).
- **Never commit `.env`, keys, tokens or passwords.** If a secret was ever committed (`git ls-files .env`), treat it as leaked: untrack it (`git rm --cached .env`, confirm the deployment does not depend on the committed file first), rotate every secret in it, and consider history rewriting.
- Never output secrets in logs, error pages, health checks or API responses. Never paste real secrets into tickets, chats or test files; use placeholders.
- Parse typed config once (`int`, `bool`, lists) in one place; fail on bad values at startup.
- Separate secrets per purpose when practical (JWT key, session key, HMAC key for OTP hashing).
- Dev/prod switch (`FLASK_ENV`/`APP_ENV`) controls cookie `Secure`, debug, static serving and HSTS; never run debug servers in production.
- Document every env var (name, meaning, default, required) in the README table.

---

## 4. Authentication and sessions

### 4.1 Passwords
- Hash with a slow, salted algorithm (argon2, bcrypt, scrypt or pbkdf2-sha256 with a high iteration count). Never store or log plain passwords.
- Verification helpers return `False` for missing, malformed or wrong hashes; they never raise.
- **Constant-ish time:** when the account does not exist, still verify against a dummy hash so timing does not reveal it.
- Length rules: min 8, max 128 (limits hashing cost). Do not silently `strip()` the password at login; if legacy accounts were stripped, try raw then stripped.
- Never re-render a form with the submitted password in it.

### 4.2 Login flow
- Login requires a **verified/active** account. An unverified account that knows its password may get a "please verify" message; strangers never learn anything.
- Rate limit per IP **and** per account (section 7). Same generic message for unknown email and wrong password.
- Normalise emails (strip, lower-case) on every path; keep a case-insensitive lookup fallback for legacy mixed-case data. Add a **unique index** on email.

### 4.3 Tokens (JWT) and cookies
- Claims: `sub/user_id`, `role`, `jti` (unique id), `iat`, `exp`. **Require** `exp`, `iat`, `jti` when decoding; allow ~10 s leeway for clock skew.
- Times are **timezone-aware UTC** (`datetime.now(timezone.utc)`). Naive local `datetime.now()` makes tokens invalid or too long-lived on non-UTC machines.
- Pin the algorithm list when decoding (`algorithms=["HS256"]`), never accept `none`. Keep the key out of the repo.
- Cookie: `HttpOnly`, `Secure` in production, `SameSite=Lax`, sensible `max_age`. Remember-me uses a longer expiry.
- **Revocation must be persistent and shared:** store revoked `jti` values in the database with a TTL index (`expires_at`), check it on every decode, **fail closed** if the check cannot run. Logout, token refresh and token switching revoke the old token.
- **Password change / reset invalidates other sessions:** store `sessions_valid_after` on the user; reject tokens whose `iat` is older. Re-issue a fresh cookie to the device that made the change.
- Sensitive actions (delete account, change email) require a **recent login** (for example issued in the last 15 minutes) or password re-entry.
- Logout is `POST`. If a legacy `GET /logout` must remain, ignore it when `Sec-Fetch-Site: cross-site`.
- Separate user and admin cookies and check the `role` claim on every protected route.

### 4.4 OAuth / social login
- Validate `state` (constant-time compare) **and** an OIDC `nonce`; one-time use; bound to the flow (user vs admin) so a state from one flow cannot finish another.
- Verify the ID token: signature (JWKS, refresh on unknown `kid`), issuer, audience, expiry, nonce. If an ID token is present and fails, **reject; do not fall back** to a weaker path.
- Require `email_verified = true` before trusting an email.
- The proof of "verified by the provider" lives in the **server session**, set only by the OAuth callback. Registration must read it from there, never from a client-sent flag.
- One redirect URI per callback path; do not reuse a single env value for two callbacks. Do not request offline access unless needed.
- Admin access = verified email in an allow-list env var; log denied attempts without the token.

### 4.5 One-time codes (OTP / email verification / password reset)
- Generate with a cryptographically secure source (`secrets`), never `random`.
- Store a **keyed hash** (HMAC with a server secret) bound to the **purpose** (`verify` vs `reset`), plus `expiry` (UTC), `attempts`. Never store or log the code, never put it in the email subject.
- Max 5 wrong attempts per issued code, then destroy it (atomic `$inc`/`UPDATE ... RETURNING`). Single use: clear on success. Expire (about 15 minutes).
- A code for one purpose must not work for another.
- **Email links must not act on GET.** Mail scanners and previews open every link. The link opens a confirm page; the action is a `POST`.
- Sending codes is rate limited per email and per IP, and answers identically for known and unknown addresses. Only send verification codes to accounts that are actually pending verification, and never flip an existing verified account back to "unverified" from an unauthenticated call.

### 4.6 Registration
- Required fields validated (email format, name, phone, password length, counts, URLs); lengths capped; control characters and `<>` stripped from free text.
- Create the account as **unverified**. Becoming verified happens only through a proven channel (OTP confirm or OAuth session proof).
- Re-registering an unverified email may replace the pending record; a verified email returns "already exists" (this is the one place revealing existence is acceptable, behind a rate limit).
- Do the external provisioning (broker account, tenant, billing customer) **before** marking the account verified; if it fails, keep it pending and tell the user to retry.

---

## 5. Authorization and input validation

- **No mass assignment.** For every create/update endpoint list the allowed fields explicitly, validate each, and build the stored document from those only. Fields like `is_admin`, `verified`, `role`, `password_hash`, `otp*`, `emqx_password`, `tokens`, `email` (on profile update) are never taken from the body.
- **Ownership checks on every object id.** A user may only edit tokens/devices/records that belong to them (compare against their own record, not the client's claim). Ignore or 403 foreign ids; never create ownership by adding an id to your own list.
- Validate types, ranges and lengths: clamp numbers (`1..86400`), enums (`daily|one-time`), booleans (accept `true/false/0/1` strings explicitly), lists of strings, URLs (`http(s)` only), phone/email patterns, IANA timezones, ids matching `[A-Za-z0-9_-]{3,32}` when they become database field paths.
- **Never build query operators or field paths from user input.** A key like `a.b` or `$where` in a user-controlled dict is an injection vector (NoSQL) just as string-concatenated SQL is.
- Parse JSON with a safe helper (`silent=True`, must be a dict): bad JSON is **400**, not 500.
- Reject oversized bodies (`MAX_CONTENT_LENGTH`) with 413.
- Use parameterised queries / ORM binding for SQL; for Mongo, pass values only.
- Validate the **final** state on update (for example a changed `type` needs a matching `time` format), validate everything first, write once. Roll back (or restore the previous document and job) if a follow-up step fails.
- Treat file uploads, URLs fetched server-side (SSRF), redirects (`next=` must be a relative path), and regexes (ReDoS) as hostile input.
- Escape on output: templates autoescape; HTML email values go through `html.escape` and URL values through `quote`.

---

## 6. Data layer (MongoDB, SQL)

- **Indexes:** unique on natural keys (email), compound on hot queries, **partial unique** for "only one active X per Y", **TTL** for expiring data (revoked tokens, rate limits, OAuth states, OTP). Create them idempotently at startup.
- **Timeouts and pool:** short `serverSelectionTimeoutMS` (about 5 s), `connectTimeoutMS`, `socketTimeoutMS`, small `maxPoolSize` on serverless. One client per process.
- **Distinguish "not found" from "database down".** Helper reads take `strict=True` and raise a `DatabaseError`; map it to **503** (not "wrong password" or 404). Do not swallow exceptions and return `[]`/`False` on auth paths.
- Update helpers return distinct results: modified / matched-but-unchanged / not matched / error.
- Use **atomic operators** for counters and state machines (`$inc`, `findOneAndUpdate` with a filter, `UPDATE ... WHERE status = 'x'`) instead of read-modify-write. Handle duplicate-key errors as a normal outcome (409), never a 500.
- Migrations that run on read (legacy schema to new schema) must be idempotent and filtered (`{"tokens": {"$type": "array"}}`) so two requests cannot both migrate.
- **Never log documents, queries with personal data, OTPs, hashes or passwords.** Log counts and ids.
- Never return password hashes, OTP fields, session fields or third-party passwords from any API, template or admin list. Keep a `SECRET_FIELDS` list and strip it in one place.
- Cap list endpoints (limit/pagination) so one request cannot pull the whole collection.
- Deleting a parent deletes (or archives) its children (schedules, timers, sessions, external accounts). Order external cleanup so a failure leaves a recoverable state.
- Wall-clock times in the database are UTC. Convert at the edges.

---

## 7. Rate limiting and abuse control

- **Stored in shared state** (database/Redis) with TTL, not in process memory. Fixed-window counter pattern:

```python
def rate_limited(bucket, key, limit, window_s):
    now = utcnow(); _id = f"{bucket}:{key}"
    doc = coll.find_one_and_update({"_id": _id, "expires_at": {"$gt": now}}, {"$inc": {"count": 1}}, return_document=AFTER)
    if doc is None:
        coll.replace_one({"_id": _id}, {"_id": _id, "count": 1, "expires_at": now + timedelta(seconds=window_s)}, upsert=True)
        return False
    return doc["count"] > limit        # fail open if the store is down; the request needs the DB anyway
```

- Key by **client IP and by account/email** (distributed guessing hits one account from many IPs). For authenticated APIs key by user id (taken from a **signature-verified** token, expiry ignored so an expired token cannot fall into the IP bucket), so users behind one NAT do not share a budget.
- Typical budgets: login 20 per 10 min per IP and 10 per 10 min per email; sign-up 30 per hour per IP; code sending 5 per 15 min per email and 15 per 15 min per IP; code verification 30 per 10 min per IP plus 5 attempts per code; password reset like code sending; expensive proxies (weather, search) 30 per minute per user; general API default 120 per minute per user. Do not use tiny daily caps: a page left open must not lock the user out (UI polling at 5 s is 12 requests per minute).
- **Real client IP:** behind a proxy use `X-Forwarded-For` only when `TRUSTED_PROXY_COUNT` > 0, counted **from the right** (or the platform's header); otherwise clients can spoof it. Leave it at 0 when the app is directly exposed.
- 429 responses with a friendly message; exempt health checks.
- Also cap outbound costs: email sending, SMS, third-party API quotas.

---

## 8. Web protections (CSRF, headers, CORS)

- **CSRF:** every state-changing request (`POST/PUT/PATCH/DELETE`) must come from this site: compare `Origin` (or `Referer`) host with the request host and the configured base URL; if neither header exists, reject `Sec-Fetch-Site: cross-site`. API clients with no browser headers pass. Return 403 JSON.
- Cookies `SameSite=Lax` (not a substitute for the check above).
- Headers on every response: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` (or CSP `frame-ancestors 'none'`), `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` limited to what is used, HSTS in production, `Cache-Control: no-store` on personal pages and API answers.
- **CSP** for HTML: `default-src 'self'`; scripts `'self'` + static host + a **per-request nonce** (inline scripts get the nonce, no inline handlers); styles allow `'unsafe-inline'` and the font host; images `https:` `data:`; `connect-src` lists API/websocket/broker origins; `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`, `frame-ancestors 'none'`. Admin pages that use inline handlers may allow inline scripts, nowhere else. Test every page's console for violations.
- CORS: allow only known origins; never `*` with credentials.
- Do not reflect user input in redirects or error text (`?error=` codes map to fixed messages; arbitrary text is content spoofing).
- Do not expose the framework/version or stack traces. Errors return JSON/HTML with a short message and an id.

---

## 9. Process model: long-running vs serverless

### 9.1 Serverless (Vercel, Lambda, Cloud Run scale-to-zero)
- Many short-lived instances: **nothing important in memory** (rate limits, JTI blacklist, OTP state, caches that affect correctness). Use the database with TTL indexes.
- Keep every request under the platform time limit (about 10 s on a hobby plan): EMQX/HTTP timeouts 4 s with 2 attempts, SMTP timeout 8 s, DB selection timeout 5 s. Do not run long jobs or background threads (they freeze after the response); move them to a queue or cron.
- Cold start cost: create the DB client at module scope, create indexes lazily once per instance, no blocking startup health checks.
- Instance-local caches are fine for performance only (for example 10-minute weather cache), never for correctness.
- Static assets usually live elsewhere (CDN/bucket): deploy order matters (section 15).

### 9.2 Long-running (container, VM)
- **Exactly one process may run the scheduler/cron/worker loop.** Run the web server with one worker and many threads (`gunicorn -w 1 --threads N`), or split the scheduler into its own service. Protect with an exclusive file/DB lock (`flock` on a lock file, waiting briefly so graceful reloads work); a second instance refuses to start. Otherwise every job fires once per process.
- Never run two app instances on the same database if each starts a scheduler.
- Recover on startup: reload active jobs from the database, mark expired timers/jobs as finished, re-schedule the rest (no lost or duplicated work after a restart).
- Handle graceful shutdown (SIGTERM): stop accepting work, finish or persist jobs, close connections.

### 9.3 Either way
- Use `ProxyFix`/trusted proxy count so scheme, host and client IP are right behind a reverse proxy.
- Time zone: store UTC; compute and display in the product's zone (for example IST) explicitly; never depend on the server's local zone.

---

## 10. Background jobs, schedulers and timers

- A job function re-reads its record from the database and checks `active`, `executed`, skip rules **at run time** (the record may have changed or been deleted since scheduling).
- Create/replace jobs idempotently (`replace_existing=True`); a bad new time must never remove the existing job; roll back the document if scheduling fails.
- One-time jobs mark themselves executed atomically; recurring jobs record `last_triggered`.
- "On for N seconds, then off" timers: schedule the revert, persist the state, and on restart reconcile (expired means revert now; pending means re-schedule). Enforce **one active timer per target** with a **partial unique index**; restarting/replaying a finished timer updates the existing record and returns **409** if another is running (not 500).
- Misfire grace and coalescing configured deliberately; log every execution with ids (no secrets).
- Publishing to devices or external systems: connect, wait for the acknowledgement, publish, wait until sent, disconnect, and **return True/False, never raise** into the scheduler thread.

---

## 11. External services (brokers, email, third-party APIs)

- **Timeouts on everything** (`requests.get(..., timeout=6)`, SMTP `timeout=8`, DB, broker). Bounded retries with backoff for 5xx and connection errors only; no retry on 4xx.
- Tune retries to the platform time budget (section 9.1).
- URL-encode ids placed in request paths (`quote(user_id, safe="")`): an email with `/` or `?` must not change the request.
- Treat "already exists" on create as success-with-reset (for example reset the password of an existing broker user); treat 404 on delete as success.
- **Create the external resource first, then save the local record; roll back the external resource if the local save fails.** For admin flows: if provisioning fails, return 502 and change nothing.
- Never return upstream error text to users; log it, return a generic message. Validate the shape of upstream payloads (missing keys must not crash with 500).
- Cache slow, rarely changing results (weather per ~11 km cell for 10 minutes); require login and rate limit proxy endpoints that spend your API quota.
- Message brokers: per-user credentials, **per-user topic ACLs** (a user may only publish/subscribe to their own topics; verify this on the broker, it is outside the app), retained messages deliberately, reconnect with backoff, never kill the process on connection failure.

### 11.1 Email (SMTP/API)
- One send helper: timeout, TLS, multipart with a **plain-text alternative**, validated recipient (no newlines), proper `From` name, returns True/False and never raises.
- Subject lines never contain codes. Links use the configured base URL (env), not hard-coded hosts; query values URL-encoded; all dynamic text HTML-escaped.
- Send synchronously only if fast; on serverless keep the timeout short, otherwise use a queue.
- Mail functions accept either a dict or a list from the data layer and handle empty input.

---

## 12. API design and error handling

- Correct status codes: 400 bad input, 401 not logged in, 403 forbidden/blocked, 404 not found, 409 conflict, 413 too large, 422 validation, 429 rate limited, 502 upstream failed, 503 dependency down, 500 only for real bugs.
- Consistent JSON error shape (`{"message": "..."}`; keep legacy keys the front end already reads, for example also `error`). Never include stack traces or internals.
- A database outage maps to 503 for API resources **and** page routes (custom API error handler plus app error handlers).
- Unauthenticated JSON endpoints return 401 JSON; browser pages redirect to `/login?next=...`.
- Keep response shapes stable: front ends depend on them. When changing one, search the JS and templates for every consumer first.
- Resource-style URLs and methods (section 3 of THEME.md for pages); idempotent `PUT/DELETE`; bulk endpoints validate ids as a list of strings and only touch the caller's own records.
- Pagination and caps on list endpoints; consistent sorting.
- Public endpoints return only what is needed: **health checks report ok/down per dependency only**; versions, hosts, database names and error strings go to an authenticated admin view.
- Do not make an endpoint public just because the front end calls it: proxies that use your keys need auth and limits.

---

## 13. Logging and observability

- Structured, levelled logs (DEBUG/INFO/SUCCESS/WARNING/ERROR/CRITICAL) with a component name. INFO for system events, WARNING for failed logins and rejected input, ERROR for dependency failures.
- **Never log**: passwords, hashes, OTPs, tokens, whole documents, full emails of strangers when avoidable, cookies, API keys, upstream secrets.
- Do not silence access logs of health checks only if noisy; keep everything else.
- Keep a `/ping` (or `/healthz`) that checks the database and key dependencies quickly (single attempt, short timeout) for uptime monitors.
- Remove debug leftovers (`os.system("clear")`, prints of secrets, `__import__` hacks).

---

## 14. Performance

- Reuse clients; one DB client per process; small pools on serverless.
- Indexes for every hot filter and sort; avoid scans on the login path (case-insensitive fallbacks only after the indexed lookups miss).
- Avoid N+1: fetch once, reuse. Do not re-fetch the same user several times in one request.
- Do heavy work (hashing is already heavy) once; cache pure computations; cache third-party results briefly.
- Short timeouts and fail-fast beat long hangs; bounded retries.
- Paginate/limit large reads; project only needed fields.
- Gzip/brotli at the edge; `Cache-Control` per route (no-store for personal, long for versioned static).
- Poll-friendly APIs: cheap list endpoints, ETags or small payloads for 5 to 30 s polling.

---

## 15. Deployment and static assets

- Environment variables set in the host (Vercel/Docker secrets), **not** in a committed file. Confirm what the deployment reads before untracking `.env`.
- Static assets served from a CDN/bucket: **changed asset gets a new filename** (or `?v=<hash>`), upload new files first, then deploy; templates reference only existing files. CDN invalidation only for in-place edits.
- Version links in templates (`?v={{ static_version }}`: env var, else commit id, else content hash).
- Docker: run as a non-root user where possible, pin base images, one process per container (or a documented process manager), healthcheck, restart policy.
- Reverse proxy sets `X-Forwarded-*`; the app is configured with the trusted proxy count.
- Rotate secrets after any exposure; document how.
- Record "what the user must do after deploy" (upload files, set env vars, run a migration) in the release summary.

---

## 16. Testing and verification method (do this for every audit and feature)

1. **Throwaway infrastructure**: a disposable database (Docker container on a free port), a local broker if needed, environment variables pinned to dummy values in a script so real secrets are never used. Never test against production devices, brokers or databases.
2. **Fake the outside world** in a launcher: emails go to a JSONL file, the third-party REST API is an in-memory fake that can be switched to fail (flag file), time-dependent code uses real waits only where unavoidable.
3. **Seed data** with known users: a verified user, a second user (for ownership tests), a legacy mixed-case user, a pending user, an admin token minted with the test secret.
4. **HTTP-level harness** (requests) covering: headers, login/lockout, registration (including forged flags and extra fields), OTP (wrong, locked, expired, replay, wrong purpose), enumeration (same answers), reset and session invalidation, update endpoints (mass assignment, foreign ids), admin API (secrets hidden, create/patch/delete, failure paths), CSRF origins, logout/revocation, body-size limit, forged and malformed tokens, delete cascade.
5. **Unit-level tests** (in-process app, mocked Google/SMTP/upstream): OAuth callbacks (`email_verified`, nonce, state, flow mix-up), helpers (validators, rate limiter window, client IP, OTP hashing), data layer (strict reads, update statuses, no mutation of inputs), email templates (escaping, encoding, no old domain), SMTP helper (timeout, TLS, alternative part).
6. **Every fix gets a check that fails before and passes after.** Run the full suite after each batch; re-run everything before committing. Report counts honestly (for example 151/151 and 49/49).
7. **Look at it in a real browser** for anything user-visible (CSP console errors, pages render, flows work), at several viewport sizes.
8. Clean up: stop servers, remove containers, never leave secrets in scratch files.

---

## 17. Stack notes

### Flask
- Application with `flask_restful` or plain routes; one `before_request` for CSRF + once-per-instance index creation + CSP nonce; one `after_request` for headers; `MAX_CONTENT_LENGTH`; subclass `Api.handle_error` to map `DatabaseError`/`PyMongoError` to 503; context processor injects `static_base_url`, `static_version`, `csp_nonce`.
- Sessions: `SESSION_COOKIE_HTTPONLY/SAMESITE/SECURE`; the secret key must be set in production.
- Flask-Limiter is fine for a single process; on serverless use the shared-store limiter in section 7.

### FastAPI
- Pydantic models are the whitelist (`extra="forbid"`), `Depends()` for auth and rate limiting, lifespan handler for startup/shutdown (no import-time work), `Jinja2Templates` for pages, middleware for headers/CSRF/CSP, exception handlers for DB errors. Async code must not call blocking drivers directly (use the async driver or a thread pool).

### Django
- Forms/serializers as the whitelist (never `fields = "__all__"` for writable models), `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `SECURE_*` settings, `django-ratelimit` or a shared-store limiter, `select_related`/`prefetch_related`, migrations for unique indexes, `AUTH_PASSWORD_VALIDATORS`, signals do not hide business rules.

### Any stack
Section 0 applies first: read how the project is organised and extend that, do not impose a new architecture.

---

## 18. Audit checklist (copy into the report; rank each finding)

Severity: **Critical** (account takeover, data exposure, remote abuse), **High** (brute force, lost/duplicate work, broken revocation), **Medium** (enumeration, robustness, info leaks), **Low** (hygiene, performance).

**Identity and access**
- [ ] Any flag from the client treated as truth (verified, admin, owner, role)?
- [ ] Mass assignment on register, profile update, admin create/edit (raw body stored)?
- [ ] Ownership check on every id (token/device/record), including preferences and aliases?
- [ ] Unverified accounts can log in? Unauthenticated endpoint can change a verified account's state? Re-register over a verified account?
- [ ] Passwords hashed slow + salted; verify never raises; dummy verify for unknown users; length limits; password echoed back in templates?
- [ ] OTP: `secrets`, hashed, purpose-bound, attempt-limited, expiring, single-use, not logged, not in subject, link does not act on GET?
- [ ] JWT: UTC aware times, required claims, revocation persistent and shared, fail closed, password change invalidates sessions, fresh login for delete?
- [ ] OAuth: state + nonce, flow-bound, ID token verified, `email_verified`, no fallback, redirect URIs per callback?
- [ ] Logout is POST or ignores cross-site GET?

**Exposure**
- [ ] Secrets in git (`.env`), in logs, in page JS (`USERDATA`), in admin lists, in `/ping`, in error text?
- [ ] Password hashes / OTP / session fields returned anywhere?
- [ ] Account enumeration through different messages, status codes or timing (login, send code, recover, reset, register)?
- [ ] Public proxy endpoints that spend API quota (weather, geocoding) without auth or limits?
- [ ] Health endpoint leaks hosts, db names, versions, exception strings?

**Abuse and web**
- [ ] Rate limits on login, register, code send/verify, recovery, reset, expensive endpoints, OAuth start? Stored in shared state? Right client IP behind the proxy?
- [ ] CSRF/Origin check on state-changing requests; security headers; CSP with nonce; HSTS; `no-store`; request size limit?
- [ ] Reflected content (`?error=` text), open redirects, injection through keys or operators, SSRF?

**Data and reliability**
- [ ] Unique index on natural keys; partial unique for single-active rules; TTL indexes; hot-path indexes?
- [ ] Timeouts and pool settings; one client; strict reads; DB outage gives 503?
- [ ] Atomic counters/state transitions; duplicate-key handled; idempotent migrations?
- [ ] Shared object mutated per request (collection switching)? Naive datetimes? Documents or OTPs in logs?
- [ ] Cascade on delete; external accounts cleaned; partial failures roll back?
- [ ] Every outbound call has a timeout and bounded retries; ids URL-encoded; upstream text not leaked; payload shape validated?
- [ ] Import-time side effects (threads, connects, `os.system`, `sys.exit`)? Second client? Blocking health check at startup?

**Process model**
- [ ] State in process memory on a serverless/multi-worker deployment (limiter, blacklist, locks)?
- [ ] More than one scheduler process possible? Lock? Startup recovery of jobs/timers?
- [ ] Jobs re-check their record at run time; safe to run twice; replay/duplicate conflicts return 409?

**Email**
- [ ] SMTP timeout, TLS, text alternative, address validation, escaped values, encoded links, config-driven base URL, dead domains removed?

**Delivery**
- [ ] Static assets renamed/versioned; upload-before-deploy noted; env vars documented; tests run; docs updated?

---

## 19. Anti-patterns (never)

- Trusting `request.json` fields for identity, permission or verification.
- `db.insert(request.get_json())` / `db.update(..., request.get_json())`.
- Security state in a Python dict on serverless (rate limits, token blacklist, OTP attempts).
- `random` for tokens, passwords or codes.
- Logging or returning documents, hashes, OTPs, tokens, API keys.
- Acting on `GET` links from email; logout by `GET`.
- Different answers for existing vs missing accounts on sensitive flows.
- `except Exception: return []` on auth reads (a DB outage becomes "not found" or "wrong password").
- Network calls without a timeout; retries without a bound; `sys.exit()` in library code; threads or connections at import time.
- Two scheduler processes; scheduler jobs that trust stale in-memory data.
- Mutating a shared DB helper to "switch" collections; creating a second DB client.
- Public endpoints that proxy paid APIs; health checks that print internals.
- Committing `.env`; leaving leaked secrets unrotated.
- Editing a deployed static file in place; deploying templates before their assets exist.
- Fixing one thing without a test that proves it and a full re-run to prove nothing else broke.

---

# Part II. House architecture and design patterns (how I structure a backend)

Extracted from three repos built the same way: **WMS** (`wms`: WhatsApp messaging service, FastAPI + Huey + Redis + WAHA), **mst-ytdl** (YouTube/YouTube Music downloader, FastAPI + Huey + Redis + yt-dlp, with a "personal" and a "server" mode) and **MCP-HUB** (LLM agent platform: FastAPI + LangChain + MCP servers + Huey + ChromaDB). WMS and mst-ytdl are the reference implementation of the layout; MCP-HUB is an older, flatter variant. The Flask repos in Part I (scheduler, web panel) follow the same principles with a simpler layout.

**When an AI builds or extends a backend for me, it must reproduce this structure and these habits, not invent a new one.** Section 0 still applies first: read the project's `AGENTS.md`/`README.md`, then extend what is there.

## 20. Default stack

- Python 3.14 (pinned in `.python-version` and `pyproject.toml`; check before bumping; older repos use 3.13), **uv** for environments and lockfile (`uv sync --frozen`), `pyproject.toml` only (no `requirements.txt`).
- **FastAPI** for APIs (or Flask for small server-rendered apps, Django when I ask; section 17), **pydantic v2 + pydantic-settings** for models and config, **Huey (Redis-backed)** for background work, **Redis** (or Valkey) for ephemeral state, queues, counters, locks and runtime settings, **MongoDB** or SQLite/Postgres for durable data (Redis is not the system of record unless the data is genuinely ephemeral).
- Docker Compose for everything; the same image runs `app` (uvicorn) and `huey` (consumer) with a different command.
- Front end: Jinja2 templates or a plain `web/` folder served by the app (see THEME.md).
- Logging with `colorlog`/JSON through one logger module; tests with pytest.

## 21. Layered architecture (the core rule)

Dependencies point **only downward**:

```
api/ (FastAPI)  ->  tasks/ (Huey)  ->  services/  ->  configs/  ->  modules/
                        models/ (pure data, usable by every layer above it)
```

| Layer | Directory | Belongs here | Does NOT belong here |
|---|---|---|---|
| Settings | `configs/config.py` | one `BaseSettings` class per domain, an aggregate `Settings`, cached `get_settings()` | clients, I/O |
| Clients | `configs/clients.py` | `get_*()` singletons (redis, HTTP/third-party clients, ffmpeg path) | business logic, raw env reads |
| Re-exports | `configs/__init__.py` | the public surface (`from configs import get_settings, get_redis`) | new classes |
| Generic helpers | `modules/` | project-agnostic helpers: logger, time helpers, URL/filename safety, redis (de)serialisation, third-party SDK wrappers | anything that needs settings, models or app rules |
| Models | `models/` | pydantic requests/records/views, **enums**, pure derivations | redis, HTTP, settings, I/O |
| Services | `services/` | all business logic, state machines, multi-store flows, module-level singletons | Huey decorators; importing `tasks` or `api` (cycles) |
| Tasks | `tasks/` | **thin** Huey tasks, the Huey instance, dispatcher registration | domain logic: delegate to services |
| API | `api/` | routers, request/response schemas, dependencies, error mapping, static/UI mounting | logic: call services |
| UI | `web/` or `templates/` + `static/` | pages, CSS, JS | business rules |
| Tests | `tests/` | pytest mirroring the layers | n/a |

Rules that make it work:
- **Configs never import models; models never import redis/HTTP/settings; services never import tasks or api; modules never import anything project-specific.** Enums live in `models/enums.py`, never in `configs/`.
- **Re-export through `__init__.py`** (with `__all__`): call sites write `from models import TaskStatus`, `from services import otp_service`, never `from models.tasks import ...`.
- **Dispatcher seam** when a service must enqueue work but may not import `tasks`: `services/dispatch.py` defines a `Dispatcher` protocol with `set_dispatcher/get_dispatcher`; `tasks/tasks.py` registers the real `HueyDispatcher` on import; tests register a `FakeDispatcher`; `api/main.py` imports `tasks` so registration always happens.
- **Import-safe modules:** importing a module never opens a network connection (clients are lazy), so tools, tests and the Huey consumer can import everything safely.
- Flat variant (MCP-HUB): `app.py` + `modules/` (agent, factories, embedder, tools) + `mcps/` (one FastMCP server per capability) + `tasks/`. Use the layered layout for new projects; keep the flat one only when extending MCP-HUB.

### Placement checklists (what to do when adding...)
- **A setting:** small class (or field) in `configs/config.py` with an `env_prefix` -> `.env.sample` -> AGENTS settings section -> README env table.
- **A client:** `@lru_cache` getter in `configs/clients.py` + re-export in `configs/__init__.py`. Never construct clients inline in modules, tasks or routes.
- **A service:** `services/<domain>.py`, a class with a module-level singleton (`otp_service = OTPService()`), re-export in `services/__init__.py`.
- **A model:** `models/<domain>.py` with a module docstring, re-export in `models/__init__.py`.
- **A task:** in `tasks/tasks.py`, thin, exported in `tasks/__init__.py` (the consumer imports `tasks.huey` through it).
- **An endpoint:** router in `api/routers/<domain>.py`, schema in `api/schemas.py`, logic in a service, row in the README API table.
- **A tool for an LLM agent (MCP-HUB):** function with `@tool("name")` in `modules/tools/<category>.py`, add to `get_vectorless_tools()`, update the system prompt that lists the tools, restart the app.

## 22. Configuration pattern

- Resolution order: real environment variables > `.env` > field defaults. The `.env` path is **absolute** (`ENV_FILE = BASE_DIR / ".env"`), never relative, so it works from Docker `WORKDIR`, uv scripts, workers and tests.
- **One `BaseSettings` per domain with its own `env_prefix`** (`RedisSettings`, `FastAPISettings` -> `API_*`, `DownloadSettings` -> `DL_*`, `TaskSettings` -> `TASK_*`, `ServerSettings` -> `SERVER_*`, `OTPSettings` -> `OTP_*`, `WASettings` -> `WAHA_*`), aggregated in one `Settings` class with typed fields, read through a cached `get_settings()`. Never build `Settings()` ad hoc.
- Name fields so `prefix + field` is unambiguous (`api_port` would become `API_API_PORT`; use `port`). Blank `KEY=` in `.env` counts as unset for optional fields.
- **Never name a prefix-less field after a POSIX variable** (`user`, `path`, `home`, `shell`, `pwd`, `tmpdir`, `lang`, `term`): the real environment wins over defaults and the value silently differs between host and container.
- Secrets (`*_PEPPER`, hashes, API keys) have no unsafe default in production: an empty value logs a loud warning and uses an insecure dev fallback only outside production.
- Distinguish the URL your app uses to reach a service from the URL that service uses for itself (`WAHA_API_URL` vs `WAHA_BASE_URL`); do not "fix" one to equal the other.
- **Runtime-adjustable settings** (parallel limit, speed cap, default folder, maintenance flag) live in Redis (`P:RUNTIME`, `P:CONFIG`), layered over `.env` defaults, clamped by hard ceilings, and applied to the cached `Settings` of every process by a small watcher (API lifespan and Huey `on_startup`). Only a whitelist of knobs (`section.field`) may be changed without a restart.
- Tests change settings with `monkeypatch.setattr(get_settings().download, "downloads_dir", path)`.
- Every new setting updates `.env.sample` (with a comment), the AGENTS settings section and the README env table in the same change.

## 23. Client singletons

- `get_*()` functions with `@functools.lru_cache`, **lazy** (a down Redis breaks the first call, not `import`), built from settings only.
- One shared synchronous Redis client with `decode_responses=True` and `health_check_interval=30`. Huey workers are sync; FastAPI endpoints that touch Redis are plain `def` (run in the threadpool); only genuinely async code (SSE generators) is `async` and offloads blocking calls with `run_in_threadpool`.
- Tests swap clients with an override hook (`set_redis_override(fakeredis...)` then `cache_clear()`).
- Cache wrapper utils per (prefix, ttl) (`get_redis_str(prefix, default_ttl)`): each constructor pings, so reuse them.
- Binary data (Huey's pickled results) needs a `decode_responses=False` client; do not mix.

## 24. `modules/`: generic helpers only

Reusable, project-agnostic building blocks that copy cleanly between projects:
- **`logger.py`**: one `get_logger(__name__)`; colourised console or JSON (`LOG_FORMAT`), a `SUCCESS` level, **redaction filter** for secrets (not a licence to log them), `trace_id`, rotating files in one directory (`LOG_DIR`: `<role>.log`, `<role>.errors.log` for WARNING+, `access.log`) per process role (`LOG_ROLE`), `attach_server_logs()` called from the API lifespan and the Huey `on_startup` hook, quiet filter for successful health-check access lines.
- `generics.py`: time helpers in the product timezone (IST), `now_iso()`, formatting. `redis_util.py`: string/hash/JSON toolkit (`RedisStringUtil`, `RedisHashUtil`: siblings, not parent/child; `set()` raises on an existing key unless `overwrite=True`). `passwords.py` (hashing helpers), `cookies_util.py`, SDK wrappers (`wa_util.py`, `ytdlp_util.py`) with retries and normalisation.
- Factories with env fallbacks for multi-provider things (MCP-HUB): a **registry dict** maps provider name -> class/module/env-var names; `create_llm()` and `create_embeddings()` read the provider from env, fall back to env vars for model and API key, and raise a clear `ValueError` when neither exists.

## 25. Models

- Pure pydantic: validation and derivations only; **no redis, requests or settings imports.**
- Domain enums in `models/enums.py` (`class X(str, Enum)`, always read `.value` explicitly).
- Request models and stored records are different classes (`OptionFields`/`DownloadRequest` vs `DownloadJob`/`DownloadItem`); views (`JobView.build(job, items)`, `SubscriptionView.of(sub)`) strip internals such as `owner`.
- **Cross-field defaults go in `@model_validator(mode="after")`**, never in field defaults (class-body defaults run once at class creation: `expiry: float = timestamp + ttl` becomes `0.0 + ttl`).
- Normalise on input (emails lower-cased, quality strings like `1080p`/`320k`), validate by format family, use `HttpUrl`/regex for URLs and emails.
- **Derive, do not store, what can be derived**: job status is computed from item statuses (`derive_job_status`); counts like `seen_count` are computed on read.
- Factories (`TaskStatus.finished(...)`, `WAHASendResult.from_waha(resp)`); use aliases for reserved words (`from_` with alias `"from"`, serialise with `by_alias=True`).
- Never persist plaintext secrets in a model: hashes only (`api_key_hash`, `password_hash`, `hashed_otp`).

## 26. Services

- Classes with a module-level singleton (`download_manager`, `otp_service`, `quota_service`, `user_service`, `cache_service`), re-exported from `services/__init__.py`. They hold the business rules: state machines, cooldowns, quotas, locks, cache policy, multi-key Redis flows.
- **Public methods that touch user data take `owner`** (or `user_id`); in a multi-tenant mode other owners' records raise `NotFoundError` (not Forbidden, so existence is not revealed); `owner=None` means unscoped (admin/system).
- **The only writer of a piece of state is one service** (`tracking.write_status` is the only writer of the task tracker; a direct `task_tracker.set` elsewhere is a violation). Reads go through the same module.
- Services never raise to the HTTP layer with framework exceptions; they raise `ServiceError` subclasses (section 27).
- Side-effect helpers that must not break the main flow (analytics counters, webhooks, cache writes) are **fire-and-forget and never raise**: wrap, log, continue.
- Background pollers (`poll_all`) never raise and are no-ops in maintenance mode; they use per-item locks with TTL as an optimisation and **atomic claims (`SADD`, `SET NX`) before doing the work**.
- Idempotent writes: retries re-run the same job id, so writers use `overwrite=True`; counters increment **only after success** (quota, usage), so a retry that finally succeeds counts once.

## 27. Error model

- `services/errors.py`: `ServiceError` base plus `NotFoundError` (404), `ConflictError` (409), `InvalidRequestError` (422), `UpstreamError` (502), `ForbiddenError` (403), `RateLimitedError` (429), `UnavailableError` (503), base = 400.
- Services raise them; **`create_app()` registers exception handlers that map them to JSON `{"detail": "..."}`** (one `_handler(status)` factory) plus handlers for `redis.exceptions.ConnectionError/TimeoutError` -> 503 "unavailable". Routers contain no try/except for expected errors.
- Expected outcomes inside tasks are **recorded, not raised** (failed/paused/cancelled/quota_blocked states), so the queue never retries by itself; unexpected errors are recorded in the tracker, then re-raised unchanged so Huey requeues.
- Friendly error text for end users (`friendly_error(exc)`): map third-party messages to short actions ("Sign in to confirm you're not a bot" -> "needs cookies"), never raw tracebacks.

## 28. Background tasks (Huey)

- **One `RedisHuey` instance per process role** in `tasks/tasks.py`, re-exported by `tasks/__init__.py`. If you move it, update both the compose `command:` and the re-export. Consumer: `huey_consumer tasks.huey -k thread -w N`.
- **Tasks are thin**: gate (quota/limits) -> do the one external action -> write status -> raise on failure. All logic lives in services.
- **Every task takes `user_id`/`owner` as its first parameter** and scopes keys with it (`HUEY_TASK_TRACKER:<user_id>:<job_id>`); the untracked dev utility is the explicit exception.
- Get the job id inside a task with `@huey.task(context=True)` and `task.id`; capture it at enqueue time from `result.task.id`. The id is stable across retries.
- **Retries:** either Huey (`retries=`, `retry_delay=` from `TaskSettings`) with the failure recorded then re-raised, or scheduled by the runner (`dispatcher.enqueue_item(..., delay=...)`) when the outcome is recorded rather than raised.
- **Stale-run protection:** every (re)queue gets a fresh `token`; a task whose token no longer matches exits as stale. Cross-process concurrency slots are `<item_id>:<run_id>` entries in a zset with a heartbeat key with TTL; dead holders are reclaimed.
- Periodic tasks (`@huey.periodic_task(crontab(...))`) for reconcile, polling and sweeps; the reconcile task also publishes a worker heartbeat (`P:WORKER:HEARTBEAT`) that `/api/health` reads. `on_startup` runs once per worker thread: guard it with an event.
- Testing: `TASK_IMMEDIATE=true`, fake Redis; run tasks with `.s(...).execute()`, **never call a task function directly** (a direct call enqueues to the real queue and a real consumer runs it).
- Huey facts to remember: results are pickled (use Huey APIs, not hand parsing); `huey.storage.peek_data()` returns the `EmptyData` **class** for unknown ids (compare with `is not EmptyData`); a task returns a `Result` wrapper when called.

## 29. API layer (FastAPI)

- **`create_app()` factory** in `api/main.py`: settings, `lifespan`, CORS, exception handlers, optional middleware, routers under `/api`, static mount, page routes. `app = create_app()` at the bottom; `import tasks` inside so the dispatcher registers.
- **`lifespan` startup**: attach logs, ensure directories, start the live-settings watcher, validate Redis, run `reconcile()` to heal stale records, log the mode; a failure logs an error but the process still starts (health reports degraded).
- `api/routers/<domain>.py` with an `APIRouter` per domain (`system`, `info`, `downloads`, `events`, `library`, `stream`, `cookies`, `admin`, `lyrics`, `subscriptions`, ...), all included with `prefix="/api"`; admin routes split into an open router (status/sign-in) and a `guarded` router behind a `superadmin` dependency.
- **`api/deps.py` holds request-scoped dependencies**: `Owner = Annotated[str | None, Depends(_owner)]`, `admin_only`, `superadmin`, `rate(bucket, limit)` (per-IP per-minute limit as a dependency), `client_ip(request)`, `attachment(filename)` (RFC 5987 `Content-Disposition`), visitor middleware (anonymous HttpOnly visitor cookie that scopes queues, bans, analytics).
- `api/schemas.py`: request/response schemas only for the HTTP boundary.
- Health: `GET /api/health` reports `ok` or `degraded` (Redis, worker heartbeat, ffmpeg/JS runtime, disk) and is polled by the UI and containers; successful health access lines are filtered from logs.
- Live updates: SSE endpoint with a polling fallback; the generator is async and offloads blocking reads; snapshots carry only unfinished jobs (finished ones are fetched on demand).
- Static files served with `Cache-Control: no-cache` (ETag revalidation) so edits show immediately; HTML shell routes return the same file for client-routed paths.
- Endpoints that block (Redis, files) are plain `def`; never run blocking code on the event loop.
- Content from users is never trusted as a path: `safe_path` rejects anything escaping the root (and in server mode any dot segment); downloads use hard-coded server-side folders.

## 30. Redis state patterns

- **Key names:** `PREFIX:ENTITY:<id>` with a configurable global prefix (`P:JOB:<id>`, `P:ITEM:<id>`, `P:OWNER_JOBS:<owner>`, `QUOTA:DAILY:<user>`, `OTP:<user>:<cc><phone>`, `USER:<id>`). Put the window/kind **first** so a `SCAN` pattern selects what you want. UPPER_SNAKE segments. **No PII or secrets in key names**: index by `sha256(email)` / `sha256(api_key)`.
- **Records:** a hash with **one JSON value per field**, so workers can patch `percent`/`speed` without racing the API; single JSON string for small TTL'd records (OTP, cache entries).
- **Transitions:** change status only through an optimistic `WATCH/MULTI` helper (`transition_item(id, allowed_from, updates, expect_token=)`); never read-modify-write.
- **Indexes:** zsets by created time (`P:JOBS`, `P:OWNER_JOBS:<o>`), lists for ordered children, sets for "seen" ids; delete the indexes together with the record (including when the plaintext key is unknown: keep the hash).
- **TTL as lazy reset:** quota/usage records expire at the window end (+ a small buffer), `window_end` in the record is the authority; every rewrite re-claims the **remaining** TTL (floor 1 s), never the store's default, so a dying record is not resurrected.
- **`SCAN`/`KEYS` never on request paths**, only in admin/maintenance jobs; real querying needs a database.
- A progress write after a delete must not resurrect the record: patch helpers check existence and undo.
- Counters/analytics: fire-and-forget Redis counters (`P:STAT:D:<day>`, HyperLogLog for visitors, capped lists for recent failures).
- Locks: `SET NX` with TTL; claim before work, release on refusal.
- Reconcile on startup and periodically: heal stale `downloading` items, expired slots, orphan directories.

## 31. Security patterns used across these repos

- Passwords: bcrypt (human strings) or scrypt with `:` separators in the env var (Docker Compose may interpolate `$`). API keys: random, prefixed (`wms_...`), **shown once**, stored as sha256 only; the asymmetry is intentional (a fast hash for high-entropy keys on the hot path, a slow hash for passwords). Rotation kills the old key instantly through the stored hash.
- OTP: HMAC-SHA256 with a **pepper from settings** (a key name is not a secret), attempt counting and lockout, expiry, one active code per (user, subject), **persist the record only after the send succeeded**, compare with `hmac.compare_digest`, never log the code.
- Webhooks in: HMAC verification (`X-Webhook-Hmac`, constant-time). Webhooks out: one POST per finish (dedupe key = status + latest `finished_at`, `SET NX`), daemon thread, 10 s timeout, never raises.
- Admin: username + scrypt hash from `.env`, session token in Redis (`P:ADMIN:<token>`), lockout counters per IP, IP bans, per-IP minute rate limits as dependencies.
- Multi-tenant modes: every server branch behind one switch (`get_settings().server.mode` / `access_service.server_mode`); **personal-mode behaviour must never change because of server-mode code.** Visitors only ever see their own records; files for visitors live under a per-job folder and expire; account views never fall back to the owner's credentials.
- Never build a feature that makes the server a credential collector (no "type your Google password here" browser); use pairing codes plus an extension/OAuth with the operator's own client.
- Cookie jars and similar: validate format, keep only needed domains, atomic write with 0600, expose status (counts/flags), **never values**.
- Sandboxing: file tools are restricted to a data directory (`DATASTORE_DIR`), library paths go through `safe_path`.

## 32. Docker and Compose conventions

- One image per project (`image: <name>`), services `redis`/`valkey`, `huey`, `app` (+ optional external services such as WAHA, MCP servers) built from the same Dockerfile. `uv sync --frozen --no-dev --no-install-project` with a cache mount; the venv lives in the image at `/app/.venv` and **is never hidden by mounting the repo root over `/app`**; `PATH` includes the venv; run `uvicorn`/`huey_consumer` directly, not `uv run` (it would re-sync dev deps at start).
- Dev loop: source folders mounted read-only (`./api:/app/api:ro`, `./configs`, `./models`, `./modules`, `./services`, `./tasks`, `./web`, `main.py`); **code change -> `docker compose restart app huey`; `.env` change -> `docker compose up -d`; only dependency/Dockerfile changes need `--build`.** Mount order matters (a single-file mount must come after the directory it lands in).
- `env_file: [.env]` plus explicit `environment:` overrides for container-internal values (`REDIS_URL=redis://redis:6379/0`, `API_HOST=0.0.0.0`, `PYTHONPATH=/app`, `LOG_ROLE=api|worker`).
- Healthchecks on every service (redis `ping`, app `/api/health` or `/ping`); `depends_on: condition: service_healthy`; escape `$$VAR` in healthcheck commands; `restart: unless-stopped`; `ulimits: nofile` raised for download workers; `init: true`; timezone set (`TZ=Asia/Kolkata`) where the product needs it.
- Shared config with a YAML anchor (`x-common: &common`) when several services share build, env, volumes and network (MCP-HUB); a shared `caddy` network for services behind the reverse proxy.
- Persistent volumes for Redis (`appendonly yes`), downloads, logs and cookies; `.dockerignore` excludes `.venv`, `.git`, `.idea`, runtime dirs, sensitive session data and secrets, and stays in sync with new runtime dirs.
- Runtime dependencies that the library vendors but cannot ship (ffmpeg, a supported Node runtime) are installed/copied in the Dockerfile and checked by `/api/health`.
- Windows/WSL caution: do not run `uv` from WSL in a checkout whose `.venv` is a Windows venv (it rebuilds the venv and deletes packages); run it from the OS that created it. Docker commands go through WSL Docker.

## 33. Testing and quality gates

- `pytest` with `testpaths = ["tests"]`, `pythonpath = ["."]`, a `live` marker deselected by default (`addopts = "-ra -m 'not live'"`); tests mirror the layers (`tests/test_api.py`, `test_downloader.py`, `test_config.py`, ...).
- `conftest.py` pins the environment: `TASK_IMMEDIATE=true`, `SERVER_MODE=false` (a developer `.env` must not leak into tests), `LOG_TO_FILE=false`, a **fresh fake Redis per test** (`fakeredis`), the fake dispatcher, and a scripted fake of the third-party SDK (`FakeYDL`, which also fails on use-after-close).
- `ruff` is the linter: `line-length = 120`, `select = ["E","F","W","I","B","UP"]`, documented ignores, `known-first-party = ["api","configs","models","modules","services","tasks","tests"]`. Run `uv run ruff check .` and `uv run pytest` before every commit.
- Verify "I fixed it" with: grep the whole repo for old names, restart the relevant container, update the docs; for UI modules, `node --check` is not enough: **grep for removed function names and exercise the flow in a browser** (ES modules fail only when the call runs).
- Test failures that a pure unit test cannot see (CDN quirks, real YouTube) go in `-m live` tests.

## 34. Documentation discipline (non-negotiable)

- **`AGENTS.md` is the source of truth for architecture, layering and hard rules; `README.md` is for users and operators; `.env.sample` documents every variable.** If code and AGENTS.md disagree, fix one before continuing.
- **Rule 0.1: update docs side by side with code in the same change.** Mapping: setting -> AGENTS settings section + README env table + `.env.sample`; client -> clients section + `configs/clients.py` docstring; service -> services table + `services/__init__.py`; model -> models section; task -> tasks section; endpoint -> README API table; container/volume/build -> compose, Dockerfile, Docker section; new gotcha -> **Learned pitfalls with the reason**.
- AGENTS.md sections used everywhere: what this is, layered architecture and placement rules, config system, clients, services table (file, singleton, responsibility, keys), models, tasks/conventions, run/containers/tests, UI modules, modes, **numbered learned pitfalls**, roadmap/current phase, "things to confirm before I fixed it".
- Pitfalls are numbered, specific and carry the cause ("`task_data` is truthy for unknown ids because `EmptyData` is a class"), so the next agent does not repeat them.
- Never commit secrets; `.env`, cookies, sessions and downloads are gitignored.

## 35. Code style

- Google-style docstrings (Args/Returns/Raises), `from __future__ import annotations`, `lower_snake_case`, type hints everywhere, a **module docstring at the top of every file** that states its purpose, rules and usage.
- Small named constants instead of magic numbers; defaults come from settings, not literals scattered in code.
- Comments explain **why** (a verified CDN quirk, a Redis race) and carry the date or evidence when it was learned from a bug; no commented-out code.
- No stdlib-shadowing or junk packages (`python-redis`, `logging`, `uuid` from PyPI).
- Prefer explicit over clever; one responsibility per function; tables and checklists in docs beat prose.

## 36. Agent/LLM platform patterns (MCP-HUB)

- **Capability servers:** one **FastMCP** server per capability (`mcps/mcp_sql.py`, `mcp_downloader.py`, `mcp_fs.py`), each with a `/health` custom route, its own port and compose service, registered in one `MCP_TOOLS` dict (`url` + `transport: streamable-http`, or `command` + `args` + `env` for stdio).
- **LangChain tools** live in `modules/tools/<category>.py` and are re-exported/assembled by `get_*_tools()`; tools return structured dicts (`{"ok": bool, ...}` or `{"success": true, "id": job_id}`); long work is queued through Huey and returns a **job id** immediately plus a status tool.
- **Agent orchestrator class** (`MCPAgentModule`) initialised in the FastAPI `lifespan` (`await agent.init()`), loads MCP tools + local tools + LLM + system prompt + trimmed chat history; one `invoke_agent()` entry point.
- **Provider registries** (LLM and embeddings): registry dict + factory + env fallbacks (section 24).
- **System prompts are code** (`modules/system_prompts/*.py`): they list every tool, the critical rules (always call the datetime tool before scheduling; share job ids; check a table exists before using it; embed then query), and examples. **Adding or changing a tool means updating the prompt in the same change.**
- Safety: file tools sandboxed to `DATASTORE_DIR`; destructive tools (`flush_database`) are described with a warning; prefer structured tools over raw SQL; chat history capped (30 messages) and cleared on request/shutdown.
- Health/debug guide per failure class (agent not responding, tool failing, SQLite errors, background task never completes, file errors, embedding errors) is part of AGENTS.md.

## 37. New project skeleton (copy this)

```
project/
  AGENTS.md  README.md  .env.sample  .gitignore  .dockerignore  .python-version
  pyproject.toml  uv.lock  Dockerfile  compose.yml  main.py          # main.py: `worker | api | dev` subcommands
  configs/    __init__.py  config.py  clients.py                     # settings + client singletons
  modules/    __init__.py  logger.py  generics.py  redis_util.py     # generic helpers only
  models/     __init__.py  enums.py  <domain>.py                     # pydantic, pure data
  services/   __init__.py  errors.py  dispatch.py  <domain>.py       # business logic, singletons
  tasks/      __init__.py  tasks.py                                  # Huey instance + thin tasks
  api/        __init__.py  main.py  deps.py  schemas.py  routers/    # FastAPI
  web/        index.html  static/{css,js}                            # or templates/ + static/ (Jinja, see THEME.md)
  tests/      conftest.py  fakes.py  test_*.py
  logs/  downloads/  cookies/                                        # runtime dirs, gitignored, in .dockerignore
```

Bootstrap checklist for a new project:
1. Read `THEME.md` (front end) and this file; create the skeleton and `AGENTS.md` (sections as in 34) **before** writing features.
2. `configs`: settings per domain with prefixes, aggregate, `get_settings()`, `.env.sample`.
3. `modules/logger.py`, `configs/clients.py` (lazy redis/DB), `services/errors.py`, error handlers in `create_app()`.
4. `lifespan` with startup validation and reconcile; `/api/health`.
5. Models and enums, then services, then thin tasks, then routers.
6. Compose with redis, app, huey (healthchecks, volumes, env override); `.dockerignore`.
7. Tests: conftest pins env, fake redis, fake dispatcher; ruff config; `uv run pytest` green.
8. Part I checklist (sections 4 to 15, 18) applied: auth, validation, rate limits, headers, timeouts, secrets.
9. README: features, quickstart, env table, API table, layout, development loop, roadmap, security notes.

## 38. Structure conformance checklist (for reviews of my own projects)

- [ ] Layers and import direction respected (no `services` -> `tasks`/`api`, no `configs` -> `models`, no logic in `tasks`/`api`)?
- [ ] Settings per domain with prefixes, absolute `.env`, aggregate, `get_settings()`, `.env.sample` and README table updated?
- [ ] Clients are lazy `lru_cache` singletons; none built ad hoc; test override exists?
- [ ] Models pure; enums in `models/enums.py`; everything re-exported through `__init__.py` with `__all__`?
- [ ] Services are class + singleton; expected failures raise `ServiceError` subclasses mapped in `create_app()`?
- [ ] Tasks thin, `owner/user_id` first, state recorded, retries deliberate, no direct task calls in tests?
- [ ] Redis keys namespaced, window/kind first, no PII in key names, no `SCAN` on request paths, transitions via WATCH/MULTI?
- [ ] Multi-tenant scoping (`owner`) on every read/write; not-found instead of forbidden for foreign records?
- [ ] AGENTS.md and README updated in the same change; new gotcha added to Learned pitfalls?
- [ ] Docker: venv not shadowed, healthchecks, env override for container hosts, restart/`--build` rules documented?
- [ ] ruff + pytest green; live tests separated; `conftest` pins mode/env?

## 39. Learned pitfalls (generic, from the three repos)

1. Relative `env_file` breaks when the working directory differs: use an absolute path.
2. Generic env names (`API_KEY`, `HOST`, `DEBUG`, `PORT`) miss when a class uses `env_prefix`; doubled prefixes (`API_API_PORT`) come from naming the field `api_port`.
3. Never name a prefix-less settings field after a POSIX env var (`USER`, `PATH`, `HOME`...): the real environment overrides your default and the value differs between host and container.
4. Pydantic class-body defaults are evaluated once: use `model_validator(mode="after")` for cross-field defaults.
5. `decode_responses=True` crashes on binary data (Huey pickles); use Huey APIs or a raw client.
6. Calling a Huey task function enqueues it to the real queue; use `.s(...).execute()` in tests.
7. `huey.storage.peek_data()` returns the `EmptyData` class for unknown ids (truthy): compare identity.
8. Count a quota/usage **after** success; persist an OTP **after** the send succeeded; never let a post-success bookkeeping error trigger a re-send (log, do not re-raise).
9. A stale task must not free a newer run's slot: key slots by run, not item.
10. A progress/update write after a delete must not resurrect the record.
11. Never use a context-managed client after its `with` block ends (a closed session silently reopens and leaks sockets until "Too many open files"); keep every call inside the block and add a test double that fails on use-after-close.
12. Docker: `$$VAR` escapes in healthchecks; mount order matters for file-over-directory; never mount the repo over the image's venv; raise `nofile` for socket-heavy workers.
13. Keep password hashes free of `$` when they live in `.env` read by Compose (use `:` separators).
14. `Content-Disposition` with user-named files must be RFC 5987-encoded or non-Latin names crash.
15. Server-side files for multi-tenant jobs must be per job; never let two visitors write the same path.
16. A removed function name only fails when called (ES modules, dynamic Python): grep for the old name and run the flow before committing.
17. Heavy per-request work in a hot path (bcrypt on every API call) is a bug: use a fast hash for high-entropy keys, a slow one for passwords.
18. When a third-party tool needs a runtime the base image lacks or ships unsupported (Node for yt-dlp), install the supported one in the Dockerfile and make health report it.
19. Mirror-image pairs (`RedisStringUtil` / `RedisHashUtil`) are siblings: static helpers on one do not exist on the other; check before calling.
20. Hidden/background browser tabs pause animations and `requestAnimationFrame`: test UI timing in a visible tab.

---

# Part III. My reusable library, infrastructure templates, logging, debugging and production

## 40. Do not reinvent: where my reusable code lives (check here first, always)

Before writing any helper, client, wrapper, compose file or infra config, **look in these places in this order, and reuse instead of rewriting**:

1. **The project itself** (`modules/`, `services/`, `configs/`): it may already have it (section 0).
2. **My newest projects** (`mst-ytdl`, `wms`): they hold the most recent evolutions of shared modules. Check `git log -1` of the file; the newest copy wins.
3. **`python-playground`**, https://github.com/dhimanparas20/python-playground (local: `D:\0Coding\python-playground`): my master library of production-quality modules, each with its own README. **`git pull` it first**, then copy the module and its README into the project's `modules/`.
4. **`Compose-Files`**, https://github.com/dhimanparas20/Compose-Files: hardened Docker Compose files for infrastructure (Redis, Mongo, Qdrant, MQTT explorer, ...). Clone or pull it, copy the compose file you need, replace the placeholder secrets.
5. Only then a well-known PyPI/npm package; write new code last. New code that is generally useful goes back into `python-playground` (see 40.3).

### 40.1 How to reuse a module
- Copy the module (folder or file) and its README into the project's `modules/`; keep the public API unchanged so the README stays true. Imports follow the house layout (`from modules.logger import get_logger`).
- Modules are **generic and import nothing project-specific** (section 21). Wire them in `configs/clients.py` as lazy `lru_cache` getters (section 23), never as ad-hoc global instances; read their env vars through `configs/config.py` settings classes when the project uses pydantic-settings.
- Put the origin in the module docstring ("copied from python-playground `<path>`, commit/date") so the next agent knows where updates come from.
- Add the dependencies the module needs to `pyproject.toml` (`uv add ...`), and its env vars to `.env.sample`, the README table and AGENTS.md.
- Mind the copies: `modules/Redis/redis_core_util.py` in the playground is the same file as `modules/redis_util.py` in `wms`; `mst-ytdl` has a slim 67-line `redis_util.py` (JSON (de)serialisation only) and the newest `logger.py` (role-based log files). Prefer the newest, and read the module README, not just the code.

### 40.2 The module catalogue (python-playground)

| Module (path in the playground) | Use it for | Main API / notes |
|---|---|---|
| `modules/logger/logger.py` (+ README) | **All logging in every project** | `get_logger(__name__, show_time=, json_output=, log_file=, max_bytes=, backup_count=, trace_id=, context=, redact_sensitive=)`; extra `SUCCESS` level (25); JSON lines or colourised text (`LOG_FORMAT`, `LOG_LEVEL`); rotating file handler (`"10MB"`, 5 backups); automatic redaction of passwords/tokens/Bearer/card numbers; `trace_id` correlation; static `context` tags; worker id (`UVICORN_WORKER` or PID); idempotent. The newest variant (mst-ytdl) adds role log files (`<role>.log`, `<role>.errors.log`, `access.log`), `attach_server_logs()` and a quiet health-access filter |
| `modules/Redis/redis_core_util.py` | Redis records and keys | `RedisHashUtil` (hash records, CRUD, bulk ops, TTL, secondary indexes, SCAN search, distributed locks, JSON/CSV import/export, async, secure hashing statics: bcrypt/HMAC/sha256, `generate_uuid7`, secure random tokens, `generate_random_number`) and `RedisStringUtil` (string KV, `with_ttl`, memoize decorator, pattern delete); `validate_redis_connection(url)` for startup checks |
| `modules/Redis/redis_cache.py` | Caching layer | `RedisCache`: L1 in-process cache, **circuit breaker**, cache-aside `get_or_set`, atomic claims (`set_if_not_exists`), bulk ops, namespaces, `invalidate*`, metrics. Use it instead of hand-rolled caches |
| `modules/MongoDB/mongo_util.py` | MongoDB access | `MongoUtil` with the same method names as `RedisHashUtil` (create/read/update/delete, bulk, TTL, indexes, search, increment, get_or_create, JSON/CSV import/export, dedup, secure hashing, db/collection admin) |
| `modules/s3/s3_util.py` | Object storage | `S3Util`: upload/download/delete(+batch)/list/exists/metadata/get text/json/url; compatibility wrappers (`upload_to_s3`, `delete_from_s3`, ...) |
| `modules/qdrant/qdrant_util.py` | Vector search | `QdrantUtil` (collections, upsert/store/add_texts, search, scroll, filters, bulk ops, ingest), `DocumentUtil` (load/split/embed PDF, MD, HTML, CSV, TXT, URLs), `get_embeddings(provider)` |
| `modules/llm_utils/llm_utils.py` | Any LLM call or agent | `PROVIDERS` registry (openai, anthropic, google, groq, openrouter, vercel AI gateway, opencode, opencode-go, custom), `create_llm(...)`, `get_agent(...)`, `collect_tools(files=, mcp=)`, `run_invoke`, `run_stream`, `estimate_cost`, `extract_usage`; env fallbacks, blank values never wipe a real key |
| `modules/emqx/EMXQ_MQTT.py` | EMQX broker REST API | `EMQXClient`: status/nodes, users, clients (ban), subscriptions, topics, publish, API keys, listeners, rules, bridges, alerts, authenticators. **A hardened, serverless-safe subset exists in `Room_Automation_SERVERLESS_WEB/modules/EMXQ_MQTT.py` (URL-encoded ids, per-call retries, short timeouts, 404-on-delete = ok): prefer its request/retry logic and back-port it to the playground** |
| `modules/rabbitmq/RabbitMQQueue_play.py` | RabbitMQ | `RabbitMQQueue`: produce/produce_batch/consume/get/purge/bind, auto-reconnect, context manager |
| `modules/waha/wa_util.py` | WhatsApp via WAHA | `WhatsAppUtil` (sessions, QR, send text/media, phone to chat-id normalisation, retries), `WAHAWebhook` (HMAC-SHA512 verify, events enum, config builder), pydantic models |
| `modules/datetime_parser/datetime_parser.py` | Dates and time zones | `convert_datetime`, `resolve_timezone`, 100+ timezone aliases (IST default), `timestamp_to_string`, `string_to_timestamp`, `format_iso`; plus the small IST helpers in `modules/generics.py` of wms |
| `modules/function_timer/function_timer_decorator.py` | Profiling | `@timeit`, `@timeit_stats(threshold=, unit=)` |
| `modules/requests/req_maker2.py` | Outbound HTTP | `request_sync` / `request_async`: shared pooled `httpx` client, `tenacity` retries (3 attempts, exponential backoff) on 5xx and timeouts only, never on 4xx, timeouts, `raise_for_status`, structured logs |
| `encrypt_and_decrypt_data.py` | Passwords and encryption | `hash_password`/`validate_password` (bcrypt), Fernet symmetric encryption |
| `ssh_key_gen.py` | Ops | Ed25519 key pairs, append to `authorized_keys` |
| `faker_fake_data.py` | Test data | `make_fake_people(n)` DataFrame, CSV/JSON export |
| `multiprocessing_and_multiprocessing/` | Concurrency guide | threading vs multiprocessing vs asyncio, CPU-bound and I/O-bound benchmarks, parallel downloads |
| IPython startup (`wms/modules/ipython_startup.py`) | Debug shell | redis client `r`, autoreload, `cls` injected into an IPython profile mounted into the container |

Playground setup for experiments: `uv sync`, then `uv run ipython` and import any module (`from modules.logger import get_logger`).

### 40.3 Keeping the library current
- If I improve or fix a generic module inside a project (for example the hardened EMQX client, the role-based logger), **tell me and offer to back-port it** to `python-playground` (README updated, API kept compatible, commit message in plain words). Do not let copies drift silently.
- When a project's module is older than the playground's, update it from the playground (after reading the diff).
- New generic helper written for a project that others could reuse: put it in `modules/` first, then propose adding it to the playground with a README (the playground's pattern: one folder per module, `__init__.py`, `<NAME>_README.md`, usage examples, production notes, env var table).

## 41. Infrastructure templates (Compose-Files)

Repo `Compose-Files` (https://github.com/dhimanparas20/Compose-Files): ready, hardened compose files. Pull it and copy; **replace every placeholder secret** (the files carry dummy values such as `your_super_strong_production_password_here`; real secrets live in `.env`/secrets and never in git or docs).

| File | Gives you | Notes baked in |
|---|---|---|
| `redis-compose.yml` | Redis 7.4 + RedisInsight | `requirepass`, AOF `everysec`, `no-appendfsync-on-rewrite`, AOF rewrite 100%/64mb, `maxmemory 2gb` + `volatile-lru`, RDB `save` points, `sysctls net.core.somaxconn=511`, RedisInsight bound to `127.0.0.1` with an encryption key and its own volume |
| `redis-stack-compose.yml` | Redis Stack (JSON, Search) + UI | `REDIS_ARGS` with password + AOF, port 8001 UI (bind to localhost on public servers), connection string in a comment |
| `redis-qdrant-compose.yml` | Redis Stack + Qdrant together | loaded modules (`redisearch`, `rejson`), `maxmemory` with `noeviction`, `stop-writes-on-bgsave-error`, CPU/memory limits and reservations (memory limit = maxmemory + buffer for background saves), healthcheck that authenticates, `no-new-privileges`, Qdrant API key |
| `qdrant-compose.yml` | Qdrant (pinned version) | API key, static content off, `on_disk_payload`, snapshots path, `nofile` and `memlock` ulimits, log level |
| `mongo-compose.yml` | MongoDB 7 (pinned jammy tag) | `--auth`, root user, `127.0.0.1` binding, `wiredTigerCacheSizeGB`, memory limit/reservation, data + config volumes, connection string (with `authSource=admin`) in a comment |
| `mqtt-explorer-compose.yml` | MQTT Explorer UI | bound to localhost (access via SSH tunnel/reverse proxy), `TZ=Asia/Kolkata`, volume so saved brokers survive restarts |
| playground `composefiles/waha-compose.yml` | WAHA (WhatsApp HTTP API) | `json-file` log driver (100m x 10), sessions and media bind mounts, `env_file` with the API key and dashboard credentials; sessions are sensitive and gitignored |

### 41.1 Rules that every compose file I write follows (extracted from these templates)
- **Pin image versions** (`redis:7.4-alpine`, `mongo:7.0-jammy`, `qdrant/qdrant:v1.x`); avoid `latest` in production.
- **Bind admin UIs and databases to `127.0.0.1`** unless they must be public; reach them via SSH tunnel or the reverse proxy (Caddy). Never expose an unauthenticated UI.
- **Authentication always on**: `requirepass`, `--auth`, API keys, UI encryption keys; secrets come from `.env`/`env_file`, never hard-coded.
- **Named volumes for every stateful service**, including the admin UIs (so saved connection profiles survive).
- **Persistence and memory limits set deliberately**: Redis AOF + RDB, `maxmemory` + an eviction policy that fits the use (`volatile-lru` for caches, `noeviction` for queues/state), container memory limit above `maxmemory`; Mongo cache size; resource `limits` and `reservations`.
- `restart: always` or `unless-stopped`, healthchecks that authenticate, `depends_on` with `condition: service_healthy`.
- `ulimits.nofile` raised for socket-heavy services; `sysctls` for Redis backlog; `security_opt: no-new-privileges`; `TZ` where timestamps matter.
- Log rotation at the container level (`logging: driver: json-file, options: {max-size: 100m, max-file: 10}`) in addition to the app's own rotating files.
- Comment the connection string format at the top of the file; document ports and what to change before production.
- Application compose files: section 32 (one image, `app` + `huey` + redis, read-only source mounts in dev, env overrides for container hosts, shared `x-common` anchor).

### 41.2 Reverse proxy and domains
Public traffic goes through **Caddy** (repo `CI-CD-template`): one site block per domain (`{$DOMAIN_VAR} { import common; ... }`), a shared `common` snippet, static sites served from a mounted folder (`root * /srv/<site>`, `file_server`, optional cache), apps reverse-proxied by container name on a shared Docker network. TLS is automatic; backends never terminate TLS. Domain names come from env vars, never hard-coded.

## 42. Logging rules (every project)

- **Use the one logger module** (`modules/logger.py` from the playground, newest variant). `logger = get_logger(__name__)` at the top of every module; **no `print()`, no ad-hoc `logging.basicConfig`**.
- Format: **JSON in production** (`LOG_FORMAT=json`), colourised text in development (`LOG_FORMAT=text`); level from `LOG_LEVEL` (`INFO` in production, `DEBUG` only while debugging).
- Levels: `DEBUG` tracing and timing, `INFO` system events and requests worth knowing, `SUCCESS` completed operations (login, send, delivery), `WARNING` rejected input, failed logins, degraded dependencies, `ERROR` dependency or logic failure that was handled, `CRITICAL` the service cannot work.
- Every record carries logger name, module/function/line, worker id and a **`trace_id`**; pass a request/job id as `trace_id` or `context` so a flow can be followed across the API and the worker. Static `context` (service, env, version) on long-lived loggers.
- **Never log secrets**: redaction is on by default and is a safety net, not permission. Do not log OTPs, passwords, hashes, tokens, cookies, whole documents, or personal data beyond ids.
- Files: one `LOG_DIR` (`logs/`) with `<role>.log`, `<role>.errors.log` (WARNING and above) and `access.log`; **rotating** (10 MB x 5 by default); rotation is per process so roles never share a file; never log to paths outside `LOG_DIR`; mount `./logs` in compose. Tests set `LOG_TO_FILE=false`.
- Uvicorn/Huey reset their own handlers: call `attach_server_logs()` from the API `lifespan` and the Huey `on_startup` hook; filter successful health-check access lines (`quiet_health_access()`).
- Task/progress logging is plain lines (no tqdm: no TTY in `docker logs`, parallel threads would interleave); each line carries a short id (`item_id[:6]`).
- Log **why** and **what** (ids, counts, durations), not full payloads; errors include the exception type and message, and `exc_info` for unexpected ones.
- Container logs: `docker compose logs -f <service>`; files in `./logs`; JSON lines are grep/`jq`-friendly.

## 43. Debugging playbook

1. **Reproduce first**, on throwaway infrastructure (section 16), never on production devices or data.
2. **Read the logs of the right process** (api, worker, redis): `docker compose logs -f app`, `docker compose logs -f huey`, `logs/<role>.errors.log`. Raise `LOG_LEVEL=DEBUG` temporarily; follow one `trace_id`.
3. **Check health**: `/api/health` (or `/ping`) reports Redis, worker heartbeat, tool availability (ffmpeg, JS runtime), disk; `docker compose ps` for container state; `redis-cli ping` (with the password) from inside the container.
4. **Inspect state**: Redis keys by prefix (`SCAN P:*` offline, never in request paths), the task tracker record for a job id, the DB document (never print secrets), queue length (`huey.pending_count()`), scheduled items.
5. **Get a shell in the real environment**: `docker exec <container> bash`, then `ipython` (not `python`) with the mounted profile (redis client `r`, autoreload). Locally: `uv run ipython` and import the module under test.
6. **Isolate with the layers**: call the service directly (no HTTP), then the task with `.s(...).execute()` (never call a task function directly: it enqueues to the real queue), then the route with the test client and fakes.
7. **Time it**: `@timeit` / `@timeit_stats` from the playground; add counters (`P:STAT:*`) for production questions.
8. **Fix the root cause, not the symptom**; add the test that failed first; add a **Learned pitfall** entry (with the cause) to AGENTS.md; update README/`.env.sample` (section 34).
9. Typical culprits, in order: wrong env/host inside the container (`localhost` vs service name), config not loaded (relative `.env`), shadowed env var (`USER`), stale container code (restart `app huey`), Redis/Mongo down or auth failing, closed client reused, stale cache (clear and retry), clock/timezone, CDN/static cache, a removed function name that only fails when called.
10. Debug UI the same way: console errors, network tab, grep for removed helper names, test in a visible tab (hidden tabs pause animations and `requestAnimationFrame`).

## 44. Production environment rules

- **Config**: environment variables only (section 3); `FLASK_ENV`/`APP_ENV=prod`, `DEBUG` off, a strong `SECRET_KEY` (the app refuses to start without it in production), separate secrets per purpose, `.env.sample` complete. No `.env` in git (and rotate if it ever was).
- **Servers**: never the framework dev server. FastAPI: `uvicorn`/gunicorn with uvicorn workers; Flask: gunicorn (`-w 1 --threads N` when the process runs a scheduler); Huey consumer with `-k thread -w N`. One image, different commands.
- **Containers**: pinned images, healthchecks, restart policy, resource limits, `ulimits`, read-only source mounts only in dev (production bakes the code into the image), logs rotated, volumes for state, non-public ports bound to localhost, Caddy in front for TLS.
- **Data safety**: persistent volumes for Redis (AOF + RDB), Mongo and uploads; backups scheduled and restore-tested; secrets and sessions (`waha/sessions`, cookies) excluded from images (`.dockerignore`) and git; Redis/Mongo/Qdrant always authenticated and not exposed publicly (a public Redis endpoint is a critical risk before real traffic).
- **Observability**: JSON logs with rotation, `/api/health`, worker heartbeat, request/visitor counters, admin log tail, uptime monitor on `/ping` (public output minimal, details for admins).
- **Release routine**: run tests and lint, update docs in the same change, build, `docker compose up -d` (restart `app huey` for code-only changes with mounted source; `--build` only for dependency changes), check health and logs, smoke-test the changed flow, note anything the user must do (upload static files, set env vars, run a migration).
- **Static assets** behind a CDN follow section 15 (new filenames, upload first).
- **Security baseline** from Part I (sections 4 to 8, 18) applies unchanged in production; run the audit checklist before launch.
- **Capacity**: set worker/thread counts deliberately (`TASK_WORKERS`), cap per-user and system-wide usage (quota gates), bound queues and retries, and put hard ceilings on runtime-adjustable settings.

## 45. Pre-flight for any backend task (what an AI should do, in order)

1. Read the project's `AGENTS.md`, `README.md`, `.env.sample` (section 0); read `THEME.md` if there is a UI.
2. `git pull` `python-playground` and `Compose-Files` when the task needs a module or compose file; pick the newest copy (section 40).
3. Place new code in the right layer (sections 21 to 29); reuse existing modules; use the logger, settings, clients and error model already in the project.
4. Apply Part I (security, validation, rate limits, timeouts, process model) to what you write.
5. Containerise and configure for production (sections 32, 41, 44): pinned images, healthchecks, env, volumes, logs.
6. Test with fakes and throwaway infrastructure, add tests, run lint, look at real behaviour (section 16, 33, 43).
7. Update AGENTS.md, README, `.env.sample` and the Learned pitfalls in the same change; offer to back-port reusable modules to `python-playground`.
8. Report what changed, what was tested (with counts), what the user must do next.

---

## Appendix A. Findings catalogue (what was found and fixed in the MST repos)

Use it as examples of what an audit usually finds. Each line is a class of problem; the matching rule is in the section shown.

**Scheduler (Flask + APScheduler + MongoDB + MQTT, long-running container)**
- Scheduler started more than once (multiple processes/reloader) so jobs fired twice: single process + exclusive file lock, startup moved into an explicit function (sections 2, 9.2).
- MQTT client called `sys.exit()` on connection failure inside job threads: raise exceptions, return True/False (sections 2, 10, 11).
- Connections, threads and job loading at import time: moved to `start_background_services()` (section 2).
- Input not validated before writing (bad times, types, skip days, durations): validate first, normalise, then write; roll back if scheduling fails (section 5).
- Bad JSON produced 500s: safe JSON helper returns 400 (section 5).
- Replaying a finished timer raised a duplicate-key error (500) when another timer was running: partial unique index, 409 (sections 6, 10).
- Rate limit was per IP per day and locked users out of a page left open: per-user (signature-verified token) per-minute budget, trusted-proxy handling (section 7).
- JWT revocation lived in memory: persistent store with TTL (section 4.3).
- Bulk delete and clone existed twice with different rules: single implementation scoped to the caller's own records (section 12).
- Stale CDN JS after deploy: content-hash `?v=` (section 15).

**Web panel (Flask + MongoDB + EMQX, serverless)**
- Registration trusted a client `google_verified` flag; mass assignment in register/update/admin; users could claim foreign device tokens (sections 4.4, 5).
- `send_otp` could un-verify a verified account and re-registration overwrote its password while login ignored the verified flag: account takeover chain (section 4.5, 4.6).
- OTPs from `random`, logged, in plaintext, unlimited attempts, in the subject line, verification on GET link (section 4.5).
- Tokens and MQTT passwords from `random`; collision check by recursion (sections 4.5, 5).
- Page received the password hash, OTP and session fields (`USERDATA`); admin lists returned password hashes and plaintext broker passwords, unpaginated (sections 6, 12).
- In-memory rate limiter and JWT blacklist on serverless; IP taken from the proxy address (sections 7, 9.1).
- No limits on login, send code, recovery, reset; email enumeration differences (sections 4, 7).
- Public weather proxy using the server's API key; upstream errors returned; no timeout (sections 11, 12).
- `/ping` exposed broker URL, database name, Python version, error strings (section 12).
- Naive `datetime.now()` in JWTs (wrong on non-UTC machines) (section 4.3).
- Google OAuth: no `email_verified` check, userinfo fallback after ID-token failure, one redirect env for two callbacks, no nonce (section 4.4).
- Shared DB helper's collection switched per admin request (cross-request data leak) (sections 2, 6).
- Case-sensitive email lookups, no unique index (sections 4.2, 6).
- Broker/EMQX: path ids not encoded, long retries beyond the function time limit, create/validate failures only logged leaving half-created users, no cascade on delete (sections 9.1, 11).
- SMTP without timeout, one connection helper copied five times, `data[0]` crash on empty lists, unescaped HTML in emails, hard-coded dead domain (section 11.1).
- Import-time `os.system("clear")`, second Mongo client, blocking startup health check (section 2).
- Committed `.env` with live secrets (section 3).
- Logout by GET, no CSRF/Origin check, thin security headers, no CSP on user pages, no body-size limit (section 8).
- Features added with the hardening: per-device display settings, installable app support, template-served pages with a CSP nonce (see THEME.md).

When you find a new class of problem, add a line here and the matching rule above in the same commit so this file stays the single source of truth.
