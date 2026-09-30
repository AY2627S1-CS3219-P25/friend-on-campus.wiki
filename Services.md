<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Services

One-table view of every route. Detail per service: [[User Service]], [[Supplier Service]], [[Mock Services]]. Repository pages: [`docs/services/user-service.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/services/user-service.md), [`docs/services/supplier-service.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/services/supplier-service.md). Contracts: [`docs/api/user-service.yaml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/api/user-service.yaml), [`docs/api/supplier-service.yaml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/api/supplier-service.yaml).

## User Service (:8001, `user_db`)

| Method and path | Who | Result |
|---|---|---|
| `POST /api/auth/register` | anyone | Creates a STUDENT account; no session |
| `POST /api/auth/login` | anyone | Access token in the body, refresh token in an HttpOnly cookie |
| `POST /api/auth/refresh` | refresh cookie | Rotates the refresh token, returns a new access token |
| `POST /api/auth/logout` | refresh cookie | Revokes that session |
| `GET /api/users/me` | any token | Own profile |
| `PATCH /api/users/me` | any token | Change username only; `role`, `status`, `userId`, `email` in the body → 400 |
| `PUT /api/users/me/password` | any token | Needs the current password |
| `GET /api/users/` | ADMIN | All users |
| `PATCH /api/users/:id/toggle-status` | ADMIN | Enable / disable an account |
| `PATCH /api/users/:id/toggle-role` | ADMIN | STUDENT ↔ ADMIN; own id refused (403) |
| `DELETE /api/users/:id` | own id, or ADMIN | Deletes the account and its sessions |

Data: `users` (uuid, username, email, scrypt password hash, role, status) and `sessions` (refresh-token hash, idle expiry). Usernames and emails are unique ignoring case. Diagram: [`docs/diagrams/user-schema.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/diagrams/user-schema.md).

## Supplier Service (:8002, `supplier_db`)

| Method and path | Who | Result |
|---|---|---|
| `GET /api/suppliers` | anyone | List; `search`, `campusZone`, `category`, `isActive`, `sortBy`, `sortOrder`, `page`, `limit` |
| `GET /api/suppliers/:id` | anyone | By uuid or by `supplierCode` (`SUP-007`) |
| `POST /api/suppliers` | ADMIN | Requires name, campusZone, exactLocation, category, building, floor; 409 if name + category + building + floor already exist |
| `PUT /api/suppliers/:id` | ADMIN | Any subset of fields; same 409 rule; 400 on a blank required field |
| `PATCH /api/suppliers/:id/toggle` | ADMIN | Flip `isActive` |
| `DELETE /api/suppliers/:id` | ADMIN | Soft delete; `?permanent=true` removes the row |

Data: one `suppliers` table (code, name, campus zone, exact location, category, building, floor, coordinates, opening hours, image, active flag). Diagram: [`docs/diagrams/supplier-schema.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/diagrams/supplier-schema.md).

## Order, Credit, Notification (:8003–:8005)

In-memory mocks from the starter template. Their intended responsibilities are in [`docs/services/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/services) and D1; nothing there is persisted or authenticated yet.

## Error shape

Every error is `{ success: false, error, code, errorId }`. Common codes: `MISSING_TOKEN`, `INVALID_TOKEN`, `TOKEN_EXPIRED` (401), `ADMIN_REQUIRED`, `FORBIDDEN`, `SELF_ACTION_FORBIDDEN` (403), `USER_NOT_FOUND` (404), `INVALID_INPUT`, `INVALID_JSON` (400), `DUPLICATE_USERNAME`, `DUPLICATE_EMAIL` (409).
