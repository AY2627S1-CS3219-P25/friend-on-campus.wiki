<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Sonnet 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Marked as the historical D2 record; corrected forward-looking statements and removed links to deleted repo paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Part 1 of the D2 instructions (User Service, points 1-6), moved from the Milestone D2 page; content from docs/d2-question-guide.md on main @ 43ce6f0. Facts as built and the authors' statements quoted word for word; no rationale, trade-off or justification written by the AI.
Author review: <to be completed by Reallyeasy1>
-->

[[Milestone D2]] › Part 1 — User Service

# D2 Part 1 — User Service questions

*Historical record of the D2 progress check (Week 7), as built on `main` @ 43ce6f0 on 2026-09-30. The current system is described on [[Architecture]] and [[Milestone D3]].*

Each question has three parts. **Facts**: what the code does, with the UAT check ID in brackets (see [[D2 Evidence]]). **Show**: what to put on screen. **Team's answer**: the "why", written by the team and never by an AI tool ([[Team Conventions]]).

## 1. Role design

### 1a. What roles have you defined?

**Facts**
- Two roles in code: `STUDENT` and `ADMIN` (`UserRole` in `packages/common-dtos`, column `users.role`).
- Registration always creates a `STUDENT` [R3]. After a fresh seed the only `ADMIN` is the seeded account; an `ADMIN` can change another user's role.
- A request without a token is treated as a guest. Guest is not a stored role.

**Author's statement** (verbatim, `decisions/0003-roles.md`, since removed from the repo in #113 and #117 (same content on [[D2 Design Decisions]]))
> For two roles, user have courier and requester, and admin is basically in charge of ensuring that the platforms run well, essentially keeping track of the transactions, orders, etc.

**Differences between the statement and the code, for the team to settle**
- The statement says "user"; the code and database say `STUDENT`. The D2 plan says `USER` (conflicts row 9).
- Courier and requester are not separate values of `role`; one `STUDENT` account covers both.
- Tracking transactions and orders is not built: order-service and credit-service are in-memory mocks (Credit Service built in #91, Order Service in #112). What `ADMIN` can do today is in the table below.

### 1b. Why are these roles appropriate, and what problem does each solve?

**Team's answer**

> For two roles, user have courier and requester, and admin is basically in charge of ensuring that the platforms run well, essentially keeping track of the transactions, orders, etc.
>
> — Reallyeasy1, 2026-09-28 (the team's answer; recorded in the decision record linked above)

Note for the presenter: the code has one `STUDENT` role for both courier and requester, and order tracking is not built yet; say so if asked (Order Service built in #112; admin order lifecycle management in #116).

### 1c. Each role's capabilities

See also [[Authentication and Roles]].

**Facts** — copied from "Roles as enforced" in `services/user-service.md`, since removed from the repo in #113 and #117 (same content on [[D2 Part 1 User Service]]).

| Action | Part of the system | Guest | `STUDENT` | `ADMIN` |
|---|---|---|---|---|
| Register, log in, refresh, log out | User Service `/api/auth/*` | yes | yes | yes |
| Read / edit own profile, change own password | User Service `/api/users/me*` | 401 | yes | yes |
| List users | User Service `GET /api/users` | 401 | 403 | yes |
| Enable / disable an account | User Service `PATCH /api/users/:id/toggle-status` | 401 | 403 | yes |
| Promote or demote a user | User Service `PATCH /api/users/:id/toggle-role` | 401 | 403 | yes, except own id (403) |
| Delete own account | User Service `DELETE /api/users/:id` | 401 | yes | yes |
| Delete another user's account | User Service `DELETE /api/users/:id` | 401 | 403 | yes |
| List, search, read suppliers | Supplier Service `GET /api/suppliers`, `/:id` | yes | yes | yes |
| Create, edit, toggle, delete suppliers | Supplier Service writes | 401 | 403 | yes |
| Log in to the admin portal | `apps/admin-portal` | — | refused by the login gate | yes |

Open: guests can read the supplier directory, while the D2 plan permission matrix says No (conflicts row 10).

**Show** this table; checks A1, A2, A4, A5, W1-W12.

## 2. Database choice and schema design

### 2a. Which database, and why?

**Facts**
- PostgreSQL 16, accessed through Prisma. One database per service; this one is `user_db`.
- Migrations are owned by the service and deployed on container start: `20260922170000_initial_user_service`, `20260923150000_add_user_status`.
- Queries the service runs: look up a user by email (login) or by id (profile); case-insensitive uniqueness checks on username and email; look up a session by refresh-token hash; list all users ordered by username.
- No cross-database foreign keys. Other services refer to `users.id` as a logical reference.

**Author's statement** (verbatim, `decisions/0001-database-choice.md`, since removed from the repo in #113 and #117 (same content on [[D2 Design Decisions]]))
> for database choice, we picked PostgreSQL as it is ACID and can support concurrency, other decisions include MongoDB, MySQL, SQlite.

**Team's answer** — the PDF asks for the nature of the user data, expected query patterns and scalability requirements.

> for database choice, we picked PostgreSQL as it is ACID and can support concurrency, other decisions include MongoDB, MySQL, SQlite.
>
> — Reallyeasy1, 2026-09-28 (the team's answer; recorded in the decision record linked above)

### 2b. Concrete schema

See also [[Data Model]].

**Facts** — two tables, one relation: a user has zero or more sessions; deleting a user deletes its sessions (`ON DELETE CASCADE`).

| `users` | Type | Notes |
|---|---|---|
| `id` | uuid, PK | |
| `username` | varchar(50) | unique on `LOWER(username)` |
| `email` | varchar(320) | unique on `LOWER(email)` |
| `password_hash` | text | scrypt; never returned by the API |
| `role` | varchar(20) | `STUDENT` (default) or `ADMIN` |
| `status` | boolean | default `true` |
| `created_at`, `updated_at` | timestamptz | |

| `sessions` | Type | Notes |
|---|---|---|
| `id` | uuid, PK | the token's `sid` claim |
| `user_id` | uuid, FK → `users.id` | |
| `refresh_token_hash` | text, unique | |
| `persistent` | boolean | `true` when `keepLoggedIn` |
| `created_at`, `last_used_at`, `idle_expires_at` | timestamptz | |

Index `sessions_user_expiry_idx` on (`user_id`, `idle_expires_at`).

**Show** `diagrams/user-schema.md`, since removed from the repo in #113 and #117 (same content on [[D2 Diagrams]]); `services/user-service/src/database/prisma/schema.prisma`.

### 2c. How are credentials stored and managed?

**Facts**
- Passwords: scrypt (N=16384, r=8, p=1) with a 16-byte random salt per password; comparison uses `timingSafeEqual` (`services/user-service/src/auth/password.ts`).
- Login for an unknown email still runs a verification against a constant dummy hash (`auth-module.ts`).
- No password or hash appears in any API response [R3, P3].
- Refresh tokens: 32 random bytes; only the SHA-256 hash is stored (`auth/tokens.ts`). The token itself lives in an `HttpOnly` cookie with `Path=/api/auth` [L2].
- Changing a password requires the current one; wrong → 401 `INVALID_CURRENT_PASSWORD` [P8, P9].
- Signing key: `JWT_PRIVATE_KEY` is given to User Service only. `.env` is git-ignored.

**Team's answer**

_Team to answer — not yet written. Add it here or in the decision record._

## 3. Authentication and authorization

See also [[Authentication and Roles]] and [[User Service]].

### 3a. How are users authenticated?

**Facts**
- Token-based, issued by User Service itself; no third-party identity service.
- `POST /api/auth/login` returns an access token and sets the refresh cookie.
- Access token: Ed25519-signed JWT, sent as `Authorization: Bearer`, lifetime 15 minutes. Claims: `sub`, `sid`, `role`, `iat`, `exp`, `iss`, `aud` [L3].
- Refresh token: opaque, rotated on every refresh. A replayed old token gets 401 `INVALID_SESSION`; the current one keeps working [L6-L8].
- Cookie lifetime about 1 day, or about 30 days with `keepLoggedIn: true` [L5].
- Logout revokes the refresh session [L9]. Access tokens already issued stay valid until they expire.

**Show** `diagrams/auth-sequence.md`, since removed from the repo in #113 and #117 (same content on [[D2 Diagrams]]) (login and refresh).

### 3b. How is authorization enforced after authentication?

**Facts**
- Shared package `@campus-errand/auth` (`packages/auth`), used as Express middleware by each service.
- `authMiddleware` verifies signature, issuer, audience and expiry → 401 `MISSING_TOKEN` / `INVALID_TOKEN` / `TOKEN_EXPIRED` [P1, P2].
- `requireAdmin` reads `role` from the verified token claims → 403 `ADMIN_REQUIRED` [A1, W2].
- The gateway (`gateway/nginx.conf`) routes requests only; it does not check tokens or sessions.

**Author's statement** (verbatim, `decisions/0002-token-verification.md`, since removed from the repo in #113 and #117 (same content on [[D2 Design Decisions]]))
> As for token based auth, we decided to go with a common middleware for every service that they can use to verify whether they are admin or user and then also have the session auth by the api gateway, rather than make a call at the user service every time to reduce single point of failure.

**Difference between the statement and the code, for the team to settle**
- The statement places session authentication at the API gateway. In the code each service verifies the token itself; nginx does no authentication.

**Related facts the mentor may ask about**
- The role is read from the token, so a role or status change reaches a user's requests when their token is next issued (at most 15 minutes).
- `status` is not read at login, refresh or verification: a disabled account still logs in and its sessions keep working [A6, A11] (login resolved by #107: disabled accounts cannot log in).
- The D2 plan sketched an opaque session cookie with a validation endpoint (conflicts row 8).

**Team's answer** — the PDF asks you to justify why this approach suits FoC.

> As for token based auth, we decided to go with a common middleware for every service that they can use to verify whether they are admin or user and then also have the session auth by the api gateway, rather than make a call at the user service every time to reduce single point of failure.
>
> — Reallyeasy1, 2026-09-28 (the team's answer; recorded in the decision record linked above)

Note for the presenter: on `main` the gateway does not authenticate; each service verifies the token itself. The gateway model is PR #97, not yet merged.

### 3c. Live demonstration

| Step | Call | Expected |
|---|---|---|
| 1 | `POST /api/auth/login` wrong password | 401 `INVALID_CREDENTIALS` [L1] |
| 2 | `POST /api/auth/login` as `alice` | 200, access token, `Set-Cookie` HttpOnly [L2] |
| 3 | `GET /api/users/me` without a token | 401 `MISSING_TOKEN` [P1] |
| 4 | `GET /api/users/me` with alice's token | 200 profile [P3] |
| 5 | `GET /api/users/` with alice's token | 403 `ADMIN_REQUIRED` [A1] |
| 6 | `GET /api/users/` with admin's token | 200 user list [A2] |
| 7 | `POST /api/auth/refresh`, then replay the old cookie | 200, then 401 [L6, L7] |

Use the trailing slash on `/api/users/` through the gateway; without it nginx answers 301 [A0].

## 4. Integration with the Supplier Service

See also [[Supplier Service]].

**Facts**
- Supplier Service imports `@campus-errand/auth` and verifies the token locally with `JWT_PUBLIC_KEY`, `JWT_ISSUER` and `JWT_AUDIENCE`.
- It makes no call to User Service. `docker-compose.yml` gives it the public key only, not the private key.
- Reads (`GET`) have no auth middleware. Writes need a valid token with `role` = `ADMIN`.

**Show** `diagrams/auth-sequence.md`, since removed from the repo in #113 and #117 (same content on [[D2 Diagrams]]) (allowed / denied supplier action), then:

| Step | Call | Expected |
|---|---|---|
| 1 | `POST /api/suppliers` without a token | 401 `MISSING_TOKEN` [W1] |
| 2 | Same, alice's token | 403 `ADMIN_REQUIRED` [W2] |
| 3 | Same, admin's token | 201, `SUP-NNN` code [W4] |
| 4 | Same, admin's token with one character of the signature changed | 401 `INVALID_TOKEN` [W12] |

## 5. User profile management

### 5a. How are profile updates validated and protected?

**Facts**
- `PATCH /api/users/me` needs a valid token and acts on the user id in the token's `sub` claim. There is no user id in the path.
- Empty username → 400; taken username (case-insensitive) → 409 `DUPLICATE_USERNAME` [P6, P7].
- `PUT /api/users/me/password` verifies the current password first [P8].
- The password update uses a conditional `updateMany`, so it applies only if the stored hash is still the one that was verified.

### 5b. How are role, status and user ID protected?

**Facts**
- The endpoint accepts `username` only. A body containing `role`, `status`, `userId` or `email` is rejected with 400 `INVALID_INPUT` and nothing is changed [P5].
- Email cannot be changed after registration.
- The student app's Profile page shows Email, Role and Status as read-only [US8].

**Show** `PATCH /api/users/me` with `{"role":"ADMIN"}` as alice → 400, then `GET /api/users/me` → still `STUDENT`.

**Team's answer**

_Team to answer — not yet written. Add it here or in the decision record._

## 6. Role lifecycle and administration

See also the "Administrator lifecycle" section of [[Authentication and Roles]].

Promotion is implemented; the last-administrator cases are not guarded (conflicts row 18).

### 6a. How is the first administrator created?

**Facts**
- `services/user-service/src/database/seed.ts` creates or updates `admin` (`admin@nus.edu.sg`, `ADMIN`, `Password123!`).
- The container start command runs migrations, then the seed, then the service, so every boot resets the three seed accounts' username, role and password. The seed does not write `status`.
- Registration cannot create an `ADMIN`. An existing `ADMIN` can promote another user (6b).

**Author's statement** (verbatim, `decisions/0004-first-administrator.md`, since removed from the repo in #113 and #117 (same content on [[D2 Design Decisions]]))
> As for admin story, well we wanted to have an admin that everyone can log in to and is reproducible across different machines so we try and keep this consistent

**Team's answer** — the PDF asks how the process is controlled and secured.

> As for admin story, well we wanted to have an admin that everyone can log in to and is reproducible across different machines so we try and keep this consistent
>
> — Reallyeasy1, 2026-09-28 (the team's answer; recorded in the decision record linked above)

### 6b. How does a user get promoted?

**Facts**
- `PATCH /api/users/:id/toggle-role` is `ADMIN`-only and flips the target between `STUDENT` and `ADMIN`; the same call demotes [A3].
- The admin portal's Users page calls it, so a promotion needs no developer.
- The new role is in the target's access token from their next login or refresh.
- The seed puts the three seed accounts' roles back on every container boot.

**Team's answer** — the intended workflow.

_Team to answer — not yet written. Add it here or in the decision record._

### 6c. Edge cases

| Case in the PDF | What happens today |
|---|---|
| An administrator revokes their own privileges | Changing their own role is refused: 403 `SELF_ACTION_FORBIDDEN`. Disabling their own account through `toggle-status` is allowed [A8]. Deleting their own account through `DELETE /api/users/:id` is allowed. |
| The only administrator deletes or demotes their account | Demoting is refused by the own-id rule above. Deleting is allowed; no route counts the remaining admins, so the system can be left with no `ADMIN` until the next seed. The seeded admin also disabled itself while being the only `ADMIN` [A8]; because `status` is not enforced, the account could still log in [A6]. |
| Non-UUID id on the status route | 500 instead of 404 [A10]. |

**Team's answer** — intended behaviour for each case.

_Team to answer — not yet written. Add it here or in the decision record._
