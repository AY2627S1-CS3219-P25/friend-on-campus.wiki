<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced route table with main @ 7c43af1 (PRs #159, #165): added POST /api/orders/:id/unassign, optional courierContactNote on accept, preserved courierId on requester cancel, supplier /ready route, and gateway /api/health/<service>/(health|ready) proxy routes.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the author's 2026-10-21 sync with the parallel rewrite and refreshed to main @ 1bcd842: the fuller route notes (list filters and visibility rules, 202 + Location, PENDING cancel 409, expectedVersion, /ready semantics, the /images/ gateway path, gateway error rows), outbox rows published by Debezium rather than relays, admin-cancelled courier orders in the activity history (#157). Checked against each router on main.
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced route table with main @ 3fd1921 (PR #153): updated POST /api/orders (202 Accepted PENDING), GET /api/orders (requesterId/courierId filters and PENDING/REJECTED visibility), and removed POST /api/credits/escrow/reserve (now 403 at gateway / 404 on service).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Rewrote the route table to cover all five services on main @ 7f2d972, each route checked against its router (auth-routes.ts, user-routes.ts, supplierRoutes.ts, order.routes.ts, credits/routes.ts, notifications/routes.ts, ws/hub.ts); removed links to deleted docs/ paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Services

Every route of every service on main @ 7c43af1. Detail per service: [[User Service]], [[Supplier Service]], [[Order Service]], [[Credit Service]], [[Notification Service]]. Gateway mapping: [[Architecture]].

Auth column: **anonymous** = no token; **student** = any valid access token (role `STUDENT` or `ADMIN`); **admin** = access token with `role: ADMIN`. Through the gateway every path is the same on `http://localhost`.

| Service | Method | Path | Auth | Purpose |
|---|---|---|---|---|
| user :8001 | POST | `/api/auth/register` | anonymous | Create a STUDENT account; no session; writes the user row and a `user.registered` outbox row in one transaction (published by `debezium-user`) |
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
| order :8003 | GET | `/api/orders` | student | List; default `OPEN` and not expired (`ALL` when `requesterId` or `courierId` is given); `status` (`ALL` or a status), `campusZone`, `search` (code, item, drop-off, supplier name, requester or courier uuid), `requesterId`, `courierId` (admin or the matching user only, 403 otherwise), `page`, `limit` (≤ 100, default 50). Non-admins never see another user's `PENDING` or `REJECTED` rows |
| order | GET | `/api/orders/user/activity` | student | Caller's `{ requested, delivering, history }` (`REJECTED`, expired and, for a courier, cancelled rows—whether by requester or admin—land in `history`) |
| order | GET | `/api/orders/:id` | student | One order by uuid or `orderCode`; a `PENDING` or `REJECTED` order is returned only to its requester or an admin (403 otherwise) |
| order | POST | `/api/orders` | student | Create: supplier lookup, then `PENDING` order + `order.reservation.requested` outbox row in one transaction; **202** with the order and `Location: /api/orders/:id`; `durationMinutes` optional (30–1440, default 30); the Credit Service's answer moves it to `OPEN` or `REJECTED` |
| order | POST | `/api/orders/:id/accept` | student (not the requester) | `OPEN` → `ACCEPTED`; optional `courierContactNote` (≤ 255); one winner, others 409; expired 409; self-accept 400 |
| order | POST | `/api/orders/:id/unassign` | student (assigned courier) | `ACCEPTED` → `OPEN`, courier, `acceptedAt` and `courierContactNote` cleared; publishes no event |
| order | POST | `/api/orders/:id/pickup` | student (assigned courier) | `ACCEPTED` → `IN_TRANSIT` (`order.in_transit` emitted) |
| order | POST | `/api/orders/:id/deliver` | student (assigned courier) | `IN_TRANSIT` → `DELIVERED` |
| order | POST | `/api/orders/:id/complete` | student (requester) | `DELIVERED` → `COMPLETED`; `order.completed` settles the escrow |
| order | POST | `/api/orders/:id/cancel` | student (requester) | `OPEN` or `ACCEPTED` → `CANCELLED` (`courierId` kept); `order.cancelled` refunds the escrow; `PENDING` 409 |
| order | POST | `/api/orders/:id/admin/cancel` | admin | `OPEN`, `ACCEPTED`, `IN_TRANSIT` or `DELIVERED` → `CANCELLED`; needs `reason`; optional `expectedVersion`; `PENDING` 409 |
| order | POST | `/api/orders/:id/admin/complete` | admin | `DELIVERED` → `COMPLETED`; needs `reason` |
| order | POST | `/api/orders/:id/admin/unassign` | admin | `ACCEPTED` → `OPEN`, courier cleared; needs `reason`; publishes no event |
| credit :8004 | GET | `/api/credits/wallet` | student | Caller's wallet; 404 when none exists |
| credit | GET | `/api/credits/ledger` | student | Caller's transactions, newest first |
| credit | any | `/api/credits/escrow/*` | — | No route on the service (404); the gateway answers 403 for `/api/credits/escrow` before proxying. Reserve, settle and refund run only from events (`order.reservation.requested`, `order.completed`, `order.cancelled`, `order.expired`) |
| notification :8005 | GET | `/api/notifications` | student | Caller's notifications, newest first; `unread=true`, `page`, `limit` (1–100, default 20); includes `unreadCount` |
| notification | PATCH | `/api/notifications/:id/read` | student | Mark one of the caller's notifications read |
| notification | POST | `/api/notifications/read-all` | student | Mark all of the caller's notifications read |
| notification | WebSocket | `/` (gateway `/ws/`) | student (token in the first `AUTH` frame) | Live `NOTIFICATION` frames for the caller |
| user, supplier, order, credit, notification | GET | `/health`, `/ready` | anonymous | `/health`: process up (notification adds `activeWsClients` and the consumer state); `/ready`: database answers (`SELECT 1`) and, for order, credit and notification, the broker consumer is bound (503 `NOT_READY` otherwise) |
| gateway | GET | `/api/health/<service>/health`, `/api/health/<service>/ready` | anonymous | Proxies to `/health` and `/ready` of `user`, `supplier`, `order`, `credit`, `notification` |
| gateway | GET | `/images/<file>` | anonymous | Static supplier photos from `data/images/` (nginx `alias`, 7-day cache header); not a service route |

The Order Service also consumes `credit.reservation.succeeded` / `failed` and the Credit Service consumes `user.registered`, `order.reservation.requested`, `order.completed`, `order.cancelled` and `order.expired`; those are broker messages, not HTTP routes. No service publishes to the broker: the three outbox tables are published by the `debezium-user`, `debezium-order` and `debezium-credit` containers (see [[Architecture]] → Events and Transactional outbox).

## Error shape

| Source | Body |
|---|---|
| `@campus-errand/auth` middleware (all services that verify tokens) | `{ success: false, error, code }`; `MISSING_TOKEN`, `INVALID_TOKEN`, `TOKEN_EXPIRED` (401) |
| user-service | `{ success: false, error, code, errorId }`; e.g. `ADMIN_REQUIRED`, `FORBIDDEN`, `SELF_ACTION_FORBIDDEN` (403), `USER_NOT_FOUND` (404), `INVALID_INPUT`, `INVALID_JSON` (400), `DUPLICATE_USERNAME`, `DUPLICATE_EMAIL` (409), `LAST_ADMIN_REQUIRED` (409) |
| supplier, order, credit services | `{ success: false, error }` (supplier adds `duplicate` on 409; supplier admin denial uses `code: ADMIN_REQUIRED`; order admin denial is `403` "Administrator access is required") |
| notification-service | `{ success: false, error }`; `code: NOTIFICATION_NOT_FOUND` on 404 |
| gateway (nginx) | plain nginx `403` for `/api/credits/escrow`, `404` for unknown `/api` paths, `502` while an upstream container is restarting |
