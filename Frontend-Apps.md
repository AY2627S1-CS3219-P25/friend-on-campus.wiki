<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Refreshed for main @ 7f2d972 from apps/student-app/src/App.tsx and src/notifications/*, apps/admin-portal/src/App.tsx, both apps' vite.config.ts, nginx.conf and Dockerfile: student tabs (feed, post, spots, tasks, alerts, profile) and which of them call a real API, the bell and Alerts board, wallet and escrow in the header; admin portal pages incl. Users and Orders with admin cancel / complete / unassign; how each app reaches the API in Compose and on the host. Removed the link to the deleted docs/architecture/overview.md.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/architecture/overview.md, the apps' vite.config.ts files and the D2 UAT browser checks on main @ 43ce6f0. Facts as built; no design content.
Author review: <to be completed by Reallyeasy1>
-->

# Frontend apps

Two React + Vite + Tailwind apps, each a single `src/App.tsx` without a router (student-app 1703 lines plus `src/notifications/`, admin-portal 3855 lines on main @ 7f2d972). Both call the APIs with relative `/api/...` paths and send the access token as `Authorization: Bearer <jwt>`. A shared `authFetch` wrapper calls `POST /api/auth/refresh` on a 401 and retries the request once.

## How the apps reach the API

| Where | Student app | Admin portal |
|---|---|---|
| Compose | built static assets served by nginx on :5173; its `nginx.conf` proxies `/api` and `/ws/` to the gateway (`api-gateway:80`) and `/admin/` to the admin portal | built static assets served by nginx on :5174 under `/admin/` (Vite `base: '/admin/'`); `/api` proxied to the gateway; `/` redirects to `/admin/` |
| Through the gateway | http://localhost/ | http://localhost/admin/ |
| Host (`npm run dev:student` / `dev:admin`) | Vite dev server proxies `/api/auth`, `/api/users` → :8001, `/api/suppliers` → :8002, `/api/credits` → :8004, `/api/notifications` and `/ws` → :8005, `/admin` → :5174, other `/api` → :8002 | Vite proxies `/api/auth`, `/api/users` → :8001, `/api/suppliers` → :8002, `/api/orders` → :8003, other `/api` → :8002 |

On the host, `GATEWAY_URL` sends every proxied path to the gateway instead (variables on [[Deployment and Configuration]]). `VITE_SHOW_WS_STATUS` is a student-app build argument (default `true`); `false` hides the "WS Hub" status line.

## Student app (`apps/student-app`, :5173)

Mobile-first UI for requesters and couriers: a bottom tab bar at phone width, a top navigation bar at desktop width.

### Header

| Element | Source |
|---|---|
| Available credits (`<n> C`) and `Escrow: <n> C Held` | `GET /api/credits/wallet` |
| Bell with unread badge (`9+` above nine); opens Alerts | `GET /api/notifications` and the WebSocket |
| `WS Hub: <status>` line | socket state; hidden when built with `VITE_SHOW_WS_STATUS=false` |

### Tabs

| Tab | Shows | API |
|---|---|---|
| Login / Sign up gate | Log In (email, password, "Keep me logged in" for the 30-day session) and Sign Up (auto-login on success); error box with code and message. Any role is let in. On load a silent `POST /api/auth/refresh` restores the session. | `/api/auth/login`, `/register`, `/refresh` |
| Feed (Errand Feed) | errand cards filtered by campus zone, with an "Accept Errand" button | **none**: sample errands held in app state; Accept changes the card locally |
| Post (Post New Errand) | form: supplier from the live directory (active suppliers only), item description, drop-off spot, notes, reward; checks the reward against available credits | **none** for the errand: "Preview Errand" adds a local card ("preview created. No credits reserved.") |
| Spots | live supplier directory with search; a built-in list is shown only if the call fails | `GET /api/suppliers` |
| Tasks (My Active Tasks) | the local errands where the user is requester or courier | **none** |
| Alerts | the notification board (below) | `/api/notifications`, `/ws/` |
| Profile | Profile Info (user id, username, email, role, status; only username editable), Delete Account, Credit Wallet & Ledger (available, held in escrow, total earned, recent ledger transactions: welcome grant, escrow hold, settlement, refund), log out | `GET` / `PATCH /api/users/me`, `DELETE /api/users/:id`, `GET /api/credits/wallet`, `GET /api/credits/ledger`, `POST /api/auth/logout` |

The student app does not call `/api/orders` on main @ 7f2d972: creating, accepting and progressing errands is done through the Order Service API directly (and by the UAT drivers), not from this UI.

### Notifications (`src/notifications/useNotifications.ts`, `NotificationBell.tsx`)

| Behaviour | Detail |
|---|---|
| Socket | opens `/ws/` after login and sends `{ type: 'AUTH', token }` as the first frame; `AUTH_OK` carries the unread count, then the app reloads history over REST |
| Push | each `NOTIFICATION` frame is added to the list, bumps the badge and shows a toast with a bell character and the title for 6 s |
| Reconnect | backoff 1 s, 2 s, 4 s … up to 30 s; a 4401 after a successful `AUTH_OK` (token expiry, about every 15 minutes) refreshes the token and reconnects at once; history is reloaded over REST after every reconnect |
| History and read state | `GET /api/notifications?limit=50`, `PATCH /api/notifications/:id/read`, `POST /api/notifications/read-all` |
| Alerts board | errands a courier has acted on, newest first, grouped per errand under "Needs your confirmation", "Today" and "Earlier"; All / Unread filter; desktop two-pane (errand list, stage timeline), phone list-then-detail; stages Accepted, Picked up, Delivered; a "Next:" hint per errand ("your courier picks the items up" / "your courier delivers the items"); opening an errand marks it read; the delivered step's button opens Tasks |

Verified in the browser driver: US1–US9 and US1A (390 px), UD1–UD5 (1440 px, incl. socket, badge, toast, Alerts, Unread filter). See [[Testing and Evidence]].

## Admin portal (`apps/admin-portal`, :5174)

Desktop-first; sidebar at desktop width, hamburger drawer at 390 px.

| Page (nav label) | Shows and does | API |
|---|---|---|
| Login gate | refuses a non-`ADMIN` token (`FORBIDDEN_ROLE`, "this portal is for Administrators only"); "Keep me logged in"; page reload restores the session by silent refresh if the role is `ADMIN` | `/api/auth/login`, `/refresh`, `/logout` |
| Campus Suppliers (M3) | table at desktop width, cards at mobile width; search, filter modal, sort by column, pagination (8 per page), details modal; Add / Edit modals with required-field checks (name, campus zone, category, exact location, building, floor) and the 409 duplicate shown; toggle availability; soft delete or permanent delete behind a confirmation | `GET` / `POST /api/suppliers`, `PUT /:id`, `PATCH /:id/toggle`, `DELETE /:id[?permanent=true]` |
| Errands & Orders | every errand (`status=ALL`, up to 100), filter by zone and status, search by order code, items, drop-off, requester or courier id. Actions by status: `OPEN` cancel; `ACCEPTED` unassign courier (back to `OPEN`) or cancel; `IN_TRANSIT` cancel; `DELIVERED` cancel or complete. Each action needs an audit reason and sends the order's `expectedVersion` | `GET /api/orders`, `POST /api/orders/:id/admin/cancel`, `/admin/complete`, `/admin/unassign` |
| Users | list, search, filter, sort; Disable / Reinstate, Upgrade / Downgrade, Delete behind a confirmation checkbox. Deleting the admin's own account clears the local session. The API's 403 / 409 messages (own role, last admin) are shown as returned | `GET /api/users`, `PATCH /:id/toggle-status`, `PATCH /:id/toggle-role`, `DELETE /:id` |
| Microservice Health | a fixed list of the five services with port and storage, each labelled ONLINE | **none** (static; no health probe) |
| Audit & Disputes | static text about storage, RBAC and soft delete | **none** |

Verified in the browser driver: UA1–UA16 (1440 px), UM1–UM3 (390 px).

## What the apps do not do on main @ 7f2d972

- The student app has no order API calls: Feed, Post and Tasks work on local sample data.
- No password-change screen in either app (`PUT /api/users/me/password` exists in the API).
- No routing library; screens are state in `App.tsx`.
- A demoted admin keeps working in the portal until the next refresh returns a `STUDENT` token.
- The admin portal's Health and Audit pages are static.
