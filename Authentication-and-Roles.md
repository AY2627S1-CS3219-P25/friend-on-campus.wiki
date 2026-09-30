<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Authentication and roles

## How a user is authenticated

- Token-based, issued by the User Service; no third-party identity provider.
- **Access token:** Ed25519-signed JWT, sent as `Authorization: Bearer`, valid 15 minutes. Claims: `sub`, `sid`, `role`, `iat`, `exp`, `iss`, `aud`.
- **Refresh token:** opaque, stored hashed in `sessions`, sent back in an HttpOnly cookie scoped to `/api/auth`. Rotated on every refresh; a replayed old cookie is refused. About 1 day, or 30 days with "keep me logged in".
- **Passwords:** scrypt with a per-password salt; never returned by any API.
- **Signing key:** only the User Service holds the private key. Every other service gets the public key and verifies tokens itself through the shared `@campus-errand/auth` middleware. The nginx gateway does not check tokens.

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

Full sequences with the error branches: [`docs/diagrams/auth-sequence.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/diagrams/auth-sequence.md).

## Roles

Two stored roles, `STUDENT` (every new registration) and `ADMIN`. A request without a token is a guest.

| Action | Guest | STUDENT | ADMIN |
|---|---|---|---|
| Register, log in, refresh, log out | yes | yes | yes |
| Read / edit own profile, change own password | 401 | yes | yes |
| List users, enable / disable an account | 401 | 403 | yes |
| Promote or demote a user | 401 | 403 | yes, except own id |
| Delete own account | 401 | yes | yes |
| Delete another user's account | 401 | 403 | yes |
| Browse and search suppliers | yes | yes | yes |
| Create, edit, toggle, delete suppliers | 401 | 403 | yes |
| Log in to the admin portal | — | refused | yes |

## Administrator lifecycle

- The first ADMIN is the seeded `admin@nus.edu.sg`, recreated on every container boot. Registration cannot create an ADMIN.
- An ADMIN promotes another user with `PATCH /api/users/:id/toggle-role` (the admin portal's Users page has the button). The new role is in the user's token from their next login or refresh.
- Not guarded today: an admin can disable or delete their own account, and nothing protects the last admin. A disabled account can still log in, because `status` is stored but not checked. These are recorded as open items in [`docs/requirements/conflicts.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/requirements/conflicts.md) row 18 and [`docs/d2-question-guide.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/d2-question-guide.md) section 6.

The reasoning behind these choices belongs to the team and is recorded in [`docs/decisions/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/decisions).
