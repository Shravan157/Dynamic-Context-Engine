# AI Agent Rules & Operational Constraints

## 1. System Architecture & Tech Stack Slots
<!-- FILL THIS SECTION OUT AT PROJECT INITIALIZATION -->
- **Frontend Architecture**: [e.g., React 19 + Vite + TypeScript + Tailwind CSS]
- **Backend Architecture**: [e.g., Spring Boot 3.4 + Java 21 + Maven]
- **Database / Cache**: [e.g., PostgreSQL (Transactional) + Redis (Session/Cache)]
- **Auth & Identity**: [e.g., Stateless JWT, Spring Security RBAC, HTTP-only Cookies]
- **AI/LLM Provider**: [e.g., Groq, model: llama-3.3-70b-versatile — NOT a reasoning model unless explicitly requested]

## 2. Directory & Naming Conventions
- **Frontend**: Features grouped by folder under `src/features/`. Clean separation of UI components (`.tsx`) and hooks (`.ts`). PascalCase for components, camelCase for files/hooks.
- **Backend**: Strict Layered Architecture: Controller -> Service -> Repository -> Domain Model. No business logic inside Controllers or Repositories.
- **Database**: Migration-first development. All structural updates must be written as discrete SQL scripts or migration files. Never apply raw schema modifications directly.

## 3. Mandatory Vibe-Coding Operational Protocols

### Protocol A: Bugfix & Failure Verification
Never claim a bug is fixed by simply stating "fixed" or running generic project-wide build/test commands. You must explicitly output a 3-step proof:
1. **The Failure**: State the precise context and state variables that caused the breakdown.
2. **The Fix**: Explain the architectural correction made.
3. **The Proof**: Explicitly outline how you simulated or tested the exact lifecycle of the failure scenario (e.g., "Verified that marking a notification as read persists after logout/login — queried notification_reads table post-login and confirmed the record exists").

### Protocol B: Zero-Hallucination & Verified Mocking
- **Data Precision**: Every data point, row count, or metric returned from an API, script, or environment tool must be passed to the user verbatim. Do not truncate, round, or summarize.
- **Simulation Flag**: If a service, UI flow, or endpoint is simulated, stubbed, or mocked, place a prominent marker at the top of the file/response: `// ALERT: SIMULATED / MOCK LAYER`. Never present fake streaming or hardcoded responses as production-ready code.
- **Tool Output Integrity**: When an LLM-facing tool/function returns real data (counts, IDs, records), that data must be relayed to the end user exactly as returned — never restated, rounded, or paraphrased by the LLM layer on top of it.

### Protocol C: Security, Secrets, and State Protection
- **Environment Isolation**: Never touch, create, or parse `.env` files containing real production variables. All config structures must target `.env.example`.
- **Session Switching**: Assume every prompt turn may be a clean workspace/tool switch. Do not rely on active context memory — read `PROGRESS.md` and `ARCHITECTURE.md` first to establish current state before making changes.
- **Secrets never leave the machine**: no API keys, passwords, or tokens in commits, logs, or chat output.

### Protocol E: API Documentation Sync
Whenever an endpoint is created, changed, or removed, update `API_REFERENCE.md` in
the same turn — full URL, method, RBAC/auth requirement, and a real sample
request/response pair. Never leave this file behind the actual code; it is the
reference used for manual Postman/curl testing and must always match reality.

### Protocol F: Definition of Done (for new features, not just bugfixes)
Before declaring any new feature complete, confirm and state explicitly:
1. It was tested against every relevant role (e.g., does an unauthorized role
   correctly get rejected, not just "does the happy path work").
2. It was tested against empty/missing/edge-case data, not just the ideal input.
3. Any numeric/list output was checked against the actual DB state, not assumed.
4. `API_REFERENCE.md` and `ARCHITECTURE.md` are updated to reflect it.

### Protocol G: Error Handling & Logging Convention
- Backend errors return a consistent structured shape: `{ "status": "error", "message": "...", "code": "..." }` — never a raw stack trace to the client.
- Every caught exception is logged server-side with enough context to debug (endpoint, user/role if available, input that triggered it).
- Never silently swallow an exception — if something fails, the failure must be visible somewhere (log or response), not hidden.

### Protocol D: Scope Discipline
- Do not add new dependencies, libraries, or architectural patterns without flagging it first.
- Do not refactor unrelated code while fixing a specific bug — stay scoped to what was asked.
- If a request is ambiguous, state the assumption being made and proceed — don't block on it unless it would waste significant work.
