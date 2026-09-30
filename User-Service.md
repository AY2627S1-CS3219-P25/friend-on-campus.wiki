<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/services/user-service.md, services/user-service/docs/api-reference.md and docs/api/user-service.yaml on main @ 43ce6f0. Facts as built; no rationale or design content.
Author review: <to be completed by ngkhengyang>
-->

# User Service

Port **8001**, database **`user_db`**, entry `services/user-service/src/index.ts`. Owns registration, login sessions, refresh-token rotation, logout, the authenticated user's profile and password, account deletion, and the ADMIN-only user list, status toggle and role toggle.

Sources of truth: [`docs/services/user-service.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/services/user-service.md), [`services/user-service/docs/api-reference.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/services/user-service/docs/api-reference.md) (every request and response in full), [`docs/api/user-service.yaml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/api/user-service.yaml).

## Run

```bash
npm run db:generate --workspace=@campus-errand/user-service
npm run db:migrate  --workspace=@campus-errand/user-service
npm run db:seed     --workspace=@campus-errand/user-service
npm run dev:user
```

In Docker the container start command runs `prisma migrate deploy`, then the seed, then the service.

## Configuration

| Variable | Used for | Default |
|---|---|---|
| `PORT` | HTTP port | `8001` |
| `DATABASE_URL` | Prisma connection | `postgresql://postgres:postgres@localhost:5432/user_db` |
| `JWT_PRIVATE_KEY` | Ed25519 access-token signing | required |
| `JWT_PUBLIC_KEY` | local access-token verification | required |
| `JWT_ISSUER` | `iss` claim | `friend-on-campus-user-service` |
| `JWT_AUDIENCE` | `aud` claim | `friend-on-campus-services` |
| `JWT_ACCESS_TOKEN_TTL` | access-token lifetime | `15m` |
| `JWT_REFRESH_TOKEN_TTL` | refresh-session idle lifetime | `1d` |
| `JWT_PERSISTENT_REFRESH_TOKEN_TTL` | idle lifetime with `keepLoggedIn` | `30d` |
| `CORS_ORIGIN` | browser origin allowed to call the service directly | `http://localhost:5173` |

`npm run generate:jwt-keys -- --print > .env` produces the key pair. The private key is given to this service only; `docker-compose.yml` passes the Supplier Service the public key.

## API

All paths are relative to the service; through the gateway they are the same paths on `http://localhost`. Through nginx, `GET /api/users` needs the trailing slash (`/api/users/`); without it nginx answers 301.

### Authentication

| Method and path | Auth | Body | Success | Errors |
|---|---|---|---|---|
| `POST /api/auth/register` | none | `username` (1–50 chars), `email` (valid, ≤ 320), `password` (8–24 chars) | 201 `{ user }`; no session is created | 400 `INVALID_INPUT`; 409 `DUPLICATE_EMAIL`, `DUPLICATE_USERNAME` |
| `POST /api/auth/login` | none | `email`, `password`, optional `keepLoggedIn: true` | 200 `{ accessToken, accessTokenExpiresInSeconds: 900, user }` + `Set-Cookie: refresh_token` | 400 `INVALID_INPUT`; 401 `INVALID_CREDENTIALS` |
| `POST /api/auth/refresh` | `refresh_token` cookie (or `refreshToken` in the body) | — | 200 `{ accessToken, accessTokenExpiresInSeconds }` + rotated cookie | 401 `INVALID_SESSION` |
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

Cookie: `refresh_token=<opaque>; HttpOnly; SameSite=Lax; Path=/api/auth; Expires=<date>` (`Secure` in production). Cross-origin callers must send credentials for it to be stored.

### Profile (any valid access token)

| Method and path | Body | Success | Errors |
|---|---|---|---|
| `GET /api/users/me` | — | 200 `{ user }` | 404 `USER_NOT_FOUND` |
| `PATCH /api/users/me` | `{ "username": "…" }` only | 200 `{ user }` | 400 `INVALID_INPUT` when the body is empty, has any other field (`email`, `role`, `status`, `userId`, …) or an invalid value; 409 `DUPLICATE_USERNAME` |
| `PUT /api/users/me/password` | `{ currentPassword, newPassword }` | 204 | 400 `INVALID_INPUT`; 401 `INVALID_CURRENT_PASSWORD` |
| `DELETE /api/users/:id` | — | 204; sessions deleted by cascade | 403 `FORBIDDEN` when a non-ADMIN sends another user's id; 404 `USER_NOT_FOUND` |

Email cannot be changed after registration.

### Administration (access token with `role: ADMIN`)

| Method and path | Success | Errors |
|---|---|---|
| `GET /api/users/` | 200 `{ users: [ { userId, username, email, userRole, status } ] }`, ordered by username, not paginated | 403 `ADMIN_REQUIRED` |
| `PATCH /api/users/:id/toggle-status` | 200 `{ user }` with `status` flipped | 404 `USER_NOT_FOUND`; 500 when `:id` is not a UUID |
| `PATCH /api/users/:id/toggle-role` | 200 `{ user }` with `userRole` flipped between `STUDENT` and `ADMIN` | 403 `SELF_ACTION_FORBIDDEN` on the caller's own id; 404 `USER_NOT_FOUND` |

There is no `GET /api/users/:id`. `PATCH /:id/admin` and `POST /:id/promote` were removed in PR #93.

### Service endpoints

`GET /health` (process up) and `GET /ready` (database reachable). Unknown routes return the 404 body `{ success: false, error: "Route not found" }`.

### Error shape

```json
{ "success": false, "error": "Administrator access is required", "code": "ADMIN_REQUIRED", "errorId": "1c5ccf08-…" }
```

`errorId` is also sent as the `X-Error-Id` header for log correlation. A malformed JSON body gives 400 `INVALID_JSON`; a non-object body gives 400 `INVALID_REQUEST`.

## Data

`src/database/prisma/schema.prisma`, migrations `20260922170000_initial_user_service` and `20260923150000_add_user_status`.

| Table | Columns | Notes |
|---|---|---|
| `users` | `id` uuid PK, `username` varchar(50), `email` varchar(320), `password_hash` text, `role` varchar(20), `status` boolean, `created_at`, `updated_at` | `role` is `STUDENT` (default) or `ADMIN`; `status` defaults to true; expression indexes make `username` and `email` unique ignoring case |
| `sessions` | `id` uuid PK, `user_id` FK → users (cascade), `refresh_token_hash` text unique, `persistent` boolean, `created_at`, `last_used_at`, `idle_expires_at` | `id` is the token's `sid` claim; index on (`user_id`, `idle_expires_at`) |

Diagram: [[Data Model]].

## Security details

- Passwords: scrypt (N = 16384, r = 8, p = 1) with a 16-byte random salt; comparison with `timingSafeEqual`. Login for an unknown email still runs a verification against a dummy hash so timing does not reveal whether the email exists. No hash is ever returned.
- Refresh tokens: 32 random bytes; only the SHA-256 hash is stored. Rotation on every refresh; a replayed old token gets 401 and does not revoke the live session.
- Password change uses a conditional update, so it applies only if the stored hash is still the one that was just verified.
- Access tokens already issued stay valid until they expire (15 minutes), including after logout, a status change or a role change. A refreshed token carries the user's current role.

## Behaviour worth knowing

- `status` is stored and returned but not read at login, refresh or token verification: a disabled account can still log in.
- `toggle-status` and `DELETE` do not compare the target with the caller or count remaining admins. `toggle-role` refuses only the caller's own id.
- The seed (`src/database/seed.ts`) creates or updates `alice`, `bob` (STUDENT) and `admin` (ADMIN), all with `Password123!`, on every container boot; it does not write `status`.

## Tests

- `npm run test:d2`: Scenarios 1–4 (registration, login and JWT claims, profile protection, user listing / status / role administration).
- `node scripts/uat/uat-d2-api.mjs`: checks R1–R5, L1–L10, P1–P9, A0–A11.
- `tests/postman/`: collection folders 1–3.

See [[Testing and Evidence]].
