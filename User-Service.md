<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced with main @ 7c43af1 (PR #162): documented deterministic UUIDs (20000000-0000-4000-8000-000000000001..3) for the three seeded accounts in seed.ts.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the author's 2026-10-21 sync with the parallel rewrite and refreshed to main @ 1bcd842: the outbox polling publisher is gone and user.registered is published by the debezium-user connector (PR #156; components, registration, start-up and shutdown diagrams, Events, Configuration, Tests), root .env loading and the lazy JWT key getters, prisma/schema.prisma and src/generated/prisma paths, the migrate and dev runners, generate:jwt-keys printing to stdout (PR #158), the Compose DATABASE_URL password, unit-test count 113.
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153): updated Compose DATABASE_URL to user_svc role, updated test:e2e:api command, and replaced removed docs/security.md link with [[Authentication and Roles]].
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added five more "How it works" subsections: profile and password change, deleting an account, account states, issuing and verifying a token, start-up / seed / shutdown (Mermaid sequence, state and flow diagrams with descriptions), drawn from services/user-service and packages/auth on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added a "How it works" section: component, registration, login/refresh/logout, session-lifecycle and last-admin-guard diagrams (Mermaid) with descriptions, drawn from services/user-service on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Verified every route, config key and behaviour against services/user-service on main @ 7f2d972 and updated what changed since 2026-09-30: RabbitMQ config, transactional outbox and the user.registered event, the optional username claim, last-admin guard (409 LAST_ADMIN_REQUIRED), disabled accounts refused at login and refresh, 400 for non-UUID ids, the outbox_events table, 4xx error shape without errorId, unit and integration tests. Replaced links to the deleted docs/services/, services/user-service/docs/ and docs/api/ files.
Author review: <to be completed by ngkhengyang>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/services/user-service.md, services/user-service/docs/api-reference.md and docs/api/user-service.yaml on main @ 43ce6f0. Facts as built; no rationale or design content.
Author review: <to be completed by ngkhengyang>
-->

# User Service

Port **8001**, database **`user_db`** (role `user_svc`), entry `services/user-service/src/index.ts`. Owns registration, login sessions, refresh-token rotation, logout, the authenticated user's profile and password, account deletion, the ADMIN-only user list, status toggle and role toggle, and writes the `user.registered` event to its outbox table, from where the `debezium-user` connector publishes it.

Sources of truth: the code (`src/auth/auth-routes.ts`, `src/users/user-routes.ts`), [[Authentication and Roles]], [`packages/auth/README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/auth/README.md), DTOs in [`packages/common-dtos/src/index.ts`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/common-dtos/src/index.ts), the connector in [`docker/debezium/user.properties`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docker/debezium/user.properties). The former `docs/services/user-service.md`, `services/user-service/docs/api-reference.md` and `docs/api/user-service.yaml` were removed by #113 / #117; the rest of `docs/` by #154.

## How it works

Diagrams drawn from the code on main @ 7c43af1.

### Components

```mermaid
flowchart LR
  C["Clients<br/>student app, admin portal"] --> APP["app.ts (Express, CORS, cookies)"]
  APP --> AR["auth/auth-routes.ts<br/>/api/auth/register, login, refresh, logout"]
  APP --> UR["users/user-routes.ts<br/>/api/users/* behind authMiddleware,<br/>requireAdmin on the admin routes"]
  AR --> AM["auth/auth-module.ts<br/>register, login, refresh, logout"]
  AM --> PW["auth/password.ts<br/>scrypt N=16384 r=8 p=1, 16-byte salt"]
  AM --> TK["auth/tokens.ts<br/>Ed25519 access token (15 min),<br/>32-byte refresh token, SHA-256 stored"]
  UR --> UM["users/user-module.ts<br/>profile, password, list, toggles, delete"]
  AM --> AREPO["persistence/auth-repository.ts<br/>users, sessions, outbox_events (one transaction)"]
  UM --> UREPO["persistence/user-repository.ts<br/>advisory lock (3219, 1) for admin changes"]
  AREPO --> DB[("user_db")]
  UREPO --> DB
  DB -. "logical replication (pgoutput),<br/>slot debezium_user" .-> DBZ["debezium-user container<br/>docker/debezium/user.properties<br/>Outbox Event Router"]
  DBZ --> MQ{{"campus.events<br/>routing key user.registered"}}
```

Only this service holds the Ed25519 private key; every other service verifies access tokens with the public key through `@campus-errand/auth`. The user-facing routes are split in two modules: `auth-module.ts` owns accounts and sessions, `user-module.ts` owns profiles and administration. Since PR #156 the service has no RabbitMQ client and no `@campus-errand/messaging` dependency: it only writes the `outbox_events` row, and the separate `debezium-user` container (`quay.io/debezium/server:2.7`) reads it from the PostgreSQL write-ahead log and publishes it.

### Registration and the welcome grant

```mermaid
sequenceDiagram
  actor U as Browser
  participant US as user-service
  participant DB as user_db
  participant DBZ as debezium-user
  participant MQ as campus.events
  participant CS as credit-service
  U->>US: POST /api/auth/register {username, email, password}
  US->>US: validate (1-50, valid email up to 320, 8-24), scrypt hash
  US->>DB: BEGIN, INSERT users, INSERT outbox_events (id = eventId, user.registered, PENDING), COMMIT
  alt the case-insensitive unique index rejects the row
    US-->>U: 409 DUPLICATE_EMAIL or DUPLICATE_USERNAME
  else created
    US-->>U: 201 { user } (no session: the client logs in next)
    DB-)DBZ: committed INSERT on public.outbox_events arrives through the replication slot
    DBZ->>MQ: publish the payload JSON with routing key = event_type (user.registered)
    MQ->>CS: credit-service.events
    CS->>CS: wallet with 100 available, credit_grants row, WELCOME_GRANT ledger entry
  end
  note over DB,DBZ: the connector does not write back: the row keeps status PENDING
```

The user row and its event are one transaction (`createUser` in `auth-repository.ts`), so a registration can never be committed without its event, and the integration test `admin-guard.integration.test.ts` checks both directions: the row exists with status `PENDING` when the 201 is returned, and a failing outbox insert rolls the account back. The HTTP response does not wait for the broker; publication happens later from the WAL. Seeded accounts are written straight into the table by the seed and get no event; the Credit Service seed creates their wallets instead.

### Login, refresh and logout

```mermaid
sequenceDiagram
  actor U as Browser
  participant US as user-service
  participant DB as user_db
  U->>US: POST /api/auth/login {email, password, keepLoggedIn?}
  US->>DB: DELETE idle-expired sessions
  US->>DB: SELECT user WHERE LOWER(email)
  US->>US: scrypt verify (against a dummy hash when the email is unknown, so timing does not leak)
  alt wrong email or password
    US-->>U: 401 INVALID_CREDENTIALS
  else status = false (checked after the password)
    US-->>U: 403 ACCOUNT_DISABLED
  else ok
    US->>DB: INSERT sessions (refresh_token_hash, persistent, idle_expires_at = now + 1 d, or + 30 d with keepLoggedIn)
    US-->>U: 200 accessToken (sub, sid, role, username, 15 min) + Set-Cookie refresh_token (HttpOnly, SameSite=Lax, Path=/api/auth)
  end
  U->>US: POST /api/auth/refresh (cookie)
  US->>DB: one transaction: find the session by hash, check idle expiry and user.status, store the new hash, push idle_expires_at forward
  alt unknown, already rotated, idle-expired, or the account is disabled
    US-->>U: 401 INVALID_SESSION (the live session is untouched)
  else rotated
    US-->>U: 200 new accessToken with the current role and username + rotated cookie
  end
  U->>US: POST /api/auth/logout (cookie)
  US->>DB: DELETE the session by hash
  US-->>U: 204, cookie cleared
```

### Session lifecycle

```mermaid
stateDiagram-v2
  [*] --> Active : login
  Active --> Active : refresh, token rotated, idle expiry pushed forward
  Active --> Revoked : logout, or the account is deleted (cascade)
  Active --> Expired : idle_expires_at passed (1 day, or 30 days with keepLoggedIn)
  Expired --> Removed : deleted at the next login or refresh of anyone
  Revoked --> [*]
  Removed --> [*]
  note right of Active
    A replayed, already-rotated refresh token
    gets 401 and does not revoke the session.
    A disabled account cannot refresh.
    Access tokens already issued stay valid
    until exp (15 min), even after logout.
  end note
```

### Last-admin guard

```mermaid
flowchart TD
  A["PATCH /:id/toggle-role, PATCH /:id/toggle-status, DELETE /api/users/:id"] --> L["BEGIN (ReadCommitted);<br/>SELECT pg_advisory_xact_lock(3219, 1)"]
  L --> F{"target user exists?"}
  F -- no --> NF["404 USER_NOT_FOUND"]
  F -- yes --> W{"which operation, which target?"}
  W -- "toggle-status on an enabled ADMIN" --> C1{"another enabled ADMIN exists?"}
  C1 -- no --> E1["409 LAST_ADMIN_REQUIRED<br/>The last enabled admin cannot be disabled"]
  C1 -- yes --> OK
  W -- "toggle-status on anyone else" --> OK
  W -- "toggle-role or DELETE on an ADMIN" --> C2{"count of role = ADMIN above 1?<br/>(disabled admins are counted: gap #109)"}
  C2 -- no --> E2["409 LAST_ADMIN_REQUIRED"]
  C2 -- yes --> OK
  W -- "toggle-role or DELETE on a STUDENT" --> OK["apply the change;<br/>COMMIT releases the lock"]
```

The advisory lock serialises every admin-membership change across all instances of the service, so two concurrent demotions cannot both pass the count check. `toggle-role` additionally refuses the caller's own id at the route layer (403 `SELF_ACTION_FORBIDDEN`) before any of this runs.

### Profile and password change

```mermaid
sequenceDiagram
  actor U as Browser
  participant R as users/user-routes.ts
  participant M as users/user-module.ts
  participant DB as user_db
  note over R: router.use(authMiddleware), every /api/users route needs a Bearer token
  U->>R: GET /api/users/me
  R->>M: getOwnProfile(userId from the token)
  M->>DB: SELECT users WHERE id
  alt row gone (account deleted after the token was issued)
    M-->>U: 404 USER_NOT_FOUND
  else
    M-->>U: 200 { user: userId, username, email, userRole, status }
  end
  U->>R: PATCH /api/users/me { username }
  R->>M: updateOwnProfile
  M->>M: body must have exactly one key, username, 1 to 50 characters after trim
  M->>DB: UPDATE users SET username WHERE id
  alt users_username_case_insensitive_uq fires (23505 or P2002)
    M-->>U: 409 DUPLICATE_USERNAME
  else updated
    M-->>U: 200 { user }
  end
  U->>R: PUT /api/users/me/password { currentPassword, newPassword }
  R->>M: changePassword
  M->>M: currentPassword must be a string, newPassword 8 to 24 characters
  M->>DB: SELECT users WHERE id
  M->>M: scrypt verify currentPassword against the stored hash
  alt mismatch
    M-->>U: 401 INVALID_CURRENT_PASSWORD
  else matches
    M->>M: scrypt hash newPassword
    M->>DB: UPDATE users SET password_hash = new WHERE id AND password_hash = the hash just verified
    alt 0 rows (the hash changed in between)
      M-->>U: 401 INVALID_CURRENT_PASSWORD
    else 1 row
      M-->>U: 204, sessions untouched
    end
  end
```

The profile is read-mostly: `PATCH /me` refuses any body that is not exactly `{ username }` (400 `INVALID_INPUT`, "Only username can be updated"), so email and role cannot change through this route. The password update in `user-repository.ts` (`updatePassword`) is a conditional `updateMany` on `id` and the `passwordHash` that was just verified; a concurrent change makes it match zero rows and the route answers the same 401 as a wrong password. Nothing touches the `sessions` table, so every other logged-in browser keeps refreshing after a password change (issue #79). Status codes come from `http/error-handler.ts`: `INVALID_INPUT` 400, `INVALID_CURRENT_PASSWORD` 401, `USER_NOT_FOUND` 404, `DUPLICATE_USERNAME` 409.

### Deleting an account

```mermaid
sequenceDiagram
  actor C as Caller
  participant R as users/user-routes.ts
  participant REPO as persistence/user-repository.ts
  participant DB as user_db
  C->>R: DELETE /api/users/:id (Bearer token)
  R->>R: router.param id: not a UUID, 400 INVALID_INPUT
  R->>R: requireSelfOrAdmin: role ADMIN, or token sub equals :id lower-cased
  alt STUDENT deleting someone else
    R-->>C: 403 FORBIDDEN, You can only delete your own account
  else allowed
    R->>REPO: deleteById(:id)
    REPO->>DB: BEGIN (ReadCommitted), SELECT pg_advisory_xact_lock(3219, 1)
    REPO->>DB: SELECT users WHERE id
    alt no row
      REPO-->>C: 404 USER_NOT_FOUND
    else target is an ADMIN and COUNT(role = ADMIN) is 1 or less
      REPO-->>C: 409 LAST_ADMIN_REQUIRED
    else
      REPO->>DB: DELETE users WHERE id, sessions removed by ON DELETE CASCADE, COMMIT
      alt the caller deleted their own account
        R-->>C: 204, Set-Cookie clears refresh_token
      else an admin deleted another user
        R-->>C: 204
      end
    end
  end
  note over C,DB: the deleted user's access token still verifies until exp (up to 15 min), then GET /me answers 404 and refresh 401 INVALID_SESSION
```

`requireSelfOrAdmin` is a middleware local to `user-routes.ts`: an `ADMIN` may delete anyone, a `STUDENT` only the id in their own token. The repository runs the delete under the same advisory lock as the role and status toggles (see the last-admin guard above), and `assertAdminRemains` counts every `ADMIN` row, enabled or not (gap #109), so the last admin cannot delete themselves either. The `sessions` relation is declared `onDelete: Cascade` in `schema.prisma`, which is what revokes the user's refresh tokens; the route only clears the cookie of the browser that made the request. There is no outbox row for a deletion: the other services keep their copies of the user id as a logical reference.

### Account states

```mermaid
stateDiagram-v2
  [*] --> StudentEnabled : POST /api/auth/register, or the seed (alice, bob)
  [*] --> AdminEnabled : the seed (admin)
  StudentEnabled --> AdminEnabled : PATCH /:id/toggle-role by another ADMIN
  AdminEnabled --> StudentEnabled : toggle-role, refused with 409 when it is the only ADMIN row, 403 SELF_ACTION_FORBIDDEN on own id
  StudentEnabled --> StudentDisabled : PATCH /:id/toggle-status
  StudentDisabled --> StudentEnabled : toggle-status
  AdminEnabled --> AdminDisabled : toggle-status, refused with 409 when no other enabled ADMIN exists
  AdminDisabled --> AdminEnabled : toggle-status
  StudentDisabled --> AdminDisabled : toggle-role
  AdminDisabled --> StudentDisabled : toggle-role, same last-admin count as above
  StudentEnabled --> Deleted : DELETE /:id by the owner or an ADMIN
  StudentDisabled --> Deleted : DELETE /:id
  AdminEnabled --> Deleted : DELETE /:id, refused with 409 when it is the only ADMIN row
  AdminDisabled --> Deleted : DELETE /:id, same rule
  Deleted --> [*]
  note right of StudentDisabled
    login 403 ACCOUNT_DISABLED (after the password check),
    refresh 401 INVALID_SESSION, the session row is kept.
    An access token already issued works until exp.
    The seed never changes status.
  end note
```

A user row has two independent flags, `role` (`STUDENT` or `ADMIN`) and `status` (`true` = enabled), each flipped by its own admin-only `PATCH` in `user-routes.ts`. Both toggles and the delete run through `withAdminMembershipLock` in `user-repository.ts`, so the counts in the guards are taken under the lock. Disabling does not delete sessions: `rotateSession` in `auth-repository.ts` returns `null` when `user.status` is false, which makes refresh fail with 401, and login refuses the account with 403 once the password has been verified. The seed updates `username`, `role` and `password_hash` of its three accounts on every boot but never `status`, so a disabled `admin@nus.edu.sg` stays disabled after a restart.

### Issuing and verifying a token

```mermaid
sequenceDiagram
  actor U as Browser
  participant US as user-service (auth/tokens.ts)
  participant SS as supplier-service (packages/auth)
  U->>US: POST /api/auth/login or /refresh
  US->>US: claims sub = user id, sid = session id, role, username (when known), iat = now, exp = iat + 900, iss, aud
  US->>US: header { alg EdDSA, typ JWT }, base64url(header).base64url(claims), Ed25519 sign with the private key
  US-->>U: accessToken (three base64url parts)
  U->>SS: POST /api/suppliers, Authorization: Bearer token
  SS->>SS: authMiddleware: regex Bearer token, none: 401 MISSING_TOKEN
  SS->>SS: verifyAccessToken with the public key
  alt not 3 non-empty parts, header not EdDSA JWT, bad signature, claim shape wrong, iss or aud differ, iat more than 60 s in the future
    SS-->>U: 401 INVALID_TOKEN
  else exp at or before now
    SS-->>U: 401 TOKEN_EXPIRED
  else valid
    SS->>SS: res.locals.auth = { userId, sessionId, role, username? }
    SS->>SS: requireAdmin: role is not ADMIN, 403 ADMIN_REQUIRED
    SS-->>U: 201
  end
```

`createTokenManager` in `auth/tokens.ts` reads `JWT_PRIVATE_KEY` as a 64-character Base64URL DER (PKCS8) Ed25519 key and refuses anything else at start-up; `readPublicKey` in `packages/auth` does the same for the 59-character SPKI public key, in every service including this one (the `/api/users` router verifies tokens with the public key too). Verification never contacts the User Service: signature, claim shape (`sub`, `sid`, `role` in `STUDENT` or `ADMIN`, optional `username` of 1 to 50 characters, integer `iat` and `exp`, string `iss` and `aud`), issuer, audience and expiry are all checked offline, and a token stays valid for its full 900 s (`JWT_ACCESS_TOKEN_TTL`, default `15m`) no matter what happens to the session or the account in between. `requireAdmin` is the only role check in the package; the per-route ownership rules live in each service.

### Start-up, seed and shutdown

```mermaid
flowchart TD
  CMD["container CMD: prisma migrate deploy --schema prisma/schema.prisma, then node dist/database/seed.js, then exec node dist/index.js<br/>(a migration or seed failure stops the container before the service starts)"] --> SEED
  subgraph SEED["seed.ts, every boot"]
    S1["scrypt hash of Password123!"] --> S2["for alice@u.nus.edu, bob@u.nus.edu (STUDENT), admin@nus.edu.sg (ADMIN):<br/>SELECT id WHERE LOWER(email)"]
    S2 --> S3{"row exists?"}
    S3 -- yes --> S4["UPDATE username, role, password_hash (status untouched)"]
    S3 -- no --> S5["INSERT the account with deterministic UUID 20000000-...-00000000000{1..3}"]
  end
  SEED --> CFG["config.ts: .env from the service folder, then the repo root;<br/>DATABASE_URL falls back to USER_DATABASE_URL;<br/>PORT 1 to 65535, TTLs parsed as Ns, Nm, Nh, Nd;<br/>JWT_PRIVATE_KEY and JWT_PUBLIC_KEY are getters, read when first used"]
  CFG --> WIRE["index.ts: Prisma client from src/database/client.ts (connects lazily on the first query),<br/>auth repository, user repository"]
  WIRE --> KEYS["createTokenManager reads JWT_PRIVATE_KEY (throws when unset or malformed),<br/>authMiddleware reads JWT_PUBLIC_KEY (same)"]
  KEYS --> LISTEN["app.listen(PORT 8001)"]
  LISTEN --> HC["Compose healthcheck: GET /ready every 5 s, 10 retries, start period 10 s"]
  HC --> READY{"/ready: probe query over users LEFT JOIN sessions LIMIT 0"}
  READY -- ok --> UP["200 READY; api-gateway, credit-service and debezium-user wait for this"]
  READY -- fails --> DOWN["503 NOT_READY, /health still answers UP"]
  SIG["SIGINT or SIGTERM (once)"] --> ST1["database.close(): prisma.$disconnect()"]
  ST1 --> ST2["server.close(): stop accepting, open requests finish"]
```

Anything that throws while `config.ts` or `index.ts` evaluates (a missing or malformed key, a bad `PORT` or TTL) ends the process before `listen`, so a broken configuration shows up as a container that never becomes healthy rather than a service that answers 500. The two JWT keys are getters on the frozen `config` object (`readRequiredKey` throws `JWT_PRIVATE_KEY is required` / `JWT_PUBLIC_KEY is required`), so they are checked when `createTokenManager` and `authMiddleware` are built in `index.ts`; a database-only script such as the seed can import `config` without them. The database is not contacted at start-up: Prisma opens its pool on the first query (the first request or `/ready` probe), and since PR #156 the service opens no broker connection at all. The shutdown handler in `index.ts` runs the two steps in order with no overall timeout; `init: true` in `docker-compose.yml` is what delivers the SIGTERM to `node` as PID 1.

## Run

```bash
docker compose up postgres rabbitmq -d
npm run db:generate --workspace=@campus-errand/user-service
npm run db:migrate  --workspace=@campus-errand/user-service   # scripts/prisma-migrate.mjs user dev; only after a schema change
npm run db:seed     --workspace=@campus-errand/user-service
npm run dev -w services/user-service                           # or: npm run dev -- user (scripts/dev.mjs)
docker compose up --no-deps -d debezium-user                   # only if user.registered must reach RabbitMQ on the host
```

`db:migrate` and `db:deploy` run `scripts/prisma-migrate.mjs`, which loads the service and root `.env` and takes the database URL from `DATABASE_URL`, else `USER_DATABASE_URL`, else the `user_svc` default below. In Docker the container runs `prisma migrate deploy --schema prisma/schema.prisma`, then the seed, then `exec node dist/index.js`. SIGINT / SIGTERM close the database, then the HTTP server. There is no `dev:user` root script any more (#151): `npm run dev` runs every workspace, `npm run dev:services` the five services, and a filter argument picks one.

## Configuration (`src/config.ts`)

`config.ts` loads `.env` from the service folder and then from the repository root (the single root `.env`; `.env.example` at the root is the reference, the per-service examples were removed by #125); when `DATABASE_URL` is unset it copies `USER_DATABASE_URL` into it.

| Variable | Used for | Default |
|---|---|---|
| `PORT` (or `USER_SERVICE_PORT`) | HTTP port | `8001` |
| `DATABASE_URL` (or `USER_DATABASE_URL`) | Prisma connection, passed to the client in `src/database/client.ts` | `postgresql://user_svc:user-service-dev@localhost:5432/user_db`; Compose: `postgresql://user_svc:user-service-dev@postgres:5432/user_db` |
| `JWT_PRIVATE_KEY` | Ed25519 access-token signing | required (read when the token manager is created) |
| `JWT_PUBLIC_KEY` | local access-token verification | required (read when the middleware is created) |
| `JWT_ISSUER` | `iss` claim | `friend-on-campus-user-service` |
| `JWT_AUDIENCE` | `aud` claim | `friend-on-campus-services` |
| `JWT_ACCESS_TOKEN_TTL` | access-token lifetime | `15m` |
| `JWT_REFRESH_TOKEN_TTL` | refresh-session idle lifetime | `1d` |
| `JWT_PERSISTENT_REFRESH_TOKEN_TTL` | idle lifetime with `keepLoggedIn` | `30d` |
| `CORS_ORIGIN` | browser origin allowed to call the service directly | `http://localhost:5173` |
| `NODE_ENV` | `production` makes the refresh cookie `Secure` | `development` |

`RABBITMQ_URL` and `EVENTS_EXCHANGE` were removed by #156; the broker settings now live in `docker/debezium/user.properties`. `npm run generate:jwt-keys` prints `JWT_PRIVATE_KEY=…` and `JWT_PUBLIC_KEY=…` to stdout (#158; no `--print` flag, no clipboard) for pasting into `.env`. Compose gives the private key to this service only.

## API

All paths are relative to the service; through the gateway they are the same paths on `http://localhost`. Both `/api/users` and `/api/users/` are routed by the gateway.

### Authentication

| Method and path | Auth | Body | Success | Errors |
|---|---|---|---|---|
| `POST /api/auth/register` | none | `username` (1–50 chars after trim), `email` (valid, ≤ 320), `password` (8–24 chars) | 201 `{ user }`; no session is created; a `user.registered` outbox row is written in the same transaction | 400 `INVALID_INPUT`; 409 `DUPLICATE_EMAIL`, `DUPLICATE_USERNAME` |
| `POST /api/auth/login` | none | `email`, `password`, optional `keepLoggedIn: true` | 200 `{ accessToken, accessTokenExpiresInSeconds: 900, user }` + `Set-Cookie: refresh_token` | 400 `INVALID_INPUT`; 401 `INVALID_CREDENTIALS`; 403 `ACCOUNT_DISABLED` (only after a correct password) |
| `POST /api/auth/refresh` | `refresh_token` cookie (or `refreshToken` in the body) | — | 200 `{ accessToken, accessTokenExpiresInSeconds }` + rotated cookie | 401 `INVALID_SESSION` (unknown, rotated, expired, or the account is disabled) |
| `POST /api/auth/logout` | refresh cookie or body | — | 204; the session is revoked and the cookie cleared | — |

Login response:

```json
{
  "success": true,
  "data": {
    "accessToken": "<signed-access-token>",
    "accessTokenExpiresInSeconds": 900,
    "user": { "userId": "95a7…", "username": "alice", "email": "alice@u.nus.edu", "userRole": "STUDENT", "status": true }
  }
}
```

Access-token claims: `sub`, `sid`, `role`, `username` (optional, added by #121), `iat`, `exp`, `iss`, `aud` (see [[Authentication and Roles]]). Cookie: `refresh_token=<opaque>; HttpOnly; SameSite=Lax; Path=/api/auth; Expires=<date>` (`Secure` in production). Cross-origin callers must send credentials for it to be stored.

### Profile (any valid access token)

Every `/api/users` route requires a token. A non-UUID `:id` is answered with 400 `INVALID_INPUT` before any handler runs.

| Method and path | Body | Success | Errors |
|---|---|---|---|
| `GET /api/users/me` | — | 200 `{ user }` | 404 `USER_NOT_FOUND` |
| `PATCH /api/users/me` | `{ "username": "…" }` only | 200 `{ user }` | 400 `INVALID_INPUT` when the body is empty, has any other field (`email`, `role`, `status`, `userId`, …) or an invalid value; 409 `DUPLICATE_USERNAME` |
| `PUT /api/users/me/password` | `{ currentPassword, newPassword }` | 204 | 400 `INVALID_INPUT`; 401 `INVALID_CURRENT_PASSWORD` |
| `DELETE /api/users/:id` | — | 204; sessions deleted by cascade; own id also clears the refresh cookie | 403 `FORBIDDEN` when a non-ADMIN sends another user's id; 404 `USER_NOT_FOUND`; 409 `LAST_ADMIN_REQUIRED` |

Email cannot be changed after registration.

### Administration (access token with `role: ADMIN`)

| Method and path | Success | Errors |
|---|---|---|
| `GET /api/users` | 200 `{ users: [ { userId, username, email, userRole, status } ] }`, ordered by username, not paginated (query parameters are ignored) | 403 `ADMIN_REQUIRED` |
| `PATCH /api/users/:id/toggle-status` | 200 `{ user }` with `status` flipped | 400 non-UUID id; 404 `USER_NOT_FOUND`; 409 `LAST_ADMIN_REQUIRED` when it would disable the last enabled admin |
| `PATCH /api/users/:id/toggle-role` | 200 `{ user }` with `userRole` flipped between `STUDENT` and `ADMIN` | 403 `SELF_ACTION_FORBIDDEN` on the caller's own id; 404 `USER_NOT_FOUND`; 409 `LAST_ADMIN_REQUIRED` |

There is no `GET /api/users/:id`.

### Service endpoints

`GET /health` (process up) and `GET /ready` (database reachable; 503 otherwise; the Compose healthcheck). Unknown routes return 404 `{ success: false, error: "Route not found" }`.

### Error shape

```json
{ "success": false, "error": "Administrator access is required", "code": "ADMIN_REQUIRED" }
```

A 500 is `{ success: false, error: "Internal server error", errorId }`, with the same id in the `X-Error-Id` header for log correlation. A malformed JSON body gives 400 `INVALID_JSON`; another body-parser client error gives its 4xx status with `INVALID_REQUEST`.

## Events

| Event | When | Payload |
|---|---|---|
| `user.registered` | every successful registration | `eventId`, `eventType`, `timestamp`, `userId`, `email`, `initialGrant: 100` |

Transactional outbox, published by change data capture (PR #156): `createUser` in `src/persistence/auth-repository.ts` inserts the user row and the `outbox_events` row (`id` = `eventId`, `event_type`, `payload` = the event JSON, `status` `PENDING`) in one transaction and nothing else in the service touches the table afterwards. The `debezium-user` container (`docker-compose.yml`, image `quay.io/debezium/server:2.7`, config `docker/debezium/user.properties`) does the publishing:

- Source: PostgreSQL logical replication with the `pgoutput` plugin (`postgres` runs with `wal_level=logical`), connecting to `user_db` as `postgres`, table `public.outbox_events`, replication slot `debezium_user`, publication `dbz_user_publication`, topic prefix `campus_user`. Offsets are kept in `/debezium/data/offsets.dat` on the `debezium_user_data` volume and flushed immediately (`offset.flush.interval.ms=0`). The initial snapshot reads only rows with `status = 'PENDING'`.
- Transform: the Debezium Outbox Event Router with `id` as event id and key, `event_type` as type, `payload` as the message body (`expand.json.payload=true`, so the broker receives the bare event JSON without a schema envelope), routed by `event_type` with `route.topic.regex=(.*)` and `replacement=$1`.
- Sink: RabbitMQ as the `user_service` account on vhost `campus`, exchange `campus.events`, routing key taken from the topic name, i.e. `user.registered`. That account may only write to `campus.events` with routing key `user.registered` (`docker/rabbitmq/definitions.json`).
- The connector never writes back to `user_db`: `status` stays `PENDING` and `retry_count` stays 0 for every row. Compose starts it after `postgres`, `rabbitmq` and `user-service` are healthy.

The Credit Service consumes the event (`creditRoutingKeys` in `services/credit-service/src/credits/events.ts`) and creates the wallet with the 100-credit `WELCOME_GRANT`. `scripts/uat/uat-cdc.mjs` (part of `npm run test:acceptance`) registers a user through the gateway and waits for that wallet. Seed accounts are written directly by the seed, without an event.

## Data

`prisma/schema.prisma` (client generated into `src/generated/prisma`, exported through `src/database/client.ts`), migrations `prisma/migrations/20260922170000_initial_user_service`, `20260923150000_add_user_status`, `20261003233000_add_outbox_events`. The container connects as the `user_svc` role, which owns `user_db` (`docker/postgres-init/01-init-databases.sql`); the Debezium connector connects as `postgres`.

| Table | Columns | Notes |
|---|---|---|
| `users` | `id` uuid PK, `username` varchar(50), `email` varchar(320), `password_hash` text, `role` varchar(20), `status` boolean, `created_at`, `updated_at` | `role` is `STUDENT` (default) or `ADMIN`; `status` defaults to true; expression indexes make `username` and `email` unique ignoring case |
| `sessions` | `id` uuid PK, `user_id` FK → users (cascade), `refresh_token_hash` text unique, `persistent` boolean, `created_at`, `last_used_at`, `idle_expires_at` | `id` is the token's `sid` claim; index on (`user_id`, `idle_expires_at`) |
| `outbox_events` | `id` uuid PK (= `eventId`), `event_type` varchar(50), `payload` text, `status` varchar(20) default `PENDING`, `retry_count` int, `created_at`, `updated_at` | index on (`status`, `created_at`); written once per registration, read by Debezium through the WAL, never updated |

Diagram: [[Data Model]].

## Security details

- Passwords: scrypt (N = 16384, r = 8, p = 1) with a 16-byte random salt; comparison with `timingSafeEqual`. Login for an unknown email still runs a verification against a dummy hash so timing does not reveal whether the email exists. No hash is ever returned.
- Refresh tokens: 32 random bytes; only the SHA-256 hash is stored. Rotation on every refresh; a replayed old token gets 401 and does not revoke the live session. Expired sessions are deleted at the next login or refresh.
- Password change uses a conditional update, so it applies only if the stored hash is still the one that was just verified. It does not revoke the user's other sessions (#79).
- Access tokens already issued stay valid until they expire (15 minutes), including after logout, a status change or a role change (decision recorded in #108). A refreshed token carries the user's current role and username.

## Behaviour worth knowing

- **Disabled accounts** (#107, #111): `status = false` is refused at login (403 `ACCOUNT_DISABLED`) and at refresh (401 `INVALID_SESSION`).
- **Last-admin guard** (#104, #111): `toggle-role`, `toggle-status` and `DELETE` run in a transaction under `pg_advisory_xact_lock(3219, 1)`. Demoting or deleting an ADMIN is refused when one or fewer users have role `ADMIN`; disabling an enabled ADMIN is refused when no other enabled ADMIN exists. All answer 409 `LAST_ADMIN_REQUIRED`.
- **Gap #109 (open):** the demote / delete count includes disabled admins, so the only *enabled* admin can still be demoted or deleted while a disabled admin exists.
- `toggle-role` refuses the caller's own id; `toggle-status` and `DELETE` do not compare the target with the caller (only the last-admin rules apply).
- The seed (`src/database/seed.ts`) creates or updates `alice`, `bob` (STUDENT) and `admin` (ADMIN) with deterministic UUIDs (`20000000-0000-4000-8000-000000000001`..`0003`, PR #162) and `Password123!` on every container boot; it writes username, role and password, not `status`.

## Tests

| Suite | Command | Covers |
|---|---|---|
| Unit, 113 tests (2026-10-21) | `npm run test:unit --workspace=@campus-errand/user-service` | `app`, `auth-module`, `password`, `tokens` (incl. the `username` claim), `user-module`, `validation`; in-memory repositories. The `outbox` and `publisher` suites were deleted with the polling publisher (#156) |
| Integration | `npm run test:integration --workspace=@campus-errand/user-service` | `admin-guard.integration.test.ts` against PostgreSQL (`ADMIN_GUARD_TEST_DATABASE_URL`): concurrent admin removal, last enabled admin, self-deletion session cleanup, refresh refused when disabled, registration commits its `user.registered` row (`PENDING`, `initialGrant` 100) before the 201 and rolls the account back when the outbox insert fails |
| D2 E2E | `npm run test:e2e:api` (`scripts/test-d2-e2e.ts`; the `test:d2` alias was removed) | Scenarios 1–4 |
| API UAT | `node scripts/uat/uat-d2-api.mjs` | H1–H2, R1–R5, L1–L10, P1–P9, A0–A11 |
| CDC UAT | `node scripts/uat/uat-cdc.mjs` (in `npm run test:acceptance`) | registration → wallet and `WELCOME_GRANT` through `debezium-user` |
| Postman | `tests/postman/` | folders 1–3 |

See [[Testing and Evidence]].
