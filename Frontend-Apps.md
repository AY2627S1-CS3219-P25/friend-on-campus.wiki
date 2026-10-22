<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced Frontend Apps reference to main @ 7c43af1 (PR #159 live service health & readiness in Admin Portal and removal of static Audit tab; PR #165 courier contact note confirmation step on accept, Drop Errand / unassign on Tasks page, and cancelled task status text; PR #167 friendly 5xx error handling in auth/users API clients).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Refreshed for main @ 1bcd842 (PR #157): the student Tasks page now has Mark Picked Up / Mark Delivered (courier) and Confirm Delivery / Cancel Errand (requester) with per-status texts and a Refresh button, the Post form has an acceptance-duration input (30–1440, default 30), api/orders.ts lifecycle helpers and the activity history, App.tsx reloads orders on every pushed notification, the admin Orders page has Dispute Cancel on DELIVERED rows; line counts re-measured; UO1–UO6 browser checks and the D3 Screenshots link added. Facts as built, no design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-21
Scope: Rewritten for main @ 3fd1921: both apps are now modular (src/api, hooks, components, pages), the student app creates errands through POST /api/orders (202 PENDING, polling in src/orders/useOrderSubmission.ts) and accepts from the Feed, Tasks lists real orders; module maps, screen-by-screen API calls and outcome texts, a new order-submission sequence diagram, the toast duration (5 s) and the admin conflict dialog corrected. Facts as built, no design or rationale content.
Author review: <to be completed by Reallyeasy1>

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

Screenshots of every screen on main @ 1bcd842 are on [[D3 Screenshots]].

Two React + Vite + Tailwind apps, both without a router: one `src/App.tsx` holds the state and switches between page components (PR #128 split the former single files into `src/api/`, `src/hooks/`, `src/components/` and `src/pages/`, updated on main @ 7c43af1). Both call the APIs with relative `/api/...` paths and send the access token as `Authorization: Bearer <jwt>`. A shared `authFetch` wrapper calls `POST /api/auth/refresh` on a 401 and retries the request once.

Since PR #126 the student app creates errands through `POST /api/orders` (the 202 `PENDING` flow below) and accepts open ones from the Feed (with an optional `courierContactNote` confirmation step since PR #165); since PRs #157 and #165 the Tasks page carries the rest of the lifecycle: the courier marks pickup, marks delivery, or drops an accepted errand back to the open feed (`POST /api/orders/:id/pickup`, `/deliver`, `/unassign`), and the requester confirms delivery or cancels (`POST /api/orders/:id/complete`, `/cancel`, see [[Order Service]]). Admin cancel, force-complete and unassign stay in the admin portal.

## How the apps reach the API

| Where | Student app | Admin portal |
|---|---|---|
| Compose | built static assets served by nginx on :5173 as the `nginx` user; its `nginx.conf` proxies `/api` and `/ws/` to the gateway (`api-gateway:80`) and `/admin/` to the admin portal (`/admin` redirects to `/admin/`) | built static assets served by nginx on :5174 under `/admin/` (Vite `base: '/admin/'`); `/api` proxied to the gateway; `/` redirects to `/admin/` |
| Through the gateway | http://localhost/ | http://localhost/admin/ |
| Host (`npm run dev student` / `npm run dev admin`, `scripts/dev.mjs`) | Vite dev server proxies `/api/auth`, `/api/users` → :8001, `/api/suppliers` → :8002, `/api/orders` → :8003, `/api/credits` → :8004, `/api/notifications` and `/ws` → :8005, `/admin` → :5174, other `/api` → :8002 | Vite proxies `/api/auth`, `/api/users` → :8001, `/api/suppliers` → :8002, `/api/orders` → :8003, `/api/health/<service>` → :8001..:8005, other `/api` → :8002 |

On the host, `GATEWAY_URL` sends every proxied path to the gateway instead; `USER_SERVICE_URL`, `SUPPLIER_SERVICE_URL`, `ORDER_SERVICE_URL`, `CREDIT_SERVICE_URL`, `NOTIFICATION_SERVICE_URL` and `ADMIN_PORTAL_URL` override single targets (variables on [[Deployment and Configuration]]). `VITE_SHOW_WS_STATUS` is a student-app build argument (default `true`); `false` hides the "WS Hub" status line. Both Dockerfiles build with `npm ci --workspace=<app> --include-workspace-root=false`, copy `packages/common-dtos` and the app, run `vite build`, and copy `dist/` into a digest-pinned `nginx:1.31.7-alpine3.24` image (the admin portal's under `/usr/share/nginx/html/admin`).

## Student app (`apps/student-app`, :5173)

Mobile-first UI for requesters and couriers: a bottom tab bar at phone width (`BottomNav`), a top navigation bar at desktop width (`HeaderNav`). Tabs are `feed`, `post`, `spots`, `tasks`, `alerts`, `profile` and `wallet` (the wallet is reached from the credits button in the header).

### Module map

| File | Responsibility | API calls |
|---|---|---|
| `src/App.tsx` | Owns all state (tab, profile, suppliers, wallet and ledger, orders, post form, the green action notice, the task action in flight); wires hooks to pages; filters the feed (`status === 'OPEN'`, not the caller's own, by zone); `handleAcceptOrder` (optional `courierContactNote`) and `handleTaskOrderAction` (pickup, deliver, unassign, complete, cancel); reloads the orders on every pushed notification | none directly |
| `src/hooks/useAuthSession.ts` | Session: silent refresh on mount, login, sign-up (register then login), logout, `authFetch` with one refresh-and-retry on 401, `currentUserId` decoded from the token's `sub` | via `src/api/auth.ts` |
| `src/api/auth.ts` | `loginWithPassword` (`keepLoggedIn` flag), `registerUserAccount`, `refreshSessionAccessToken`, `logoutSession`; non-JSON 5xx responses return a friendly "temporarily unavailable" error (PR #167) | `POST /api/auth/login`, `/register`, `/refresh`, `/logout` |
| `src/api/orders.ts` | `fetchCombinedOrders`: the open feed plus the caller's `requested`, `delivering` and `history` activity, deduplicated by id; `acceptOrderById` (sends `{ courierContactNote }` when non-empty), `unassignOrderById`, `pickupOrderById`, `deliverOrderById`, `completeOrderById`, `cancelOrderById` (a failure throws the service's `error` text, or `<fallback message> (HTTP <status>)` when the body has none); type `TaskOrderAction` | `GET /api/orders?status=OPEN&limit=100`, `GET /api/orders/user/activity`, `POST /api/orders/:id/accept`, `/unassign`, `/pickup`, `/deliver`, `/complete`, `/cancel` |
| `src/orders/useOrderSubmission.ts` | Submits one errand at a time and polls it to a terminal status; remembers the pending order id in `sessionStorage` (`order-submission:<userId>`) so a reload resumes polling | `POST /api/orders`, `GET /api/orders/:id` every 1 s |
| `src/api/credits.ts` | `fetchWalletAndLedger`; a 404 wallet is reported as "not initialized" | `GET /api/credits/wallet`, `GET /api/credits/ledger` |
| `src/api/suppliers.ts` | `fetchAllSuppliers` (no token) | `GET /api/suppliers` |
| `src/api/users.ts` | profile read and username update, account deletion; non-JSON 5xx responses return a friendly "temporarily unavailable" error (PR #167) | `GET /api/users/me`, `PATCH /api/users/me`, `DELETE /api/users/:id` |
| `src/notifications/useNotifications.ts` | WebSocket hook: AUTH frame, unread count, reconnect and backoff, history, mark read | `/ws/`, `GET /api/notifications?limit=50`, `PATCH /api/notifications/:id/read`, `POST /api/notifications/read-all` |
| `src/notifications/NotificationBell.tsx` | the bell with its badge (`9+` above nine) and the Alerts board (`NotificationPanel`) | none |
| `src/pages/AuthGatePage.tsx` | Log In / Sign Up forms, "Keep me logged in", link to `/admin/` | none (handlers from the hook) |
| `src/pages/FeedPage.tsx` | zone pills (`ALL`, `COM3`, `UTown`, `PGPR`, `FASS`, `Science`, `Engineering`), open count, `ErrandCard` list | none |
| `src/pages/PostErrandPage.tsx` | the post form, including the "Acceptance Duration (mins)" number input (`min 30`, `max 1440`, `aria-label` "Acceptance duration in minutes") | none (submit handled in `App.tsx`) |
| `src/pages/SpotsPage.tsx`, `components/SpotCard.tsx` | supplier directory with search over name, zone, category and location; "Pick for Errand" fills the post form and switches to Post | none |
| `src/pages/TasksPage.tsx` | "My Tasks" with a Refresh button; "Tasks posted" (requester is the caller) and "Tasks accepted" (courier is the caller); per-status action buttons and status texts (table below); card `data-testid="task-card-<posted|accepted>-<orderCode>"`, buttons `pickup-order-btn`, `unassign-order-btn`, `deliver-order-btn`, `complete-order-btn`, `cancel-order-btn` | none (handlers from `App.tsx`) |
| `src/pages/AlertsPage.tsx` | wraps `NotificationPanel` | none |
| `src/pages/ProfileWalletPage.tsx` | `mode='profile'`: profile info, username edit, Log Out, Delete Account; `mode='wallet'`: balance card and ledger | none (handlers from `App.tsx`) |
| `src/components/ErrandCard.tsx` | one feed card: zone, reward, item, notes, pickup, drop-off, expiry time, Accept button with inline confirmation step and optional `courierContactNote` input (`accept-contact-note-input`, `confirm-accept-order-btn`, PR #165) | none |
| `src/components/ExpandableNotes.tsx` | special notes clamped to two lines with Show more / Show less | none |
| `src/components/HeaderNav.tsx`, `BottomNav.tsx` | navigation, credits button (`<n> C`), `Escrow: <n> C Held`, `WS Hub: <status>` | none |
| `src/components/DeleteAccountModal.tsx` | confirmation checkbox, then a success dialog with "Return to Login" | none |

### Header

| Element | Source |
|---|---|
| Credits button `<n> C` (opens the Wallet view) and `Escrow: <n> C Held` | `GET /api/credits/wallet`, refetched on every tab change and after a Confirm Delivery or Cancel Errand |
| Bell with unread badge (`9+` above nine); opens Alerts | `GET /api/notifications` and the WebSocket |
| `WS Hub: <status>` line (green `connected`, amber `connecting`, red `disconnected`) | socket state; hidden when built with `VITE_SHOW_WS_STATUS=false` |
| Green action notice (`data-testid="action-notice"`) | set by accept, by a confirmed post, by each Tasks action and by each pushed notification (`🔔 <title>`); cleared after 5 s or on a tab change |

### Screens

| Tab | Shows | API |
|---|---|---|
| Login / Sign up gate | Log In (email, password, "Keep me logged in" → `keepLoggedIn: true` for the 30-day session) and Sign Up (username 1–50, email, password 8–24 and a retype; registers then logs in; on a login failure after a successful registration the form switches to Log In); error box with code and message; "Admin Log In" link to `/admin/`. Any role is let in. On load a silent `POST /api/auth/refresh` behind a spinner restores the session. | `/api/auth/login`, `/register`, `/refresh` |
| Feed | open errands of other users (`status === 'OPEN'` and `requesterId !== currentUserId`), filtered by zone pill, with "Accept Errand". The caller's own open errands are shown as a disabled "Your errand" button. | `GET /api/orders?status=OPEN&limit=100` and `GET /api/orders/user/activity` on login, on every tab change and on every pushed notification; `POST /api/orders/:id/accept` |
| Post | form: pickup spot (active suppliers only, preselected to the first active one), item description (≤ 1000), drop-off (≤ 255), notes (≤ 1000, optional), reward with − / + and a number field (min 1), "Available: <n> C. Credits are reserved before your errand is posted.", and "Acceptance Duration (mins)" (number, 30–1440, default 30, help text "Between 30 and 1440 mins (30 mins – 24 hrs, default 30). Unaccepted errands expire automatically and refund reserved credits."); the whole form is disabled while a submission is pending. Sends `durationMinutes` from the field (30 when the field is empty). | `POST /api/orders`, then `GET /api/orders/:id` polling |
| Spots | live supplier directory with search; inactive suppliers are greyed with "Unavailable" and cannot be picked | `GET /api/suppliers` (also on mount, to fill the post form) |
| Tasks | "My Tasks" with a Refresh button (spinning while loading). Two lists from the same orders as the Feed (open feed plus the caller's `requested`, `delivering` and `history` activity): "Tasks posted" (every order where the caller is requester: `PENDING`, `REJECTED`, `OPEN` and the in-progress ones from `requested`, and `COMPLETED`, `CANCELLED`, `EXPIRED`, `REJECTED` from `history`) and "Tasks accepted" (where the caller is courier: `ACCEPTED`, `IN_TRANSIT`, `DELIVERED` from `delivering`, `COMPLETED` and `CANCELLED` from `history`). Each card: order code, status badge (underscores shown as spaces, e.g. `IN TRANSIT`), item, reward, notes, pickup, drop-off, then the action button or status text for its group and status (next table). | the same two `GET`s as the Feed; `POST /api/orders/:id/pickup`, `/unassign`, `/deliver`, `/complete`, `/cancel` |
| Alerts | the notification board (below) | `/api/notifications`, `/ws/` |
| Profile | Profile Info (user id, username, email, role, status; only username editable, 1–50 unique), Log Out, Delete Account (checkbox, then the account is deleted and the session cleared) | `GET` / `PATCH /api/users/me`, `DELETE /api/users/:id`, `POST /api/auth/logout` |
| Wallet | balance card (available + escrow as the headline, available, held in escrow, total earned) and the ledger: `WELCOME_GRANT`, `ESCROW_HOLD`, `ESCROW_RELEASE` (labelled "Escrow Settlement"), `ESCROW_REFUND`; incoming amounts (a refund, or `toUserId` = the caller) in green with `+`, others in amber with `−`; "Refresh credits" | `GET /api/credits/wallet`, `GET /api/credits/ledger` |

### Tasks page actions (`TasksPage.tsx`, `handleTaskOrderAction` in `App.tsx`)

| List | Status | Card footer |
|---|---|---|
| Tasks accepted (courier) | `ACCEPTED` | button "Mark Picked Up" (`pickup-order-btn`; "Marking Picked Up…" while in flight) → `POST /api/orders/:id/pickup`, and button "Drop Errand" (`unassign-order-btn`; "Dropping…") → `POST /api/orders/:id/unassign` |
| | `IN_TRANSIT` | button "Mark Delivered" (`deliver-order-btn`; "Marking Delivered…") → `POST /api/orders/:id/deliver` |
| | `DELIVERED` | text "Delivered · Waiting for requester confirmation" |
| | `COMPLETED` | text "Completed · +<rewardCredits> credits earned" |
| | `CANCELLED` | text "Cancelled · Order was cancelled before completion" |
| Tasks posted (requester) | `PENDING` | text "Reserving credits…" |
| | `OPEN`, `ACCEPTED` | button "Cancel Errand" (`cancel-order-btn`; "Cancelling…") → `POST /api/orders/:id/cancel` |
| | `IN_TRANSIT` | text "In transit · Courier has picked up your item" |
| | `DELIVERED` | button "Confirm Delivery" (`complete-order-btn`; "Confirming Delivery…") → `POST /api/orders/:id/complete` |
| | `COMPLETED` | text "Completed · Credits released to courier" |
| | `CANCELLED` | text "Cancelled · Escrow credits refunded" |
| | `EXPIRED` | text "Expired · Escrow credits refunded" |
| | `REJECTED` | text "Declined: <rejectionReason>", or "Declined · Credit reservation failed" without a reason |

- One action at a time: while an action (or an accept) is in flight every action button on every card is disabled, and the busy card's button shows its "…" label.
- On success the returned `OrderDTO` replaces that order in state and the green notice shows "Item picked up! Head to dropoff location.", "Errand dropped and returned to the open feed.", "Item marked as delivered! Awaiting requester confirmation.", "Delivery confirmed! Credits transferred to courier." or "Errand cancelled. Escrow credits refunded."; after a complete or a cancel the wallet is refetched at once and again 600 ms later.
- On failure the service's `error` text (the 400 / 403 / 409 messages of [[Order Service]]) is shown in the red alert above the list with a "Retry loading errands" link; the list is not reloaded automatically.
- The Alerts board's "Open in Tasks to confirm" button on a delivered step marks that notification read and switches to the Tasks tab, where the requester's card carries "Confirm Delivery".

### Posting an errand (`useOrderSubmission.ts`)

```mermaid
sequenceDiagram
  actor R as Requester
  participant App as App.tsx
  participant Sub as useOrderSubmission
  participant OS as order-service (via the gateway)
  R->>App: Post Errand
  App->>Sub: submit({supplierId, itemDescription, specialNotes, dropoffLocation, rewardCredits, durationMinutes})
  Sub->>OS: POST /api/orders (authFetch, 15 s timeout)
  alt 4xx or 5xx
    OS-->>Sub: {success false, error}
    Sub-->>App: error text in a red alert, form enabled again
  else no response (timeout or network)
    Sub-->>App: unconfirmed = true: "Awaiting confirmation ..." (no id to poll)
  else 202
    OS-->>Sub: {data: OrderDTO status PENDING}
    Sub->>Sub: sessionStorage order-submission:<userId> = id
    Sub-->>App: amber status "Pending, waiting to open ...", form disabled
    loop every 1 s until the status is not PENDING
      Sub->>OS: GET /api/orders/:id (10 s timeout)
      OS-->>Sub: {data: OrderDTO}
    end
    Sub->>Sub: remove the sessionStorage key
    Sub->>App: onSettled(receipt): refetch wallet and orders
    alt OPEN
      App-->>R: green notice "Errand ORD-xxxx posted. Credits reserved.", form cleared, tab switches to Feed
    else REJECTED
      App-->>R: amber "Errand not posted: <rejectionReason>"
    else EXPIRED
      App-->>R: amber "Your submission expired and your reserved credits are being returned."
    end
  end
```

- Only one submission at a time: `busy` is true while posting or while a receipt is `PENDING`, and the Post button reads "Submitting…" then "Reserving credits…".
- A reload while pending reads the id back from `sessionStorage` and resumes polling without another `POST`; polling stops with "This submission is no longer available. Check your Tasks before submitting again." on a 403 or 404, and shows "Unable to check your submission right now. We will keep checking; please do not submit it again." while a poll fails.
- The `OPEN` outcome requires an `orderCode` in the polled DTO; the statuses accepted from the poll are `PENDING`, `OPEN`, `REJECTED`, `EXPIRED`, `ACCEPTED`, `IN_TRANSIT`, `DELIVERED`, `COMPLETED`, `CANCELLED`.
- The form is cleared to its defaults after an `OPEN` outcome (reward 15, duration 30). `campusZone` comes from the chosen supplier.
- Logging out or switching user resets the hook (the receipt is scoped to `currentUserId`).

### Accepting from the Feed

Clicking "Accept Errand" on an `ErrandCard` opens an inline confirmation step with an optional contact note input (`accept-contact-note-input`, `maxLength=255`) and `Confirm` (`confirm-accept-order-btn`) / `Cancel` buttons (PR #165). Confirming calls `handleAcceptOrder`, which posts `POST /api/orders/:id/accept` with `{ courierContactNote }` when a note is entered (or `{}` otherwise), replaces the card with the returned order (now `ACCEPTED`, so the card drops out of the Feed filter) and shows "Errand accepted! Head to the pickup location." A failure shows the service's `error` text in the red alert above the list, for example the 409 when another courier claimed it first or the 400 for the caller's own errand; the list is not reloaded automatically ("Retry loading errands" does).

### What the student app does not do on main @ 7c43af1

- No password-change screen (`PUT /api/users/me/password` exists in the API).
- No per-errand detail screen; the Tasks cards carry the actions.
- No reason on a requester cancel (the body is `{}`).

## How the apps talk to the backend

Diagrams drawn from `apps/student-app/src/hooks/useAuthSession.ts`, `src/notifications/useNotifications.ts`, `apps/admin-portal/src/hooks/useAdminAuth.ts` and `src/App.tsx` on main @ 7c43af1.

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

Both apps carry the same `authFetch` (`useAuthSession.ts` and `useAdminAuth.ts`): send with the current token, and on a 401 call `refreshAccessToken` once and resend; the retry's own result is returned without a further refresh. `refreshAccessToken` keeps a single in-flight promise in a `useRef`, so concurrent 401s (and React StrictMode's double mount) collapse into one `POST /api/auth/refresh`. When the refresh fails the app drops its local state only: `clearLocalSession` is called instead of `POST /api/auth/logout`. The access token lives only in React state (`authToken`), never in `localStorage`.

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
    App-->>U: green notice with the bell character and the title, cleared after 5 s
    App->>App: reload the orders (feed and activity)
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

The hook (`useNotifications.ts`) opens the socket only while `enabled` (the app's `isAuthenticated`) and reads the latest token and helpers from a ref so a token refresh does not reopen the socket. Two outcomes are distinguished on close: a 4401 after a successful `AUTH_OK` means the token reached its expiry, so the hook refreshes and reconnects immediately; a 4401 before `AUTH_OK` (token rejected outright, for example mismatched keys) backs off like any other close, `min(30000, 1000 * 2 ** attempt)` ms, so a rejected key reconnects with a pause. If `refreshToken()` returns null the hook waits 30 s and tries the current token again. `NOTIFICATION` frames are deduplicated by id on the client, the badge is incremented locally, and `App.tsx` shows `🔔 <title>` in the green action notice for 5 s and reloads the orders so the Feed and Tasks reflect the step the notification announced. Mark-read (`PATCH /api/notifications/:id/read`) and read-all (`POST /api/notifications/read-all`) update the list after a successful response. The "WS Hub" status line in the header shows the hook's `status` (`connecting`, `connected`, `disconnected`).

### Notifications board (`NotificationBell.tsx`)

| Behaviour | Detail |
|---|---|
| Socket | opens `/ws/` after login and sends `{ type: 'AUTH', token }` as the first frame; `AUTH_OK` carries the unread count, then the app reloads history over REST |
| Push | each `NOTIFICATION` frame is added to the list, bumps the badge, shows the title in the green notice for 5 s and reloads the orders |
| Reconnect | backoff 1 s, 2 s, 4 s … up to 30 s; a 4401 after a successful `AUTH_OK` (token expiry, about every 15 minutes) refreshes the token and reconnects at once; history is reloaded over REST after every reconnect |
| History and read state | `GET /api/notifications?limit=50`, `PATCH /api/notifications/:id/read`, `POST /api/notifications/read-all` |
| Alerts board | errands a courier has acted on, newest first, grouped per errand under "Needs your confirmation" (latest step delivered), "Today" and "Earlier"; All / Unread filter; desktop two-pane (errand list, stage timeline), phone list-then-detail; stages Accepted, Picked up, Delivered; a "Next:" hint per errand ("your courier picks the items up" / "your courier delivers the items"); opening an errand marks all its steps read; the delivered step's "Open in Tasks to confirm" button marks it read and opens the Tasks tab |

Verified in the browser driver (`scripts/uat/uat-d2-ui.mjs`): US1–US9 and US1A (390 px), UD1–UD5 (1440 px, incl. socket, badge, notice, Alerts, Unread filter) and UO1–UO6 and UO1A (1440 px, two users: post with the default 30-minute duration, accept with a courier contact note, Drop Errand / unassign, re-accept, Mark Picked Up, Mark Delivered, Confirm Delivery on both sides, Cancel Errand). See [[Testing and Evidence]].

## Admin portal (`apps/admin-portal`, :5174)

Desktop-first; sidebar at desktop width, hamburger drawer at 390 px. Sections (`AdminNavSection`): `suppliers`, `orders`, `users`, `health` (the static `audit` tab was removed in PR #159). Every list is paged 8 per page (`pageSize`) and sorted client-side.

### Module map

| File | Responsibility | API calls |
|---|---|---|
| `src/App.tsx` | Owns all state; fetches suppliers on mount, orders, users and live service health when their section is opened or refreshed (auto-refreshing health every 15 s while the Health tab is open); filters, sorts and pages the three lists; the supplier, user and order action handlers | none directly |
| `src/hooks/useAdminAuth.ts` | silent refresh on mount (enters only when the token's `role` is `ADMIN`), login with the `FORBIDDEN_ROLE` check, logout, `authFetch` | via `src/api/auth.ts` |
| `src/api/auth.ts` | `adminLoginApi` (`keepLoggedIn`), `adminLogoutApi`, `adminRefreshTokenApi` | `POST /api/auth/login`, `/logout`, `/refresh` |
| `src/api/suppliers.ts` | list (no token), create, update, delete (`?permanent=true` optional), toggle; `FALLBACK_SUPPLIERS` shown with an error banner when the list call fails | `GET` / `POST /api/suppliers`, `PUT /api/suppliers/:id`, `DELETE /api/suppliers/:id[?permanent=true]`, `PATCH /api/suppliers/:id/toggle` |
| `src/api/users.ts` | list, toggle status, toggle role, delete | `GET /api/users?limit=100`, `PATCH /api/users/:id/toggle-status`, `PATCH /api/users/:id/toggle-role`, `DELETE /api/users/:id` |
| `src/api/orders.ts` | list every status; cancel / complete / unassign with `{ reason, expectedVersion }` | `GET /api/orders?status=ALL&limit=100`, `POST /api/orders/:id/admin/cancel`, `/admin/complete`, `/admin/unassign` |
| `src/constants.ts` | `CATEGORIES`, `CAMPUS_ZONES` (`COM3`, `UTown`, `PGPR`, `FASS`, `Central Lib`, `Science`, `Engineering`), `USER_ROLES`, `decodeJwtRole`, `decodeJwtUserId`, `validateSupplierForm` (name, zone, category, exact location, building, floor required) | none |
| `src/pages/AdminLoginPage.tsx` | email, password, "Keep me logged in"; "Student Log In" link to `/` (hidden when served on port 5174) | none |
| `src/pages/SuppliersPage.tsx`, `components/SupplierModals.tsx` | KPI cards, search (name, building, code, zone, exact location), filter modal (zones, categories), sort, table / cards, details modal, Add and Edit forms with the duplicate conflict (name, category, building, floor) shown, Deactivate / Activate, soft or permanent delete confirmation | none (handlers in `App.tsx`) |
| `src/pages/UsersPage.tsx`, `components/UserModals.tsx` | KPI cards (admins, students), search (username, email), role filter, sort, Disable / Reinstate, Upgrade / Downgrade confirmation, Delete confirmation and success dialogs | none |
| `src/pages/OrdersPage.tsx`, `components/OrderActionModal.tsx`, `components/OrderStatusBadge.tsx` | KPI cards (total, open, accepted, in transit, delivered, completed, cancelled / expired / rejected, total reward credits), search (code, item, drop-off, supplier name, requester or courier id), status and zone filters, sort, per-status action buttons (incl. "Force Complete" and "Dispute Cancel" side by side on `DELIVERED` rows), the action dialog | none |
| `src/api/health.ts` | `fetchAllServiceHealth`: probes `/health` and `/ready` for all five services in parallel (4 s timeout per probe) and computes `ONLINE`, `DEGRADED` or `OFFLINE` with latency in ms (PR #159) | `GET /api/health/<service>/health`, `GET /api/health/<service>/ready` |
| `src/pages/HealthPage.tsx` | overall status banner (`ONLINE` / `DEGRADED`), Refresh Now button, and one card per service showing live `/health` and `/ready` status, latency in ms, and (for Notification Service) active WebSocket clients and RabbitMQ consumer status (PR #159) | none (data and refresh handler from `App.tsx`) |
| `src/components/AdminSidebar.tsx`, `AdminHeader.tsx` | navigation (opening Orders or Users fetches them), role badge, refresh button for the current section, "+ Add" on Suppliers, the success / error alert banner, the mobile drawer; the sidebar footer reads "API Gateway (:8080) Live" (static text) | none |

### Pages

| Page (nav label) | Shows and does | API |
|---|---|---|
| Login gate | refuses a non-`ADMIN` token (`FORBIDDEN_ROLE`, "this portal is for Administrators only"); "Keep me logged in"; page reload restores the session by silent refresh if the role is `ADMIN` | `/api/auth/login`, `/refresh`, `/logout` |
| Campus Suppliers (M3) | table at desktop width, cards at mobile width; search, filter modal, sort by column, pagination, details modal; Add / Edit modals with required-field checks and the duplicate conflict (same category, building and floor) shown; Deactivate / Activate; soft delete (`isActive=false`) or permanent delete behind a confirmation | `GET` / `POST /api/suppliers`, `PUT /:id`, `PATCH /:id/toggle`, `DELETE /:id[?permanent=true]` |
| Errands & Orders | every errand (`status=ALL`, up to 100), filter by zone and status (incl. `PENDING` and `REJECTED` badges), search. Actions by status: `OPEN` cancel; `ACCEPTED` Unassign Courier (back to `OPEN`) or cancel; `IN_TRANSIT` cancel; `DELIVERED` "Force Complete" (admin complete) or "Dispute Cancel" (admin cancel); `PENDING`, `REJECTED`, `COMPLETED`, `CANCELLED`, `EXPIRED` no action. Each action needs an audit reason and sends the order's `expectedVersion` | `GET /api/orders`, `POST /api/orders/:id/admin/cancel`, `/admin/complete`, `/admin/unassign` |
| Users | list, search, role filter, sort; Disable / Reinstate; Upgrade / Downgrade behind a confirmation; Delete behind a confirmation checkbox. Deleting the admin's own account clears the local session. The API's 403 / 409 messages (own role, last admin) are shown as returned | `GET /api/users`, `PATCH /:id/toggle-status`, `PATCH /:id/toggle-role`, `DELETE /:id` |
| Microservice Health | live health and readiness cards for all five services (`ONLINE`, `DEGRADED`, `OFFLINE`), latency in ms, Notification Service WebSocket and RabbitMQ status, auto-refreshed every 15 s while open (PR #159) | `GET /api/health/<service>/health`, `GET /api/health/<service>/ready` |

Verified in the browser driver: UA1–UA16 (1440 px), UM1–UM3 (390 px).

### Admin action with expectedVersion

```mermaid
sequenceDiagram
  actor A as Admin
  participant P as admin-portal App.tsx
  participant OS as order-service (via the gateway)
  P->>OS: GET /api/orders with status=ALL, limit=100 (authFetch)
  OS-->>P: OrderDTO[] with version per order
  A->>P: Cancel / Dispute Cancel / Force Complete / Unassign on a row
  P->>P: openOrderAction: dialog with the escrow note, "Expected Version n" and a reason box
  A->>P: type the reason, confirm
  alt reason empty after trim
    P-->>A: An administrative audit reason is required.
  else
    P->>OS: POST /api/orders/:id/admin/cancel | complete | unassign<br/>{reason, expectedVersion: order.version} (authFetch)
    alt 200
      OS-->>P: {success, data: OrderDTO, message}
      P->>P: replace that row with data, green alert with message, close the dialog
    else 409 (state or version changed meanwhile)
      OS-->>P: {success false, error}
      P->>P: isConflictError true, amber banner with the error text, fetchOrders() in the background, dialog stays open with a reload-and-close button
    else other error
      OS-->>P: {error}
      P->>P: red banner with the error text
    end
  end
```

`fetchOrders` asks for every status with the service's maximum page (`limit=100`) and keeps each order's `version`; `handleExecuteOrderAction` sends that `version` back as `expectedVersion`, which `order.repository.ts` compares with the stored row inside the transaction (409 on mismatch, also 409 if the status is no longer one the action allows). On a 409 the portal marks the dialog as a conflict, prints the service's message and reloads the list in the background so the admin sees the current state before trying again; the dialog is not closed.

## What the apps do not do on main @ 7c43af1

- The student app has no errand detail screen; every action sits on a Tasks card (see above).
- No password-change screen in either app.
- No routing library; screens are state in each `App.tsx`.
- A demoted admin keeps working in the portal until the next refresh returns a `STUDENT` token.
- The admin portal sidebar's "API Gateway (:8080) Live" footer is static text (the gateway listens on :80).
- The admin portal keeps a built-in supplier list (`FALLBACK_SUPPLIERS`) that is shown with an error banner when `GET /api/suppliers` fails; the student app shows an error with a retry button instead.
