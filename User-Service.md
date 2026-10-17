<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Verified every route, config key and behaviour against services/user-service on main @ 7f2d972 and updated what changed since 2026-09-30: RabbitMQ config, transactional outbox and the user.registered event, the optional username claim, last-admin guard (409 LAST_ADMIN_REQUIRED), disabled accounts refused at login and refresh, 400 for non-UUID ids, the outbox_events table, 4xx error shape without errorId, unit and integration tests. Replaced links to the deleted docs/services/, services/user-service/docs/ and docs/api/ files.
Author review: <to be completed by ngkhengyang>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/services/user-service.md, services/user-service/docs/api-reference.md and docs/api/user-service.yaml on main @ 43ce6f0. Facts as built; no rationale or design content.
Author review: <to be completed by ngkhengyang>
-->

# User Service

Port **8001**, database **`user_db`**, entry `services/user-service/src/index.ts`. Owns registration, login sessions, refresh-token rotation, logout, the authenticated user's profile and password, account deletion, the ADMIN-only user list, status toggle and role toggle, and publishes `user.registered`.

Sources of truth: the code (`src/auth/auth-routes.ts`, `src/users/user-routes.ts`), [`docs/security.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/security.md), [`packages/auth/README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/auth/README.md), DTOs in [`packages/common-dtos/src/index.ts`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/common-dtos/src/index.ts). The former `docs/services/user-service.md`, `services/user-service/docs/api-reference.md` and `docs/api/user-service.yaml` were removed by #113 / #117.

## Run

```bash
docker compose up postgres rabbitmq -d
npm run db:generate --workspace=@campus-errand/user-service
npm run db:migrate  --workspace=@campus-errand/user-service   # prisma migrate dev; only after a schema change
npm run db:seed     --workspace=@campus-errand/user-service
npm run dev:user
```

In Docker the container runs `prisma migrate deploy`, then the seed, then `exec node dist/index.js`. SIGINT / SIGTERM stop the outbox relay, close the broker connection and the database, then the HTTP server.

## Configuration (`src/config.ts`)

| Variable | Used for | Default |
|---|---|---|
| `PORT` | HTTP port | `8001` |
| `DATABASE_URL` | Prisma connection (read by the Prisma schema) | Compose: `postgresql://postgres:postgres@postgres:5432/user_db` |
| `JWT_PRIVATE_KEY` | Ed25519 access-token signing | required |
| `JWT_PUBLIC_KEY` | local access-token verification | required |
| `JWT_ISSUER` | `iss` claim | `friend-on-campus-user-service` |
| `JWT_AUDIENCE` | `aud` claim | `friend-on-campus-services` |
| `JWT_ACCESS_TOKEN_TTL` | access-token lifetime | `15m` |
| `JWT_REFRESH_TOKEN_TTL` | refresh-session idle lifetime | `1d` |
| `JWT_PERSISTENT_REFRESH_TOKEN_TTL` | idle lifetime with `keepLoggedIn` | `30d` |
| `CORS_ORIGIN` | browser origin allowed to call the service directly | `http://localhost:5173` |
| `RABBITMQ_URL` | broker for `user.registered` | `amqp://user_service:user-service-dev@localhost:5672/campus` |
| `EVENTS_EXCHANGE` | exchange name | `campus.events` |
| `NODE_ENV` | `production` makes the refresh cookie `Secure` | `development` |

`npm run generate:jwt-keys -- --print > .env` produces the key pair. Compose gives the private key to this service only.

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

Transactional outbox (`src/messaging/outbox.ts`): the user row and the `outbox_events` row are inserted in one transaction. The relay is triggered right after registration and also polls every 2 s, 20 rows per batch. It publishes to `campus.events` with routing key `user.registered`, `persistent`, `mandatory`, `messageId = eventId`, and waits for the publisher confirm. A confirmed row becomes `DELIVERED`; a failed publish increments `retry_count` and leaves the row `PENDING`; an unparseable payload or unknown type becomes `FAILED`. The Credit Service consumes it and grants the welcome credits. Seed accounts are written directly by the seed, without an event.

## Data

`src/database/prisma/schema.prisma`, migrations `20260922170000_initial_user_service`, `20260923150000_add_user_status`, `20261003233000_add_outbox_events`.

| Table | Columns | Notes |
|---|---|---|
| `users` | `id` uuid PK, `username` varchar(50), `email` varchar(320), `password_hash` text, `role` varchar(20), `status` boolean, `created_at`, `updated_at` | `role` is `STUDENT` (default) or `ADMIN`; `status` defaults to true; expression indexes make `username` and `email` unique ignoring case |
| `sessions` | `id` uuid PK, `user_id` FK → users (cascade), `refresh_token_hash` text unique, `persistent` boolean, `created_at`, `last_used_at`, `idle_expires_at` | `id` is the token's `sid` claim; index on (`user_id`, `idle_expires_at`) |
| `outbox_events` | `id` uuid PK (= `eventId`), `event_type` varchar(50), `payload` text, `status` varchar(20) default `PENDING`, `retry_count` int, `created_at`, `updated_at` | index on (`status`, `created_at`) |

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
- The seed (`src/database/seed.ts`) creates or updates `alice`, `bob` (STUDENT) and `admin` (ADMIN), all with `Password123!`, on every container boot; it writes username, role and password, not `status`.

## Tests

| Suite | Command | Covers |
|---|---|---|
| Unit, 124 tests (2026-10-18) | `npm run test:unit --workspace=@campus-errand/user-service` | `app`, `auth-module`, `outbox`, `password`, `publisher`, `tokens` (incl. the `username` claim), `user-module`, `validation`; in-memory repositories |
| Integration | `npm run test:integration --workspace=@campus-errand/user-service` | `admin-guard.integration.test.ts` against PostgreSQL: concurrent admin removal, last enabled admin, self-deletion session cleanup, refresh refused when disabled |
| D2 E2E | `npm run test:d2` | Scenarios 1–4 |
| API UAT | `node scripts/uat/uat-d2-api.mjs` | H1–H2, R1–R5, L1–L10, P1–P9, A0–A11 |
| Postman | `tests/postman/` | folders 1–3 |

See [[Testing and Evidence]].
