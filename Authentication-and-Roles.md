<!--
AI Assistance Disclosure:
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
- **Signing key:** only the User Service holds `JWT_PRIVATE_KEY`. The other four services get `JWT_PUBLIC_KEY` and verify tokens themselves, offline, through the shared `@campus-errand/auth` package. The nginx gateway does not check tokens.

### Access-token claims

| Claim | Meaning |
|---|---|
| `sub` | user id |
| `sid` | id of the session (row in `sessions`) that issued the token |
| `role` | `STUDENT` or `ADMIN`, as stored when the token was issued |
| `username` | optional, 1–50 characters, the display name when issued (added by #121 for F5.1.1); tokens issued before #121 do not have it |
| `iat`, `exp` | Unix seconds; `exp = iat + 900` by default |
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

More: [`packages/auth/README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/auth/README.md), [`docs/security.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/security.md).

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
| order | List errands, read one, own activity, create an errand | 401 | yes | yes (no role check) |
| order | Accept an errand | 401 | yes, not your own (400) | yes, not your own (no role check) |
| order | Pick up, deliver | 401 | assigned courier only (403 otherwise) | assigned courier only |
| order | Complete, cancel | 401 | requester only (403 otherwise) | requester only |
| order | Admin cancel, complete, unassign (`/:id/admin/*`) | 401 | 403 | yes; `reason` required |
| credit | Own wallet and ledger | 401 | yes | yes |
| credit | `POST /api/credits/escrow/reserve` | **yes, no token** (#42) | yes | yes |
| notification | List own notifications, mark read, mark all read | 401 | yes; another user's id → 404 | yes |
| notification | WebSocket `/ws/` | closed 4401 | yes | yes |
| admin portal | Log in | — | refused (`FORBIDDEN_ROLE`) | yes |

The escrow reserve endpoint is meant for the Order Service; service-to-service authentication is not built (code comment in `credit-service/src/credits/routes.ts`, issue #42). Order routes enforce ownership in the repository transaction (requester, assigned courier). Only the `/:id/admin/*` routes check the role, so an ADMIN token can also create and accept errands.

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
