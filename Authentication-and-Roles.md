<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced Authentication and Roles matrix to main @ 7c43af1 (added courier unassign POST /api/orders/:id/unassign under assigned-courier actions from PR #165).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the author's 2026-10-21 sync with the parallel rewrite and refreshed to main @ 1bcd842: order read-scoping rows split by rule with the file that checks each, the escrow route removal attributed to PR #124, the order-service ORDER_DEV_AUTH fallback, the PostgreSQL roles as created by 01-init-databases.sql (REVOKE CONNECT, database owners) and the RabbitMQ accounts as defined in definitions.json (no separate debezium user; the Debezium connectors use the owning service's account).
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153) after consolidating repository docs/security.md into the Wiki: updated order visibility and query filter authorization (PENDING/REJECTED visibility, requesterId/courierId filters), removed POST /api/credits/escrow/reserve (now 403 at gateway / 404 on service, resolving #42), and added the database and message-broker least-privilege isolation section.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Refreshed for main @ 7f2d972 from packages/auth/README.md, docs/security.md and the route and repository code of all five services: optional username claim and the principal fields, a role table covering user, supplier, order, credit and notification routes, session rules, disabled accounts, the last-admin guard and its gap #109. Replaced links to the deleted docs/diagrams/, docs/requirements/, docs/d2-question-guide.md and docs/decisions/.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Authentication and roles

## How a user is authenticated

- Token-based, issued by the User Service; no third-party identity provider.
- **Access token:** Ed25519 (EdDSA) signed JWT, sent as `Authorization: Bearer`, valid 15 minutes (`JWT_ACCESS_TOKEN_TTL`).
- **Refresh token:** 32 random bytes, opaque; only its SHA-256 hash is stored in `sessions`. Sent back in the `refresh_token` cookie: `HttpOnly`, `SameSite=Lax`, `Path=/api/auth`, `Secure` when `NODE_ENV=production`.
- **Passwords:** scrypt with a per-password salt; never returned by any API.
- **Signing key:** only the User Service holds `JWT_PRIVATE_KEY`. The other four services get `JWT_PUBLIC_KEY` and verify tokens themselves, offline, through the shared `@campus-errand/auth` package. The nginx gateway does not check tokens. `npm run generate:jwt-keys` prints a fresh pair to stdout for `.env` (#158).

### Access-token claims

| Claim | Meaning |
|---|---|
| `sub` | user id |
| `sid` | id of the session (row in `sessions`) that issued the token |
| `role` | `STUDENT` or `ADMIN`, as stored when the token was issued |
| `username` | optional, 1–50 characters, the display name when issued (added by #121 for F5.1.1); tokens issued before #121 do not have it |
| `iat`, `exp` | Unix seconds; `exp = iat + 900` by default; an `iat` more than 60 s in the future is rejected |
| `iss`, `aud` | must match `JWT_ISSUER` (`friend-on-campus-user-service`) and `JWT_AUDIENCE` (`friend-on-campus-services`) |

### What a route sees

`authMiddleware` verifies the signature, payload shape, expiry, issuer and audience, then sets `res.locals.auth`:

| Field | From |
|---|---|
| `userId` | `sub` |
| `sessionId` | `sid` |
| `role` | `role` |
| `username` | `username`, when present (order-service passes it into `order.accepted` / `in_transit` / `delivered` as `courierUsername`) |

| Middleware answer | When |
|---|---|
| 401 `MISSING_TOKEN` | no Bearer token |
| 401 `TOKEN_EXPIRED` | past `exp` |
| 401 `INVALID_TOKEN` | bad signature, claims, issuer or audience |
| 403 `ADMIN_REQUIRED` | `requireAdmin` and the role is not `ADMIN` |

The WebSocket hub uses the package's `verifyAccessToken` on the first frame (`{ type: 'AUTH', token }`): `AUTH_OK` on success, close code 4401 if no valid token arrives within 5 s or when the token reaches `exp`.

The Order Service has one development-only exception (`services/order-service/src/index.ts`): when `JWT_PUBLIC_KEY` is unset **and** `ORDER_DEV_AUTH=1` (or `true`), it trusts an `x-user-id` header (and `x-user-role`, default `STUDENT`) instead of a token and logs a warning; with `JWT_PUBLIC_KEY` unset and no `ORDER_DEV_AUTH` it refuses to start. Compose always sets the public key.

```mermaid
sequenceDiagram
  actor U as Browser
  participant US as user-service
  participant SS as supplier-service
  U->>US: POST /api/auth/login
  US-->>U: access token + refresh cookie
  U->>SS: POST /api/suppliers (Bearer token)
  SS->>SS: verify signature with the public key, read role
  alt STUDENT
    SS-->>U: 403 ADMIN_REQUIRED
  else ADMIN
    SS-->>U: 201
  end
```

More: [`packages/auth/README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/auth/README.md) and [[User Service]] ("Issuing and verifying a token").

## Sessions

| Rule | As built |
|---|---|
| Login | creates a session; idle lifetime 1 day, or 30 days with `keepLoggedIn: true` |
| Refresh | `POST /api/auth/refresh` rotates the refresh token and pushes the idle expiry forward; the new access token carries the user's current role and username |
| Replay | an already-rotated refresh token gets 401 `INVALID_SESSION`; the live session is not revoked |
| Logout | revokes that session and clears the cookie; the access token already issued stays valid until `exp` |
| Expired sessions | deleted at the next login or refresh |
| Account deletion | sessions deleted by cascade; deleting your own account also clears the cookie |
| Password change | applies only if the stored hash is still the one just verified; other sessions are **not** revoked (#79) |
| Disabled account | login refused with 403 `ACCOUNT_DISABLED` (checked after the password, #107); refresh refused with 401 `INVALID_SESSION` (#111); an access token already issued keeps working until it expires (decision recorded in #108) |
| Role change | takes effect in the user's token at their next login or refresh |

## Roles

Two stored roles, `STUDENT` (every new registration) and `ADMIN`. A request without a token is a guest.

| Service | Action | Guest | STUDENT | ADMIN |
|---|---|---|---|---|
| user | Register, log in, refresh, log out | yes | yes | yes |
| user | Read / edit own profile (username only), change own password | 401 | yes | yes |
| user | List users, enable / disable an account | 401 | 403 | yes; last enabled admin cannot be disabled (409) |
| user | Promote or demote a user (`toggle-role`) | 401 | 403 | yes, except own id (403 `SELF_ACTION_FORBIDDEN`); last admin cannot be demoted (409) |
| user | Delete own account | 401 | yes | yes; not the last admin (409) |
| user | Delete another user's account | 401 | 403 `FORBIDDEN` | yes; not the last admin (409) |
| supplier | Browse, search, read one supplier | yes | yes | yes |
| supplier | Create, edit, toggle, delete suppliers | 401 | 403 | yes |
| order | List errands (`GET /api/orders`), own activity, create an errand (`202 PENDING`) | 401 | yes; the list shows `PENDING` / `REJECTED` rows only when they are the caller's own | yes (no role check); sees every `PENDING` / `REJECTED` row |
| order | Filter the list by `requesterId` or `courierId` | 401 | only with the caller's own id (403 otherwise) | any id |
| order | Read one errand (`GET /api/orders/:id`) | 401 | yes; a `PENDING` or `REJECTED` order of another requester → 403 | yes |
| order | Accept an errand | 401 | yes, not your own (400) | yes, not your own (no role check) |
| order | Pick up, deliver, unassign (`POST /:id/unassign`) | 401 | assigned courier only (403 otherwise) | assigned courier only |
| order | Complete, cancel | 401 | requester only (403 otherwise) | requester only |
| order | Admin cancel, complete, unassign (`/:id/admin/*`) | 401 | 403 | yes; `reason` required |
| credit | Own wallet and ledger (`GET /api/credits/wallet`, `GET /api/credits/ledger`) | 401 | yes | yes |
| credit | `/api/credits/escrow/*` | 403 at the gateway (`gateway/nginx.conf`), 404 on the service: no HTTP escrow route exists since PR #124 (issue #42 closed); reserve, settle and refund happen only through RabbitMQ events | same | same |
| notification | List own notifications, mark read, mark all read | 401 | yes; another user's id → 404 | yes |
| notification | WebSocket `/ws/` | closed 4401 | yes | yes |
| admin portal | Log in | — | refused (`FORBIDDEN_ROLE`) | yes |

Escrow reservation, settlement and refunds are driven over RabbitMQ (`order.reservation.requested`, `order.completed`, `order.cancelled`, `order.expired`); the Credit Service's only HTTP routes are the two authenticated reads above. Order routes enforce ownership in the repository transaction (requester, assigned courier). The `requesterId` / `courierId` filter check and the `GET /:id` check for `PENDING` / `REJECTED` orders (PR #153) are in `order.routes.ts` against `res.locals.auth`; the list's `PENDING` / `REJECTED` visibility is applied by `listOrders` in `order.repository.ts` from the `viewerId` and `isAdmin` the route passes in. Only the `/:id/admin/*` routes and those cross-user checks look at the role, so an `ADMIN` token can also create and accept errands.

## Database and message-broker least-privilege isolation

- **PostgreSQL roles (`docker/postgres-init/01-init-databases.sql`, PR #124, simplified by #152):** each service has its own login role, `user_svc`, `supplier_svc`, `order_svc`, `credit_svc`, `notification_svc`, created as the owner of its database (`CREATE DATABASE … OWNER …`), and `REVOKE CONNECT ON DATABASE … FROM PUBLIC` is applied to all five databases. The `DATABASE_URL` of every service container in `docker-compose.yml` uses that role, so a service cannot open another service's database. The three Debezium connectors (`docker/debezium/*.properties`) connect to their source database as `postgres`.
- **RabbitMQ accounts (`docker/rabbitmq/definitions.json`):** one account per service on vhost `campus`, `user_service`, `order_service`, `credit_service`, `notification_service` (plus `campus_admin` with full rights, the dashboard login, and `credit_test`, limited to `credit-test.*` resources), each with `configure`, `write` and `read` regex permissions limited to `campus.events` (and `campus.events.dlx` for credit) and its own `<service>.events` queue and DLQ, and topic permissions on `campus.events` limited to the routing keys it publishes or consumes. There is no separate Debezium user: `debezium-user`, `debezium-order` and `debezium-credit` publish as `user_service`, `order_service` and `credit_service`. Since PR #156 the User Service itself opens no broker connection; `user_service` (write `campus.events`, topic `^user\.registered$` only) is used by its connector.

## Administrator lifecycle

- The first ADMIN is the seeded `admin@nus.edu.sg`; the seed resets its role to `ADMIN` and its password on every container boot. Registration always creates a `STUDENT`.
- An ADMIN promotes or demotes another user with `PATCH /api/users/:id/toggle-role` (the admin portal's Users page has the buttons).
- **Last-admin guard** (`user-service/src/persistence/user-repository.ts`, #104 and #111): role changes, status changes and deletions run in one transaction under a PostgreSQL advisory lock (`pg_advisory_xact_lock(3219, 1)`), and answer 409 `LAST_ADMIN_REQUIRED` when:

  | Operation | Refused when |
  |---|---|
  | demote (`toggle-role`) or delete an ADMIN | the number of users with role `ADMIN` is 1 or less |
  | disable (`toggle-status`) an enabled ADMIN | no *other enabled* ADMIN exists |

- **Known gap (#109, open):** the demote and delete check counts `ADMIN` roles, including disabled admins. With one enabled and one disabled admin, the enabled one can be demoted or deleted, leaving no admin who can log in.
- An admin can disable their own account while another enabled admin exists, and can delete their own account while another admin exists; the portal then clears its session.

Decisions behind these rules belong to the team: see [[Decisions and Open Questions]] and [[D2 Design Decisions]].
