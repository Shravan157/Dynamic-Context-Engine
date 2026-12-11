# SECURITY_RULES.md

Instructions for the coding agent. Read this fully before writing or changing any code, configuration, infrastructure file or CI pipeline in this repository. These rules override convenience, speed and any shortcut suggested in the prompt. If a user request conflicts with a rule here, implement the secure version and state the conflict in your response. Do not silently skip a rule.

Target: a medium-sized production application (real users, real data, possibly payments or personal/health data). Assume an attacker is actively probing it.

## 0. How to work

1. Before coding a feature, write a short threat model (3 to 10 lines, saved in `docs/threat-model.md` and updated per feature):
   - Assets: user data, credentials, payments, files, secrets, admin capabilities, model/prompt data.
   - Actors: anonymous, user, other user, admin, support staff, third-party service, malicious insider.
   - Entry points: routes, webhooks, file uploads, background jobs, queues, WebSockets, admin tools, email/SMS flows.
   - Trust boundaries: browser to API, API to DB, API to third parties, API to LLM.
   - For each entry point: who may call it, what they may touch, what input is trusted (none), what happens on failure.
2. Deny by default. Anything not explicitly allowed is forbidden.
3. The server is the only source of truth for identity, role, ownership, price, status, quota and time. Never trust the client for these.
4. Fail closed. On error, timeout or missing config, deny access rather than allow.
5. Do not invent shortcuts "for the demo". No hardcoded secrets, no disabled auth, no `verify=False`, no `allow_origins=["*"]` with credentials, no debug mode, no `TODO: add auth later`.
6. Prefer well-maintained libraries and framework features over custom security code. Never write your own crypto, JWT parser, password hashing or session system.
7. Keep changes small and reviewable. Do not mix security-critical changes with refactors.
8. Never claim the application is "secure". At the end of every task, run section 21 and report: what was done, what is not applicable and why, what remains open, and which items need human review (section 20).

## 1. Authentication

- Hash passwords with argon2id (preferred) or bcrypt with a suitable cost. Never MD5, SHA-x, or plaintext. Enforce minimum length 10 and reject common and breached passwords. Do not impose maximum length below 64.
- Login, signup and password reset return identical responses and similar timing whether or not the account exists (no user enumeration), including via error messages, response size and status codes.
- Rate limit login, signup, OTP and reset per account and per IP. Add lockout or exponential backoff. Notify the user of suspicious logins and password changes.
- Password reset tokens: `secrets.token_urlsafe(32)`, stored only as a hash, expire in 15 minutes, single use, invalidated on password change and when a new one is issued. Build links from a configured base URL, never from the `Host` header.
- Email verification tokens follow the same rules. Do not let an unverified email claim privileges or take over an existing account.
- OTPs: short expiry, single use, limited attempts, rate limited per account.
- OAuth/OIDC: validate `state` and `nonce`, use PKCE, exact-match redirect URIs, verify ID token signature, issuer and audience. Link social accounts only by verified email or an explicit logged-in link flow, to prevent account takeover through unverified provider emails.
- Compare secrets and signatures with `hmac.compare_digest`.
- MFA: required for admin and staff accounts, offered to all users. Rate limit MFA attempts. Recovery codes are hashed and single use.
- Changing email, password or MFA settings requires re-authentication and notifies the old email.

## 2. Tokens and sessions

- JWT: pin the algorithm on verification (`algorithms=["HS256"]` or RS256/EdDSA), never read it from the token header. Reject `alg: none`. Verify `exp`, `iat`, `sub`, and `iss`/`aud` where applicable.
- Signing key: long random value (at least 32 bytes) from a secret manager or environment. Never in code or git. Support key rotation (`kid`).
- Access tokens live 5 to 15 minutes. Use rotating refresh tokens stored hashed server-side. Detect refresh token reuse and revoke the whole token family.
- Provide revocation: logout, password change, ban, role change and "log out everywhere" invalidate existing tokens (token version column or `jti` denylist).
- Invalid, expired or malformed tokens return `401` with `WWW-Authenticate: Bearer`, never a `500`. Handle `None` payloads explicitly.
- Do not trust role or permission claims alone for sensitive actions. Re-check against the database.
- Browser sessions: HttpOnly + Secure + SameSite cookies. Avoid storing tokens in localStorage. Issue a new session ID on login and privilege change. Set idle and absolute timeouts.
- API keys for machine clients: random, shown once, stored hashed, scoped, revocable, with last-used tracking.

## 3. Authorization (highest priority)

- Every route requires an auth dependency unless explicitly public. Attach auth at the router level so a new route cannot forget it. Keep a list of public routes with a justification, and add a test that fails if an unlisted route is reachable without auth.
- Admin routes require a server-side role check. Hiding the URL is not protection. Admin interfaces should be on a separate path or host, with MFA and IP restrictions where possible.
- Object-level access (IDOR/BOLA): every query that reads or modifies a resource is scoped to the caller, e.g. `WHERE id = :id AND owner_id = :current_user_id`. Return `404` when the object is not the caller's, so existence is not confirmed.
- Function-level access (BFLA): check role per endpoint. A normal user must not reach admin or other-role functions, including via alternate HTTP methods.
- Property-level access: restrict which fields each role may read and write.
- IDs in URLs: server-generated UUIDv4 or random IDs, never client-chosen primary keys. Unguessable IDs are a second layer only. The ownership check is mandatory.
- Mass assignment: never bind request bodies directly to ORM models. Use separate Pydantic schemas for create, update and response. Set `model_config = ConfigDict(extra="forbid")` on input schemas. Privileged fields (`role`, `is_admin`, `is_verified`, `owner_id`, `tenant_id`, `balance`, `status`, `price`) are assigned server-side only.
- Signup always creates the lowest-privilege role. Admin creation happens only through a separate, protected path.
- Multi-tenancy: every tenant-owned row has `tenant_id`, every query filters on it, and the tenant comes from the authenticated session, never from request input. Cross-tenant tests are mandatory. Consider RLS as defense in depth.
- Row Level Security (Postgres/Supabase), if used:
  - Enable RLS on every table in an exposed schema and write explicit policies.
  - Use `FORCE ROW LEVEL SECURITY` where the table owner connects.
  - Views need `security_invoker = true`.
  - Never ship the service-role or superuser key to a client.
  - Policies must not trust user-editable metadata.
  - Reset per-request user context when using connection pooling.
  - Test policies with real roles, not as the owner.
- Sensitive actions (delete account, change payout details, export data, change role) require re-authentication or step-up verification.
- Test both horizontal (user A to user B) and vertical (user to admin) escalation.

## 4. Input handling and injection

- Validate all input with Pydantic: types, min/max length, regex or enums, numeric ranges. Reject unknown fields. Treat headers, cookies, query params, JSON bodies, filenames, webhook payloads and data from third-party APIs as hostile.
- SQL: ORM or parameterized queries only. Never build SQL with f-strings, `format` or concatenation. For dynamic `ORDER BY` or column names, allowlist the values.
- XSS: escape on output, never render user content as raw HTML, set a Content-Security-Policy. Validate usernames and display names with an allowlist pattern. Sanitize any rich text with a maintained sanitizer.
- Command injection: never pass user input to a shell. If a subprocess is unavoidable, use a list of args with `shell=False` and an allowlist.
- Path traversal: never build file paths from user input. Generate filenames. Resolve the final path and verify it stays inside the base directory.
- SSRF: for any feature that fetches a user-supplied URL, allow only http/https, allowlist domains, resolve DNS and block private, loopback and link-local ranges (including cloud metadata `169.254.169.254`), re-check after redirects, and set timeouts and size limits.
- Never use `pickle.loads`, `eval`, `exec`, `yaml.load` (use `safe_load`) or unsafe deserialization on untrusted data. Disable external entities when parsing XML.
- Never render user input as a template string (SSTI).
- Validate redirect targets (`next`, `redirect_to`) against an allowlist.
- Header injection: reject CR/LF in values placed into headers or emails.
- Limit pagination (`limit <= 100`), request body size, nested JSON depth, array length, and regex complexity (ReDoS). Add timeouts for all outbound calls and slow operations.
- Search and filter endpoints: allowlist filterable and sortable fields, bound query cost.
- GraphQL, if used: limit depth and complexity, disable introspection in production, apply authorization per resolver.
- WebSockets, if used: authenticate on connect, authorize each message, enforce origin checks, rate limit, and set message size limits.

## 5. Payments and business logic

- The client sends only product IDs and quantities. The server looks up prices, applies discounts, calculates totals and creates the gateway order. Never accept `amount`, `price`, `discount` or `total` from the client. Validate quantity (integer, minimum 1, sensible maximum).
- Money is stored as integer minor units (paise/cents) or `Decimal`. Never floats. Fix currency per order.
- Never trust a frontend "payment success" callback. Verify the gateway signature, then confirm status server-side via the gateway API. Check that amount, currency and order ID match the database record before fulfilling.
- Never handle raw card data. Use the gateway's hosted checkout or tokenization to keep PCI scope minimal.
- Webhooks: verify the signature over the raw body, check timestamp tolerance, store processed event IDs, ignore duplicates (idempotent handlers), and return quickly.
- Orders follow a strict state machine (`created -> paid -> fulfilled`) with allowed transitions enforced in code and, where possible, in the database. Reject skipped or repeated transitions.
- Idempotency keys on payment-creating and other side-effecting endpoints.
- Coupons and limited resources (stock, seats, credits, free trials, referral rewards): enforce with database constraints and atomic updates inside a transaction. Example: unique constraint on `(user_id, coupon_id)` plus `UPDATE coupons SET used = used + 1 WHERE id = :id AND used < max_uses RETURNING id`. Never check-then-write in application code (race condition). Use `SELECT ... FOR UPDATE` or serializable isolation where needed.
- Define coupon stacking rules explicitly. Clamp totals to a sensible minimum, reject negative amounts. Limit coupon guessing with rate limits and non-sequential codes.
- Refunds: only up to the amount paid, once, and revoke the entitlement.
- Referral, signup bonus and free-trial abuse: limit per verified identity, device or payment instrument where feasible.
- Reconcile payments against the gateway on a schedule and alert on mismatches.

## 6. File uploads and downloads

- Validate by content (magic bytes), not by extension or `Content-Type`. Allowlist formats.
- Re-encode images with Pillow to strip embedded payloads and EXIF. Cap file size, dimensions and pixel count (decompression bombs).
- Store with random generated filenames, outside the web root, in private object storage. Never use the user-supplied filename in a path.
- Reject SVG and HTML uploads unless sanitized. Never execute or import uploaded content. Be careful with archives (zip bombs, path traversal inside archives).
- Serve with `X-Content-Type-Options: nosniff`, correct content type and `Content-Disposition: attachment` for untrusted types. Check authorization on every download. Use short-lived signed URLs for private files.
- Scan with an antivirus (e.g. ClamAV) if files are shared between users.
- Presigned upload URLs: restrict content type, size and key prefix, and short expiry.

## 7. Secrets, configuration and data exposure

- No secrets in code, git history, logs, client bundles, Docker image layers or error messages. Load from a secret manager or environment. Provide `.env.example` with placeholders. `.env` must be in `.gitignore` and `.dockerignore`. If a secret was ever committed, rotate it.
- Anything shipped to a browser or mobile app is public. Call third-party APIs from the backend. Client-side keys must be scoped, quota-limited and origin-restricted.
- Validate required configuration at startup with `pydantic-settings` and fail fast with a clear error. Use separate configuration and credentials per environment.
- Always declare `response_model` so password hashes, internal fields and other users' data are never returned.
- Return generic errors to clients with a request ID. Log details server-side. Never expose stack traces. Disable `/docs`, `/redoc` and `/openapi.json` in production or protect them.
- Do not log passwords, tokens, API keys, OTPs, full card data or sensitive personal data. Do not put secrets in URLs or query strings. Redact before logging.
- Encrypt sensitive columns where appropriate (application-level or KMS-backed). Encrypt backups. Keep storage buckets private and block public ACLs.
- The application database user has least privilege (no superuser, no DDL at runtime). Use migrations (Alembic) with a separate privileged role. Do not rely on `create_all()` in production.
- Use database constraints (NOT NULL, UNIQUE, CHECK, foreign keys) as a second line of defense, not just application validation.
- Caching: never cache authenticated or per-user responses in a shared cache without a user-specific key. Set `Cache-Control: no-store` on sensitive responses.

## 8. Rate limiting, abuse and availability

- Apply rate limits to all public and expensive endpoints, keyed on authenticated user ID plus IP. Use a shared store (Redis), not per-process memory.
- Only trust `X-Forwarded-For` from known proxies. Otherwise attackers spoof it to bypass limits.
- Per-endpoint limits for login, OTP, reset, signup, search, export, email/SMS sending and AI endpoints. Cap SMS/email sends per user and per destination to prevent cost abuse and spam relaying.
- Cap request size, upload size, query result size, batch size, job size and request timeouts. Use bounded queues and worker concurrency limits.
- Add email verification and CAPTCHA or proof-of-work to public signup and contact forms where abuse is likely.
- Plan for graceful degradation: timeouts, retries with backoff and jitter, circuit breakers for third-party calls. Health endpoints must not expose internals.

## 9. Browser, frontend and transport

- CORS: explicit origin allowlist, explicit methods and headers. Never `*` together with credentials. Do not reflect the `Origin` header blindly.
- CSRF: if cookies authenticate requests, use SameSite plus CSRF tokens on state-changing requests.
- Security headers: HSTS (with preload when ready), Content-Security-Policy (no `unsafe-inline` where possible), `X-Content-Type-Options: nosniff`, `frame-ancestors` or `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`.
- HTTPS only, Secure cookies, no mixed content, TLS 1.2+.
- Frontend: never use `dangerouslySetInnerHTML`, `innerHTML` or `eval` with untrusted data. Do not embed secrets or private API keys in the bundle. Do not store tokens in localStorage. Use Subresource Integrity for third-party scripts, minimize third-party scripts, and audit npm dependencies. Do not trust client-side validation or client-side authorization checks; they are for UX only.
- Open redirects and `target="_blank"` links use `rel="noopener noreferrer"`.
- Source maps are not publicly served in production unless intended.

## 10. AI and LLM features

- Treat all text that reaches the model as untrusted: user messages, retrieved documents, web pages, emails, tool outputs, file contents. Any of it can contain injected instructions.
- Never put secrets, API keys or other users' data in prompts or retrieval context. Scope retrieval (RAG) by the caller's permissions at query time, before the content reaches the model.
- The model must not decide authorization. Enforce permissions in code on every tool call, using the authenticated user's identity, not an ID supplied by the model.
- Give tools least privilege. Require explicit user confirmation for destructive, financial or outbound actions (send email, delete, pay, post).
- Validate model output before use: schema validation for structured output, escape before rendering as HTML, never pass model output to `eval`, a shell or raw SQL. Use parameterized queries when the model produces query parameters.
- Separate system instructions from untrusted content with clear delimiters, but do not rely on prompting alone as a defense. Design so the worst case of a successful injection is harmless.
- Limit tokens, requests and cost per user and per tenant. Set hard budget caps and alerts. Log prompts and tool calls with sensitive data redacted.
- Block exfiltration channels: do not auto-render model-generated links or images pointing to attacker-controlled domains, and do not let tools make arbitrary outbound requests (apply the SSRF rules).
- Do not load untrusted pickle, joblib or other executable model artifacts. Verify checksums of model files before loading and restrict write access to the artifacts directory.
- Clamp or validate model predictions and outputs to valid ranges before returning them.
- Agents with code execution or browsing run in sandboxes with no access to secrets, internal networks or other users' data.
- Do not train on or retain user data without consent. Document what is sent to third-party model providers.

## 11. Concurrency, transactions and data integrity

- Wrap multi-step state changes in transactions. Choose the isolation level deliberately. Handle `IntegrityError` and deadlocks, retrying where safe.
- Handle duplicate submissions (double click, retries) with idempotency keys or unique constraints.
- Use optimistic locking (version column) or row locks for concurrent edits.
- Never rely on application-side uniqueness checks alone. Back them with unique constraints, and translate violations into clean `409` responses, not `500`.
- Background jobs and queues: jobs must be idempotent, authenticate their payloads, re-check authorization when executed, and not carry secrets in messages. Dead-letter failures and alert.
- Scheduled and admin-triggered jobs follow the same authorization rules as API calls.
- Time: use UTC, server time only. Never trust client timestamps for expiry, ordering or billing.

## 12. Email, SMS and notifications

- Configure SPF, DKIM and DMARC for the sending domain.
- Never include secrets or long-lived tokens in emails. Links with tokens are single use and short lived.
- Escape all user-supplied content in email templates. Prevent header injection.
- Do not let users trigger emails or SMS to arbitrary addresses without rate limits (spam relay and cost abuse).
- Do not reveal whether an account exists through notification behavior.

## 13. Account recovery, support and admin tooling

- Account recovery is the weakest link in most systems. Require verified channels, add delays and notifications for sensitive recovery, and never let support staff reset credentials without an audited, multi-step verification process.
- Admin and support tools: separate roles with least privilege, full audit logs, MFA, no shared accounts, and no ability to view secrets or full sensitive data unless required. Support "impersonate user" features must be logged, time-limited and visibly flagged.
- No default or backdoor accounts, no hidden debug endpoints, no test credentials in production.

## 14. Dependencies and supply chain

- Pin dependencies and commit lockfiles. Install from the lockfile in CI and Docker builds (`uv sync --frozen`, `npm ci`).
- Before adding a package, verify the exact name (typosquatting), maintenance status, and necessity. Prefer fewer, well-known dependencies. Never run `curl | bash` or install unreviewed scripts.
- Run dependency auditing (`pip-audit`, `npm audit`, Dependabot or Renovate) with a patch policy: critical fixes promptly, others on a regular cadence.
- Generate an SBOM for releases where feasible. Pin base image digests and CI actions to commit SHAs.
- Treat webhooks, third-party SDKs and plugins as untrusted input sources. Verify signatures and validate payloads.
- Review and minimize permissions granted to third-party integrations and OAuth apps.

## 15. CI/CD and repository hygiene

- Protected main branch, required reviews, required status checks, no force pushes, signed commits where practical.
- CI must run on every pull request and block merge on failure:
  - Tests, including the security tests in section 22
  - Linting and type checks
  - SAST (`bandit`, `semgrep`)
  - Secret scanning (`gitleaks`)
  - Dependency audit (`pip-audit` / `npm audit`)
  - Container and IaC scanning (`trivy`, `checkov` or equivalent)
- CI secrets are scoped per environment, never printed in logs, and not exposed to pull requests from forks. Prefer short-lived OIDC credentials over long-lived keys.
- Deploy from CI only. No manual production changes and no direct developer access to production data.
- Add `.gitignore` and `.dockerignore` entries for `.env`, keys, certificates, local databases, model artifacts with secrets, and IDE/agent configs containing credentials.
- Enable GitHub secret scanning and push protection if available.
- Provide `SECURITY.md` with a vulnerability reporting contact (separate from this file).

## 16. Infrastructure and deployment

- Separate dev, staging and production environments with separate accounts, databases and credentials. Never use production data in non-production without anonymization.
- Cloud IAM: least privilege per service, no wildcard permissions, no root keys, short-lived credentials, MFA on all human accounts.
- Network: databases, Redis, queues and admin tools are not publicly reachable. Use private networking, security groups with minimal ports, and bastion or VPN for access.
- Put the app behind a reverse proxy or load balancer with TLS, a WAF where available, and DDoS protection. Set request size and timeout limits at the proxy.
- Docker: non-root user, multi-stage build, `.dockerignore`, minimal base image, no build tools in the runtime image, read-only filesystem where possible, dropped capabilities, no secrets baked into layers, pinned versions.
- Disable debug mode, auto-reload and verbose errors in production. No default credentials and no unused open ports.
- Keep OS, runtime and base images patched.
- Remove dangling DNS records (subdomain takeover). Use CAA records.
- Infrastructure as code is reviewed and scanned like application code.

## 17. Logging, monitoring and incident response

- Structured logs with timestamp, request ID, user ID and source IP. Log authentication failures, authorization denials, payment events, admin actions, refresh-token reuse, rate-limit hits, file-upload rejections and configuration changes. Strip control characters from user-supplied values to prevent log forging.
- Logs are append-only or shipped to a separate system, access-controlled, and retained per policy. Never log secrets or sensitive personal data.
- Metrics and alerts for spikes in 401/403/429/5xx, login failures, payment mismatches, unusual data exports, privilege changes and cost anomalies.
- Maintain `docs/incident-response.md` covering: who is on call, how to rotate every secret quickly, how to revoke all sessions and tokens, how to disable a feature or take the app offline, how to preserve evidence, and how to notify users and regulators.
- Backups: automated, encrypted, access-controlled, stored separately, with a documented and tested restore procedure and defined recovery targets.
- Run a post-incident review for every security event and add a regression test.

## 18. Privacy, compliance and data lifecycle

- Collect only what is needed. Define retention periods, and implement deletion and export for user data requests.
- Health, financial, identity and children's data requires owner-scoped access, audit logging, encryption at rest, and minimized exposure in logs and analytics.
- Applicable regimes depend on users and data, for example India's DPDP Act, GDPR, HIPAA, PCI-DSS. State in `docs/compliance.md` which apply and what is implemented. Do not claim compliance without review.
- Obtain and record consent where required. Keep a privacy policy and data-processing record. Document third parties that receive personal data.
- Do not use real personal data in tests, fixtures, screenshots, prompts or examples. Anonymize data copied to lower environments.
- Soft-deleted data must be actually removed on schedule, including from backups after retention expires and from search indexes and caches.

## 19. Error handling and secure defaults

- Global exception handler returns a generic error with a request ID. Specific, safe messages for validation and conflicts. Never leak SQL, file paths, library versions or stack traces.
- Use `401` for unauthenticated, `403` for authenticated but forbidden (or `404` to hide existence), `409` for conflicts, `422` for validation, `429` for rate limits. Never turn auth failures into `500`.
- Default config values are the secure ones. Insecure options require explicit opt-in and are forbidden in production.
- Unknown routes, methods and content types are rejected.
- Version APIs. Retire old versions deliberately, since forgotten legacy endpoints often skip new security controls. Keep an inventory of all endpoints and remove unused ones.

## 20. Human review required (the agent must flag these, not decide alone)

Never treat the following as finished without a human reviewer, and list them explicitly in the final report:

- Authentication, authorization, session and token logic
- Payment, billing, refund and coupon logic
- Anything touching cryptography, key management or secrets handling
- RLS policies and multi-tenant isolation
- File upload and parsing code
- AI tool permissions and agent capabilities
- IAM, network and infrastructure changes
- Data deletion, export and retention logic
- Any place where a rule in this file could not be followed

Before launch, a manual security review or penetration test (Burp Suite or OWASP ZAP at minimum) is required for the whole application.

## 21. Definition of done (run before declaring any task complete)

Answer each item in the final response as done, not applicable (with reason), or open.

- [ ] Threat model updated for this change
- [ ] Every new route has authentication, plus function-level and object-level authorization
- [ ] Every query is scoped to the caller or tenant where data is user-owned
- [ ] Input schemas use `extra="forbid"`, privileged fields are server-assigned
- [ ] No client-supplied price, role, owner, tenant, status or ID of record
- [ ] IDs in URLs are server-generated and unguessable
- [ ] No f-string SQL, no unsafe deserialization, no shell with user input, no unvalidated URL fetching
- [ ] Output uses `response_model`, no secret or internal fields leak
- [ ] Rate limits on sensitive, expensive and cost-bearing endpoints
- [ ] Money handled in integers or Decimal, payments verified server-side with signatures, webhooks idempotent
- [ ] Race-prone operations use atomic DB operations, constraints or locks
- [ ] File uploads validated by content, re-encoded, size-capped, randomly named, privately stored
- [ ] Secrets only from environment or secret manager, `.env` ignored by git and Docker, no secrets in logs
- [ ] CORS, security headers and cookie flags configured
- [ ] Errors are generic to clients and detailed in logs, docs disabled in production
- [ ] Auth failures return 401/403, never 500
- [ ] AI features: untrusted input assumption, scoped retrieval, tool permissions enforced in code, output validated, cost limits
- [ ] Dependencies pinned, audited and justified, containers run as non-root
- [ ] CI runs tests, SAST, secret scan, dependency audit and blocks merge on failure
- [ ] Logging and alerts cover security events without leaking sensitive data
- [ ] Migrations added, least-privilege DB role used
- [ ] Section 22 tests written and passing
- [ ] Section 20 items listed for human review
- [ ] Residual risks and assumptions documented in the response

## 22. Required security tests

For each protected endpoint, write `pytest` tests that confirm:

1. No token returns `401`.
2. Expired, malformed and wrongly signed tokens return `401` (not `500`).
3. User A requesting user B's resource returns `404` or `403`. Same for cross-tenant access.
4. A normal user calling an admin endpoint returns `403`.
5. Extra JSON fields (`role`, `is_admin`, `price`, `owner_id`, `tenant_id`) are rejected or ignored.
6. Negative, zero, huge and wrong-typed numeric values are rejected.
7. Signup cannot create an admin.
8. Concurrent requests (for example 50 in parallel) cannot redeem a coupon, consume stock, or spend a balance beyond its limit.
9. A tampered payment amount or invalid gateway signature is rejected, and replaying a webhook does not double-process.
10. Oversized bodies, wrong file types, polyglot or renamed files are rejected.
11. Rate limits trigger after the configured threshold, and spoofed `X-Forwarded-For` does not bypass them.
12. Responses never contain password hashes, tokens, internal fields or other users' data.
13. Password reset and refresh tokens are single use, expire, and are invalidated on password change.
14. After logout, password change or ban, old tokens stop working.
15. A route-inventory test fails if any route lacks authentication and is not on the documented public list.
16. SSRF test: URLs pointing to localhost, private ranges and the cloud metadata address are rejected.
17. AI features: injected instructions in retrieved content or user input cannot cause an unauthorized tool call or cross-user data access.
18. Error responses contain no stack traces or internal details.

## 23. Required project files

Create and maintain these in every project. If one is missing, create it as part of the task.

- `.env.example` (placeholders only) and `.gitignore` / `.dockerignore` excluding secrets
- `docs/threat-model.md`
- `docs/incident-response.md`
- `docs/compliance.md` (data types handled, applicable regulations, retention)
- `SECURITY.md` (how to report vulnerabilities)
- CI workflow running the checks in section 15
- `tests/security/` containing the tests from section 22
- Alembic migrations directory

## 24. When unsure

If a requirement is ambiguous or the secure approach is unclear, choose the more restrictive behavior, document the assumption in the response, and ask. Never weaken a rule here to make code or tests pass quickly. Never suppress a scanner finding without a written justification.
