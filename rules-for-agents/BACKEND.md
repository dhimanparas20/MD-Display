# Backend Rules, Audit Checklist and Hardening Guide (BACKEND.md)

General backend rulebook for **every codebase I build or review**, for any product, stack or client. Use it in two ways:

1. **Building a new backend**: follow sections 1 to 17 from the first commit so the known problems below never appear.
2. **Auditing an existing codebase**: walk the checklist in section 18, rank findings by severity, fix them, and test each fix (section 16).

It was distilled from real audits and fixes of a Flask + MongoDB + MQTT scheduler (long-running process) and a Flask + MongoDB + EMQX web panel (Vercel serverless). Examples use Python/Flask/Mongo, but every rule is stack-independent; section 17 adds Flask, FastAPI and Django notes. The sibling file `THEME.md` covers front-end design.

---

## 0. Read the project first (mandatory)

Never audit or change a backend blindly.

1. Read `AGENTS.md`, `README.md`, `.env.sample`, API docs and any `CLAUDE.md` in full. Learn what the product does, who uses it, the structure, entry point, how routes are registered, how config is loaded, data model, auth model, background jobs, external services and deployment target (long-running container vs serverless).
2. Read the code that matters before judging it: config loading, app factory/entry file, auth, every route file, the data-access layer, background/scheduler code, external clients (broker, SMTP, payment, APIs).
3. **Find the process model.** Long-running single process, multi-worker server, or serverless? Many rules (rate limits, revocation, locks, caches, scheduler) depend on it (section 9).
4. Run it locally against throwaway infrastructure (section 16) and look at real requests and responses before changing anything.
5. Project rules about behaviour, security and deployment win over defaults here; ask when something is unclear instead of guessing. Update the project's `AGENTS.md` / `README.md` in the same commit as the fix.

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
