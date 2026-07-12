# Project Architectural Design & Specifications

## 1. Global Core Application Architecture

```
[Frontend Client] ---> [API Gateway / Auth Interceptor] ---> [Backend App Services]
                                                                      |
                                                          [Database / Storage]
```

## 2. Data Models, Schemas & Contracts
<!-- Append database schemas, Prisma/JPA models, or API payloads here as soon as they are defined -->

### Database Schema (DDL / Core Entities)
```sql
-- Target: [Insert Database Type, e.g., PostgreSQL / MySQL]
-- Example: User Master Table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### Authentication & Authorization Lifecycles
<!-- Specialize this per project. Example below. -->
- **Login Flow**: `POST /api/v1/auth/login` -> Validate credentials -> Issue JWT -> Client stores/attaches token.
- **Signup Flow**: `POST /api/v1/auth/signup` -> Validate unique fields -> Hash password -> Initialize default profile/role -> Return success payload.
- **Route Protection**:
  - Frontend: Guard components/middleware intercepting unauthorized routing.
  - Backend: Security filters validating authorization claims on every request.
- **Roles**: [e.g., STUDENT, FACULTY, ADMIN — list exact roles and what each can access]

## 3. Core API Endpoint Matrix

| Method | Endpoint | Auth Required | Description | Payload Template |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | No | Creates a new user profile | `{ email, password, role }` |
| `POST` | `/api/v1/auth/login` | No | Validates and returns session | `{ email, password }` |

<!-- Add every new endpoint here as it's built. This table is the source of truth for the frontend contract. -->

## 4. AI / Agent Layer (if applicable)
<!-- Only fill this in if the project has an LLM/agent component -->
- **Provider/Model**: [e.g., Groq, llama-3.3-70b-versatile]
- **Tool-calling functions exposed to the LLM**: [list them — e.g., getAttendance(userId), getResults(userId)]
- **Role-based restrictions on tools**: [e.g., getStudentList() is ADMIN only]
- **Hard rule**: numeric/count data returned by a tool is passed to the user verbatim, never restated by the LLM.

## 5. Known Limitations / Deliberately Simulated Components
<!-- Track anything that's fake/stubbed so it isn't mistaken for finished work -->
- [e.g., "Chatbot streaming is simulated via HTTP chunking of a complete response, not true token-level provider streaming."]
