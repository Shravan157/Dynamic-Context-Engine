# API Reference & Testing Ledger

This file is the single source of truth for every API endpoint in the project —
method, full URL, auth/RBAC requirements, and a real sample request/response pair.
Update it the moment a new endpoint is created or an existing one changes shape.
Point Postman/Insomnia/curl/the AI agent at this file instead of re-discovering
endpoints by trial and error.

---

## How to add a new endpoint entry
Copy the block below for every endpoint. Keep sample data realistic but never
use real user data/secrets — fabricate plausible values only.

```
### [METHOD] [Short Name]
- **URL**: `http://localhost:PORT/path`
- **Auth Required**: [No / Yes — Bearer token / Yes — Session cookie]
- **RBAC**: [Who can call this — e.g., PUBLIC / STUDENT / FACULTY / ADMIN / ADMIN ONLY]
- **Request Body**:
```json
{ }
```
- **Success Response** (`200` / `201`):
```json
{ }
```
- **Error Responses**:
  - `400` — [when/why]
  - `401` — [when/why]
  - `403` — [when/why, if RBAC-restricted]
  - `404` — [when/why]
- **Notes**: [anything non-obvious — rate limits, side effects, idempotency, etc.]
```

---

## Endpoints

### POST Register
- **URL**: `http://localhost:8080/register`
- **Auth Required**: No
- **RBAC**: PUBLIC
- **Request Body**:
```json
{
    "name": "Rahul Kumar",
    "email": "rahul.test@example.com",
    "phone": "+919876543210",
    "password": "SecurePassword123!",
    "role": "user"
}
```
- **Success Response** (`201`):
```json
{
    "status": "success",
    "message": "Registration successful!",
    "uid": "tD7ug11pTOVqDMM8Jv9KLio1SBC2",
    "role": "user"
}
```
- **Error Responses**:
  - `400` — email already registered / missing required field
  - `422` — password does not meet complexity rules
- **Notes**: `role` defaults to `"user"` if omitted. `password` should never be logged.

---

### POST Login
- **URL**: `http://localhost:8000/login`
- **Auth Required**: No
- **RBAC**: PUBLIC
- **Request Body**:
```json
{
  "email": "rahul.test@example.com",
  "password": "SecurePassword123!"
}
```
- **Success Response** (`200`):
```json
{
    "status": "success",
    "message": "Login successful!",
    "id_token": "<JWT>",
    "uid": "tD7ug11pTOVqDMM8Jv9KLio1SBC2",
    "user": {
        "uid": "tD7ug11pTOVqDMM8Jv9KLio1SBC2",
        "name": "Rahul Kumar",
        "email": "rahul.test@example.com",
        "role": "user",
        "kyc_verified": false,
        "company_id": null
    }
}
```
- **Error Responses**:
  - `401` — invalid email/password
  - `404` — account does not exist
- **Notes**: `id_token` is a Firebase-issued JWT. Attach as `Authorization: Bearer <id_token>` on subsequent authenticated requests. Token has a fixed expiry (`exp` claim) — expect ~1 hour lifetime.

---

<!-- Add every new endpoint here, in the same format, as soon as it's built or changed. -->
