<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced route table with main @ 3fd1921 (PR #153): updated POST /api/orders (202 Accepted PENDING), GET /api/orders (requesterId/courierId filters and PENDING/REJECTED visibility), POST /api/orders/:id/pickup (PICKED_UP), and removed POST /api/credits/escrow/reserve (now 403 at gateway / 404 on service).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Rewrote the route table to cover all five services on main @ 7f2d972, each route checked against its router (auth-routes.ts, user-routes.ts, supplierRoutes.ts, order.routes.ts, credits/routes.ts, notifications/routes.ts, ws/hub.ts); removed links to deleted docs/ paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Services

Every route of every service on main @ 3fd1921. Detail per service: [[User Service]], [[Supplier Service]], [[Order Service]], [[Credit Service]], [[Notification Service]]. Gateway mapping: [[Architecture]].

Auth column: **anonymous** = no token; **student** = any valid access token (role `STUDENT` or `ADMIN`); **admin** = access token with `role: ADMIN`. Through the gateway every path is the same on `http://localhost`.

| Service | Method | Path | Auth | Purpose |
|---|---|---|---|---|
| user :8001 | POST | `/api/auth/register` | anonymous | Create a STUDENT account; no session; writes `user.registered` to the outbox |
| user | POST | `/api/auth/login` | anonymous | Access token in the body, refresh token in an HttpOnly cookie; disabled accounts refused |
| user | POST | `/api/auth/refresh` | anonymous (refresh cookie) | Rotate the refresh token, return a new access token |
| user | POST | `/api/auth/logout` | anonymous (refresh cookie) | Revoke that session, clear the cookie |
| user | GET | `/api/users/me` | student | Own profile |
| user | PATCH | `/api/users/me` | student | Change own username only |
| user | PUT | `/api/users/me/password` | student | Change own password; needs the current one |
| user | GET | `/api/users` | admin | All users, ordered by username |
| user | PATCH | `/api/users/:id/toggle-status` | admin | Enable or disable an account |
| user | PATCH | `/api/users/:id/toggle-role` | admin | STUDENT ↔ ADMIN; own id refused |
| user | DELETE | `/api/users/:id` | student (own id) or admin | Delete the account and its sessions |
| supplier :8002 | GET | `/api/suppliers` | anonymous | List; `search`, `campusZone`, `category`, `isActive`, `sortBy`, `sortOrder`, `page`, `limit` |
| supplier | GET | `/api/suppliers/:id` | anonymous | One supplier by uuid or `supplierCode` |
| supplier | POST | `/api/suppliers` | admin | Create; 409 on a duplicate name + category + building + floor |
| supplier | PUT | `/api/suppliers/:id` | admin | Update any subset of fields |
| supplier | PATCH | `/api/suppliers/:id/toggle` | admin | Flip `isActive` |
| supplier | DELETE | `/api/suppliers/:id` | admin | Soft delete; `?permanent=true` removes the row |
| order :8003 | GET | `/api/orders` | student | List; default `OPEN` and not expired; `status` (`ALL` or a status), `campusZone`, `search`, `requesterId`, `courierId`, `page`, `limit` (≤ 100, default 50). `PENDING`/`REJECTED` orders and other users' `requesterId`/`courierId` filters require `ADMIN` or matching caller |
| order | GET | `/api/orders/user/activity` | student | Caller's `{ requested, delivering, history }` |
| order | GET | `/api/orders/:id` | student | One order by uuid or `orderCode` (`PENDING`/`REJECTED` visible only to requester or `ADMIN`) |
| order | POST | `/api/orders` | student | Create (`202 Accepted`): supplier lookup, inserts `PENDING` order + `order.reservation.requested` outbox event |
| order | POST | `/api/orders/:id/accept` | student (not the requester) | `OPEN` → `ACCEPTED`; one winner, others 409 |
| order | POST | `/api/orders/:id/pickup` | student (assigned courier) | `ACCEPTED` → `PICKED_UP` (`order.in_transit` emitted) |
| order | POST | `/api/orders/:id/deliver` | student (assigned courier) | `PICKED_UP` (`IN_TRANSIT`) → `DELIVERED` |
| order | POST | `/api/orders/:id/complete` | student (requester) | `DELIVERED` → `COMPLETED`; `order.completed` settles the escrow |
| order | POST | `/api/orders/:id/cancel` | student (requester) | `OPEN` or `ACCEPTED` → `CANCELLED`; `order.cancelled` refunds the escrow |
| order | POST | `/api/orders/:id/admin/cancel` | admin | Any non-terminal state (`OPEN`, `ACCEPTED`, `PICKED_UP`/`IN_TRANSIT`, `DELIVERED`) → `CANCELLED`; needs `reason` |
| order | POST | `/api/orders/:id/admin/complete` | admin | `DELIVERED` → `COMPLETED`; needs `reason` |
| order | POST | `/api/orders/:id/admin/unassign` | admin | `ACCEPTED` → `OPEN`, courier cleared; needs `reason`; publishes no event |
| credit :8004 | GET | `/api/credits/wallet` | student | Caller's wallet; 404 when none exists |
| credit | GET | `/api/credits/ledger` | student | Caller's transactions, newest first |
| notification :8005 | GET | `/api/notifications` | student | Caller's notifications, newest first; `unread=true`, `page`, `limit` (1–100, default 20); includes `unreadCount` |
| notification | PATCH | `/api/notifications/:id/read` | student | Mark one of the caller's notifications read |
| notification | POST | `/api/notifications/read-all` | student | Mark all of the caller's notifications read |
| notification | WebSocket | `/` (gateway `/ws/`) | student (token in the first `AUTH` frame) | Live `NOTIFICATION` frames for the caller |
| user, order, credit, notification | GET | `/health`, `/ready` | anonymous | Process up; `/ready` checks the database (and, for order, credit and notification, the broker consumer) |
| supplier | GET | `/health` | anonymous | Process up |

Credit escrow reservation, settlement, and refund have no HTTP routes (`POST /api/credits/escrow/reserve` returns `403` at the gateway and `404` on the Credit Service); they happen only from `order.reservation.requested`, `order.completed`, `order.cancelled` and `order.expired` events.

## Error shape

| Source | Body |
|---|---|
| `@campus-errand/auth` middleware (all services that verify tokens) | `{ success: false, error, code }`; `MISSING_TOKEN`, `INVALID_TOKEN`, `TOKEN_EXPIRED` (401) |
| user-service | `{ success: false, error, code, errorId }`; e.g. `ADMIN_REQUIRED`, `FORBIDDEN`, `SELF_ACTION_FORBIDDEN` (403), `USER_NOT_FOUND` (404), `INVALID_INPUT`, `INVALID_JSON` (400), `DUPLICATE_USERNAME`, `DUPLICATE_EMAIL` (409) |
| supplier, order, credit services | `{ success: false, error }` (supplier adds `duplicate` on 409; supplier admin denial uses `code: ADMIN_REQUIRED`) |
| notification-service | `{ success: false, error }`; `code: NOTIFICATION_NOT_FOUND` on 404 |
