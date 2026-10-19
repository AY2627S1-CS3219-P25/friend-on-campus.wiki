<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added a "How the apps talk to the backend" section: authFetch refresh-on-401, the student app session and socket from the client side (sequence and state diagrams), and the admin portal order action with expectedVersion (Mermaid, with descriptions), drawn from apps/student-app/src/App.tsx, src/notifications/useNotifications.ts and apps/admin-portal/src/App.tsx on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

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

## How the apps talk to the backend

Diagrams drawn from `apps/student-app/src/App.tsx`, `apps/student-app/src/notifications/useNotifications.ts` and `apps/admin-portal/src/App.tsx` on main @ 6327aac.

### authFetch: refresh on 401

```mermaid
sequenceDiagram
  participant UI as App.tsx (either app)
  participant AF as authFetch
  participant RT as refreshAccessToken
  participant US as user-service (via the gateway)
  participant S as any service
  UI->>AF: authFetch('/api/users/me')
  AF->>S: fetch with Authorization: Bearer authToken (React state)
  alt not 401
    S-->>AF: response
    AF-->>UI: response, unchanged
  else 401 (access token expired, 15 min)
    S-->>AF: 401
    AF->>RT: refreshAccessToken()
    note over RT: one in-flight promise shared by every caller, so a burst of 401s sends one refresh
    RT->>US: POST /api/auth/refresh (the browser sends the refresh_token cookie, Path=/api/auth)
    alt rotated
      US-->>RT: 200 accessToken (new refresh cookie set)
      RT->>UI: setAuthToken(token)
      AF->>S: the same request again with the new token
      S-->>AF: response
      AF-->>UI: the retried response (a second 401 is returned as is)
    else 401 INVALID_SESSION, or a network error
      US-->>RT: null
      RT-->>AF: null
      AF->>UI: clearLocalSession() (state only, no POST /api/auth/logout)
      AF-->>UI: the original 401
    end
  end
```

Both apps carry an identical `authFetch`: send with the current token, and on a 401 call `refreshAccessToken` once and resend; the retry's own result is returned without a further refresh. `refreshAccessToken` keeps a single in-flight promise in a `useRef`, so concurrent 401s (and React StrictMode's double mount) collapse into one `POST /api/auth/refresh`. When the refresh fails the app drops its local state only: `clearLocalSession` is called instead of `POST /api/auth/logout`. The access token lives only in React state (`authToken`), never in `localStorage`.

The same `refreshAccessToken` runs once on mount in both apps to restore a session from the cookie behind a spinner; the admin portal additionally decodes the restored token's `role` client-side and only enters the dashboard for `ADMIN` (a `STUDENT` session falls through to the login page silently). The explicit Log Out button in both apps does call `POST /api/auth/logout` and then clears local state in a `finally`, so a network failure never leaves the user logged in locally.

### Student app session and socket from the client side

```mermaid
sequenceDiagram
  actor U as User
  participant App as App.tsx
  participant Hook as useNotifications
  participant GW as gateway /ws/
  participant NS as notification-service
  App->>App: mount: POST /api/auth/refresh behind a spinner
  alt no session
    App-->>U: login page
    U->>App: Log In or Sign Up (Sign Up logs in right after)
  end
  App->>Hook: enabled = true, token
  Hook->>GW: new WebSocket(ws://host/ws/)
  GW->>NS: upgrade, service root path
  Hook->>NS: onopen: {type AUTH, token}
  NS-->>Hook: {type AUTH_OK, unreadCount}
  Hook->>Hook: status connected, attempt = 0, badge = unreadCount
  Hook->>NS: GET /api/notifications?limit=50 through authFetch (history always comes from REST)
  loop while connected
    NS-->>Hook: {type NOTIFICATION, data}
    Hook->>App: prepend if the id is new, badge + 1, onNotification(n)
    App-->>U: toast with the bell character and the title, cleared after 6 s
  end
  NS-->>Hook: close 4401 at the token's exp (about 15 min)
  Hook->>App: refreshToken() at once (delay 0, because AUTH_OK had been received)
  Hook->>GW: reconnect with the fresh token
  note over Hook: any other close, or a 4401 before AUTH_OK: wait min(30 s, 1 s x 2^attempt), then reconnect with the current token (refreshing first only for a 4401)
  U->>App: Log Out
  App->>Hook: enabled = false
  Hook->>NS: socket.close(1000), items and badge cleared
```

```mermaid
stateDiagram-v2
  [*] --> disconnected : enabled is false (logged out)
  disconnected --> connecting : enabled becomes true, connect(token)
  connecting --> connected : AUTH_OK received, attempt reset to 0
  connecting --> disconnected : close before AUTH_OK (including 4401), backoff 1 s, 2 s, 4 s ... 30 s
  connected --> disconnected : close 4401 after AUTH_OK, refresh the token and reconnect with no delay
  connected --> disconnected : any other close, backoff then reconnect with the current token
  disconnected --> connecting : timer fires and a token is available
  disconnected --> disconnected : refresh returned null, try again in 30 s
  connected --> [*] : enabled becomes false, close(1000)
```

The hook (`useNotifications.ts`) opens the socket only while `enabled` (the app's `isAuthenticated`) and reads the latest token and helpers from a ref so a token refresh does not reopen the socket. Two outcomes are distinguished on close: a 4401 after a successful `AUTH_OK` means the token reached its expiry, so the hook refreshes and reconnects immediately; a 4401 before `AUTH_OK` (token rejected outright, for example mismatched keys) backs off like any other close, `min(30000, 1000 * 2 ** attempt)` ms, so a rejected key reconnects with a pause. If `refreshToken()` returns null the hook waits 30 s and tries the current token again. `NOTIFICATION` frames are deduplicated by id on the client, the badge is incremented locally, and `App.tsx` shows the title as a toast for 6 s. Mark-read (`PATCH /api/notifications/:id/read`) and read-all (`POST /api/notifications/read-all`) update the list optimistically after a successful response. The "WS Hub" status line in the header shows the hook's `status` (`connecting`, `connected`, `disconnected`).

### Admin action with expectedVersion

```mermaid
sequenceDiagram
  actor A as Admin
  participant P as admin-portal App.tsx
  participant OS as order-service (via the gateway)
  P->>OS: GET /api/orders with status=ALL, limit=100 (authFetch)
  OS-->>P: OrderDTO[] with version per order
  A->>P: Cancel / Complete / Unassign on a row
  P->>P: openOrderAction: modal with a reason box, isConflictError false
  A->>P: type the reason, confirm
  alt reason empty after trim
    P-->>A: An administrative audit reason is required.
  else
    P->>OS: POST /api/orders/:id/admin/cancel | complete | unassign<br/>{reason, expectedVersion: order.version} (authFetch)
    alt 200
      OS-->>P: {success, data: OrderDTO, message}
      P->>P: replace that row with data, green alert with message, close the modal
    else 409 (state or version changed meanwhile)
      OS-->>P: {success false, error}
      P->>P: isConflictError true, show the error text as returned, fetchOrders() to reload the list, modal stays open
    else other error
      OS-->>P: {error}
      P->>P: show the error text in the modal
    end
  end
```

`fetchOrders` asks for every status with the service's maximum page (`limit=100`) and keeps each order's `version`; `handleExecuteOrderAction` sends that `version` back as `expectedVersion`, which `order.repository.ts` compares with the stored row inside the transaction (409 on mismatch, also 409 if the status is no longer one the action allows). On a 409 the portal marks the dialog as a conflict, prints the service's message and reloads the list in the background so the admin sees the current state before trying again; the dialog is not closed. Which buttons appear depends on the row's status (see the Errands & Orders row in the table below).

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
