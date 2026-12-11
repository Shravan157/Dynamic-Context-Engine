# SECURITY_RULES.md

Instructions for the coding agent. Read this fully before writing or changing any code in this repository. These rules override convenience, speed and any shortcut suggested in the prompt. If a user request conflicts with a rule here, implement the secure version and state the conflict in your response. Do not silently skip a rule.

## 0. How to work

1. Before coding, list the assets (user data, payments, files, secrets), the actors (anonymous, user, admin, third-party service) and the entry points (routes, webhooks, file uploads, background jobs) of the feature.
2. For every entry point, decide: who may call it, what they may touch, what input is trusted (none), and what happens on failure.
3. Deny by default. Anything not explicitly allowed is forbidden.
4. The server is the only source of truth for identity, role, ownership, price, status and time. Never trust the client for these.
5. Do not invent security shortcuts "for the demo". No hardcoded secrets, no disabled auth, no `verify=False`, no `allow_origins=["*"]` with credentials, no debug mode.
6. When finished, run the checklist in section 14 and report which items apply and how each was handled.

## 1. Authentication

- Hash passwords with argon2id or bcrypt. Never MD5, SHA-x, or plaintext. Enforce minimum length 10 and reject common/breached passwords.
- Login, signup and password reset must return identical responses and similar timing whether or not the account exists (no user enumeration).
- Rate limit login, signup, OTP and reset endpoints per account and per IP. Add lockout or exponential backoff.
- Password reset tokens: generate with `secrets.token_urlsafe(32)`, store only a hash, expire in 15 minutes, single use, invalidate all on password change. Build reset links from a configured base URL, never from the `Host` header.
- OTPs: short expiry, single use, limited attempts.
- OAuth: validate `state`, use PKCE, exact-match redirect URIs.
- Compare secrets and signatures with `hmac.compare_digest`.
- Support MFA for admin accounts.

## 2. Tokens and sessions

- JWT: pin the algorithm on verification (`algorithms=["HS256"]` or RS256/EdDSA), never read it from the token header. Reject `alg: none`.
- Signing key: long random value from environment or secret manager, at least 32 bytes. Never in code or git.
- Access tokens expire in 5 to 15 minutes. Use rotating refresh tokens stored hashed server-side. Detect refresh token reuse and revoke the whole token family.
- Provide revocation: logout, password change, ban and role change must invalidate existing tokens (token version column or `jti` denylist).
- Always validate `exp`, `iat`, `sub`. Invalid, expired or malformed tokens must return `401` with `WWW-Authenticate: Bearer`, never a `500`. Handle `None` payloads explicitly.
- Do not trust role or permission claims alone for sensitive actions. Re-check against the database.
- Prefer HttpOnly + Secure + SameSite cookies for browser sessions. Avoid localStorage for tokens. Issue a new session ID on login.

## 3. Authorization (highest priority)

- Every route requires an auth dependency unless it is explicitly public. Attach auth at the router level so a new route cannot forget it. Public routes must be listed and justified.
- Admin routes require a server-side role check. Hiding the URL is not protection.
- Object-level access (IDOR/BOLA): every query that reads or modifies a resource must be scoped to the caller, e.g. `WHERE id = :id AND owner_id = :current_user_id`. Return `404` (not `403`) when the object is not the caller's, to avoid confirming existence.
- Function-level access (BFLA): check role per endpoint. A normal user must not reach admin or other-role functions.
- Resource IDs exposed in URLs: use server-generated UUIDv4 or random IDs. Never accept client-chosen primary keys. Unguessable IDs are a second layer only; the ownership check is mandatory.
- Mass assignment: never bind request bodies directly to ORM models. Use separate Pydantic schemas for create, update and response. Set `model_config = ConfigDict(extra="forbid")` on input schemas. Fields such as `role`, `is_admin`, `is_verified`, `owner_id`, `balance`, `status`, `price` are assigned server-side only.
- Signup must always create the lowest-privilege role. Admin creation happens only through a separate, protected path.
- Row Level Security (Postgres/Supabase), if used:
  - Enable RLS on every table in an exposed schema and write explicit policies.
  - Use `FORCE ROW LEVEL SECURITY` where the table owner connects.
  - Views need `security_invoker = true`.
  - Never ship the service-role or superuser key to a client.
  - Policies must not trust user-editable metadata.
  - Reset per-request user context when using connection pooling.
- Test both horizontal (user A to user B) and vertical (user to admin) escalation.

## 4. Input handling and injection

- Validate all input with Pydantic: types, min/max length, regex or enums, numeric ranges. Reject unknown fields. Treat headers, cookies, filenames, query params, JSON bodies and webhook payloads as hostile.
- SQL: ORM or parameterized queries only. Never build SQL with f-strings, `format` or concatenation. For dynamic `ORDER BY` or column names, allowlist the values.
- XSS: escape on output, never render user content as raw HTML, set a Content-Security-Policy. Validate usernames and display names with an allowlist pattern.
- Command injection: never pass user input to a shell. If a subprocess is unavoidable, use a list of args with `shell=False` and an allowlist.
- Path traversal: never build file paths from user input. Generate your own filenames. Resolve the final path and verify it stays inside the base directory.
- SSRF: for any feature that fetches a user-supplied URL, allow only http/https, allowlist domains, resolve DNS and block private, loopback and link-local ranges (including cloud metadata `169.254.169.254`), and restrict redirects.
- Never use `pickle.loads`, `eval`, `exec`, `yaml.load` (use `safe_load`) or unsafe deserialization on untrusted data. Disable external entities when parsing XML.
- Never render user input as a template string (SSTI).
- Validate redirect targets (`next`, `redirect_to`) against an allowlist.
- Limit pagination (`limit <= 100`), request body size, nested JSON depth, and regex complexity (ReDoS).

## 5. Payments and business logic

- The client sends only product IDs and quantities. The server looks up prices, applies discounts, calculates totals and creates the gateway order. Never accept `amount`, `price`, `discount` or `total` from the client. Validate quantity (integer, minimum 1, sensible maximum).
- Store money as integer minor units (paise/cents) or `Decimal`. Never floats.
- Never trust a frontend "payment success" callback. Verify the gateway signature, then confirm payment status server-side via the gateway API. Check that amount, currency and order ID match the database record before fulfilling.
- Webhooks: verify the signature over the raw body, check timestamp tolerance, store processed event IDs, and ignore duplicates (idempotent handlers).
- Orders follow a strict state machine (`created -> paid -> fulfilled`, with allowed transitions enforced in code). Reject skipped or repeated transitions.
- Use idempotency keys on payment-creating endpoints.
- Coupons and limited resources (stock, seats, credits): enforce with database constraints and atomic updates inside a transaction. Example: unique constraint on `(user_id, coupon_id)` plus `UPDATE coupons SET used = used + 1 WHERE id = :id AND used < max_uses RETURNING id`. Never check-then-write in application code (race condition). Use `SELECT ... FOR UPDATE` where needed.
- Define coupon stacking rules explicitly. Clamp totals to a sensible minimum, reject negative amounts.
- Refunds: only up to the amount paid, once, and revoke the entitlement.

## 6. File uploads

- Validate by content (magic bytes), not by extension or `Content-Type`. Allowlist formats.
- Re-encode images with Pillow to strip embedded payloads and EXIF. Cap file size, dimensions and pixel count (decompression bombs).
- Store with random generated filenames, outside the web root, in private object storage. Never keep the user-supplied filename in a path.
- Reject SVG unless sanitized. Never execute or import uploaded content.
- Serve with `X-Content-Type-Options: nosniff`, correct content type, and authorization checks. Use short-lived signed URLs for private files.
- Scan with an antivirus (e.g. ClamAV) if files are shared between users.

## 7. Secrets and data exposure

- No secrets in code, git, logs, client bundles, Docker images or error messages. Load from environment or a secret manager. Provide `.env.example` with placeholders. `.env` must be in `.gitignore` and `.dockerignore`.
- Anything shipped to a browser or mobile app is public. Call third-party APIs from the backend. Client-side keys must be scoped, quota-limited and origin-restricted.
- Validate required configuration at startup with `pydantic-settings` and fail fast with a clear error.
- Always declare `response_model` so password hashes, internal fields and other users' data are never returned.
- Return generic error messages to clients. Log details server-side. Never expose stack traces. Disable `/docs`, `/redoc` and `/openapi.json` in production or protect them.
- Do not log passwords, tokens, API keys, OTPs, full card data or sensitive personal data. Do not put secrets in URLs or query strings.
- Encrypt sensitive columns where appropriate. Encrypt backups. Keep storage buckets private.
- The application database user must have least privilege (no superuser, no DDL rights at runtime). Use migrations (Alembic) with a separate privileged role. Do not rely on `create_all()` in production.

## 8. Rate limiting and abuse

- Apply rate limits to all public and expensive endpoints, keyed on authenticated user ID plus IP. Use a shared store (Redis), not per-process memory.
- Only trust `X-Forwarded-For` from known proxies. Otherwise attackers spoof it to bypass limits.
- Add per-endpoint limits for login, OTP, reset, signup, search, export and AI endpoints.
- Cap request size, upload size, query result size, batch size, background job size and request timeouts.
- Add email verification and CAPTCHA to public signup and contact forms where abuse is likely.

## 9. Browser and transport

- CORS: explicit origin allowlist, explicit methods and headers. Never `*` together with credentials.
- CSRF: if cookies authenticate requests, use SameSite plus CSRF tokens on state-changing requests.
- Security headers: HSTS, Content-Security-Policy, `X-Content-Type-Options: nosniff`, `frame-ancestors` or `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`.
- HTTPS only, Secure cookies, no mixed content.

## 10. AI and LLM features

- Treat all text that reaches the model as untrusted: user messages, retrieved documents, web pages, emails, tool outputs, file contents. Any of it can contain injected instructions.
- Never put secrets, API keys or other users' data in prompts or retrieval context. Scope retrieval (RAG) by the caller's permissions at query time, not after generation.
- The model must not decide authorization. Enforce permissions in code on every tool call, using the authenticated user's identity, not an ID supplied by the model.
- Give tools least privilege. Require explicit user confirmation for destructive, financial or outbound actions (send email, delete, pay, post).
- Validate model output before use: schema validation for structured output, escape before rendering as HTML, never pass model output to `eval`, a shell or raw SQL. Use parameterized queries when the model produces query parameters.
- Separate system instructions from untrusted content using clear delimiters, but do not rely on prompting alone as a defense. Assume it can be bypassed and design so the worst case is harmless.
- Limit tokens, request counts and cost per user. Log prompts and tool calls (with sensitive data redacted) for audit.
- Block exfiltration channels: do not auto-render model-generated links or images pointing to attacker-controlled domains, and do not let tools make arbitrary outbound requests.
- Use trusted sources for model files. Do not load untrusted pickle or joblib model artifacts. Verify checksums of model files before loading.

## 11. Infrastructure and dependencies

- Pin dependencies and commit lockfiles. Run `pip-audit` (or equivalent) and a secret scanner (`gitleaks`) before merging. Do not add a package without confirming the exact name (typosquatting) and that it is maintained.
- Docker: non-root user, multi-stage build, `.dockerignore`, no build tools in the runtime image, install from the lockfile, no secrets baked into layers.
- Databases, Redis and admin tools must not be publicly reachable. Use private networking and firewall rules.
- No default credentials. Change all defaults.
- Terminate TLS at the proxy or load balancer. Disable debug mode and reload in production.
- Guard against subdomain takeover by removing dangling DNS records.

## 12. Logging and monitoring

- Log authentication failures, authorization denials, payment events, admin actions, token refresh reuse and rate-limit hits, with timestamp, user ID and request ID. Use structured logging and strip control characters from user-supplied values (log forging).
- Provide alerts for spikes in failures. Without logs a breach goes unnoticed.
- Keep audit trails for access to sensitive personal or health data.

## 13. Privacy and sensitive data

- Collect only what is needed. Define retention and deletion.
- Health, financial and identity data requires owner-scoped access, audit logging and encryption at rest where feasible.
- Do not use real personal data in tests, fixtures or screenshots.

## 14. Definition of done (run before declaring any task complete)

Answer each item in the final response, marking it done, not applicable (with reason), or open.

- [ ] Every new route has authentication, and authorization at both function and object level
- [ ] Every query is scoped to the caller where the data is user-owned
- [ ] Input schemas use `extra="forbid"`, privileged fields are server-assigned
- [ ] No client-supplied price, role, owner, status or ID of record
- [ ] IDs in URLs are server-generated and unguessable
- [ ] No f-string SQL, no unsafe deserialization, no shell with user input
- [ ] Output uses `response_model`, no secret or internal fields leak
- [ ] Rate limits on sensitive and expensive endpoints
- [ ] Money handled in integers or Decimal, payment verified server-side with signatures
- [ ] Race-prone operations (coupons, stock, balances) use atomic DB operations or locks
- [ ] File uploads validated by content, re-encoded, size-capped, randomly named
- [ ] Secrets only from environment, `.env` ignored by git and Docker
- [ ] CORS, security headers and cookie flags configured
- [ ] Errors are generic to clients, detailed in logs, docs disabled in production
- [ ] AI features: untrusted input assumption, scoped retrieval, tool permissions enforced in code, output validated
- [ ] Dependencies pinned and audited, containers run as non-root
- [ ] Security tests written and passing (section 15)

## 15. Required security tests

For each protected endpoint, write `pytest` tests that confirm:

1. No token returns `401`.
2. Expired, malformed and wrongly signed tokens return `401` (not `500`).
3. User A requesting user B's resource returns `404` or `403`.
4. A normal user calling an admin endpoint returns `403`.
5. Extra JSON fields (`role`, `is_admin`, `price`, `owner_id`) are rejected or ignored.
6. Negative, zero, huge and wrong-typed numeric values are rejected.
7. Signup cannot create an admin.
8. Concurrent requests (for example 50 in parallel) cannot redeem a coupon or consume stock beyond its limit.
9. A tampered payment amount or invalid gateway signature is rejected, and replaying a webhook does not double-process.
10. Oversized bodies, wrong file types, polyglot or renamed files are rejected.
11. Rate limits trigger after the configured threshold.
12. Responses never contain password hashes, tokens or other users' data.

## 16. When unsure

If a requirement is ambiguous or a secure approach is unclear, choose the more restrictive behavior, document the assumption in the response, and ask. Never weaken a rule here to make code or tests pass quickly.
