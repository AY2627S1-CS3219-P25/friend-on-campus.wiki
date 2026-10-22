<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-21
Scope: Gallery of the screenshots taken on main @ 1bcd842 during the 2026-10-21 release check: 39 by scripts/uat/uat-d2-ui.mjs (Playwright, headless Chromium, through the gateway) and 16 by a scratch Playwright script for the screens the driver does not visit (admin Errands & Orders with its action modal, Microservice Health, Audit & Disputes, student Wallet, Tasks, Post and Profile on desktop, bob's mobile Tasks, Wallet and Alerts). Captions state what each screen shows; images unchanged.
Author review: <to be completed by Reallyeasy1>
-->

[[Milestone D3]] › Screenshots

# D3 Screenshots

Taken on `main` @ 1bcd842 on 2026-10-21 against the Docker Compose stack through the nginx gateway (remapped to `http://localhost:8080` on the machine used; the apps are the same as at `http://localhost/`). 39 of the images are the ones `scripts/uat/uat-d2-ui.mjs` writes to `test-results/screenshots/` during its 40 checks; the rest were taken with a scratch Playwright script in the same session. Seed accounts `alice`, `bob` and `admin`, password `Password123!`. Use these if the live stack fails during the demo; otherwise the live apps are better. The earlier set, from the D2 check, is on [[D2 Screenshots]].


## Student app, order lifecycle (desktop, 1440 px)

**student-order-posted-desktop** — alice posts an errand from the Post tab (reward 5 C, acceptance duration 30 minutes); the Tasks tab lists it under Tasks posted as OPEN with a Cancel Errand button

![student-order-posted-desktop](images/d3/student-order-posted-desktop.png)

**student-order-accepted-desktop** — bob accepts it from the Feed; his Tasks accepted card shows ACCEPTED with Mark Picked Up

![student-order-accepted-desktop](images/d3/student-order-accepted-desktop.png)

**student-order-in-transit-desktop** — after Mark Picked Up the card reads IN TRANSIT and offers Mark Delivered

![student-order-in-transit-desktop](images/d3/student-order-in-transit-desktop.png)

**student-order-delivered-desktop** — after Mark Delivered: "Delivered · Waiting for requester confirmation"

![student-order-delivered-desktop](images/d3/student-order-delivered-desktop.png)

**student-order-completed-requester-desktop** — alice presses Confirm Delivery: "Completed · Credits released to courier"

![student-order-completed-requester-desktop](images/d3/student-order-completed-requester-desktop.png)

**student-order-completed-courier-desktop** — bob's history after the settlement: "Completed · +5 credits earned"

![student-order-completed-courier-desktop](images/d3/student-order-completed-courier-desktop.png)

**student-order-cancelled-desktop** — alice cancels a second errand before anyone accepts it: "Cancelled · Escrow credits refunded"

![student-order-cancelled-desktop](images/d3/student-order-cancelled-desktop.png)


## Student app, screens (desktop, 1440 px)

**student-login-desktop** — Log In / Sign Up gate with the Admin Log In link

![student-login-desktop](images/d3/student-login-desktop.png)

**student-feed-desktop** — Feed: open errands by zone with Accept Errand buttons; wallet and the Alerts bell in the header

![student-feed-desktop](images/d3/student-feed-desktop.png)

**student-post-desktop** — Post: supplier pick-up point, items, drop-off, reward credits and the acceptance-duration input (30–1440 minutes, default 30)

![student-post-desktop](images/d3/student-post-desktop.png)

**student-spots-desktop** — Spots: the supplier directory with search and Pick for Errand

![student-spots-desktop](images/d3/student-spots-desktop.png)

**student-tasks-desktop** — Tasks: Tasks posted and Tasks accepted with their lifecycle actions and the Refresh button

![student-tasks-desktop](images/d3/student-tasks-desktop.png)

**student-wallet-desktop** — Wallet: available credits, escrow held, total earned and the ledger

![student-wallet-desktop](images/d3/student-wallet-desktop.png)

**student-alerts-lifecycle-desktop** — Alerts board after the lifecycle run above: accepted, picked up and delivered notifications

![student-alerts-lifecycle-desktop](images/d3/student-alerts-lifecycle-desktop.png)

**student-alerts-unread-desktop** — Alerts board with an unread notification highlighted

![student-alerts-unread-desktop](images/d3/student-alerts-unread-desktop.png)

**student-alert-toast-desktop** — the toast shown for five seconds when a notification arrives over the WebSocket

![student-alert-toast-desktop](images/d3/student-alert-toast-desktop.png)

**student-profile-desktop** — Profile: username, email, role, log out and delete account

![student-profile-desktop](images/d3/student-profile-desktop.png)


## Student app, mobile (390 px)

**student-login-mobile** — login

![student-login-mobile](images/d3/student-login-mobile.png)

**student-login-error-mobile** — wrong password refused

![student-login-error-mobile](images/d3/student-login-error-mobile.png)

**student-feed-mobile** — Feed with the bottom tab bar

![student-feed-mobile](images/d3/student-feed-mobile.png)

**student-post-mobile** — Post form

![student-post-mobile](images/d3/student-post-mobile.png)

**student-spots-mobile** — Spots directory

![student-spots-mobile](images/d3/student-spots-mobile.png)

**student-spots-search-mobile** — Spots search

![student-spots-search-mobile](images/d3/student-spots-search-mobile.png)

**student-tasks-mobile** — bob's Tasks with his completed deliveries

![student-tasks-mobile](images/d3/student-tasks-mobile.png)

**student-wallet-mobile** — Wallet

![student-wallet-mobile](images/d3/student-wallet-mobile.png)

**student-alerts-mobile** — Alerts board

![student-alerts-mobile](images/d3/student-alerts-mobile.png)

**student-profile-mobile** — Profile

![student-profile-mobile](images/d3/student-profile-mobile.png)

**admin-login-from-student-mobile** — the Admin Log In link opens the admin portal's gate

![admin-login-from-student-mobile](images/d3/admin-login-from-student-mobile.png)


## Admin portal, orders, health and audit (desktop, 1440 px)

**admin-orders-desktop** — Errands & Orders: counters, search, zone and status filters, and every order with its status, version and admin actions

![admin-orders-desktop](images/d3/admin-orders-desktop.png)

**admin-orders-filter-open-desktop** — the OPEN status chip filters the list

![admin-orders-filter-open-desktop](images/d3/admin-orders-filter-open-desktop.png)

**admin-orders-action-modal-desktop** — Force Cancel opens the action modal; an administrative audit reason is required and the request carries the order's expected version

![admin-orders-action-modal-desktop](images/d3/admin-orders-action-modal-desktop.png)

**admin-health-desktop** — Microservice Health: each service's /health probe

![admin-health-desktop](images/d3/admin-health-desktop.png)

**admin-audit-desktop** — Audit & Disputes

![admin-audit-desktop](images/d3/admin-audit-desktop.png)


## Admin portal, suppliers and users (desktop, 1440 px)

**admin-login-desktop** — Admin Log In

![admin-login-desktop](images/d3/admin-login-desktop.png)

**admin-login-student-denied-desktop** — a STUDENT account is refused at the gate

![admin-login-student-denied-desktop](images/d3/admin-login-student-denied-desktop.png)

**admin-dashboard-desktop** — Campus Suppliers dashboard

![admin-dashboard-desktop](images/d3/admin-dashboard-desktop.png)

**admin-search-desktop** — search

![admin-search-desktop](images/d3/admin-search-desktop.png)

**admin-search-noresults-desktop** — search with no results

![admin-search-noresults-desktop](images/d3/admin-search-noresults-desktop.png)

**admin-filter-modal-desktop** — filter modal

![admin-filter-modal-desktop](images/d3/admin-filter-modal-desktop.png)

**admin-filter-desktop** — filtered list

![admin-filter-desktop](images/d3/admin-filter-desktop.png)

**admin-sort-desktop** — sorted list

![admin-sort-desktop](images/d3/admin-sort-desktop.png)

**admin-page2-desktop** — page 2

![admin-page2-desktop](images/d3/admin-page2-desktop.png)

**admin-details-desktop** — supplier details

![admin-details-desktop](images/d3/admin-details-desktop.png)

**admin-add-modal-desktop** — Add Location modal

![admin-add-modal-desktop](images/d3/admin-add-modal-desktop.png)

**admin-add-result-desktop** — the new supplier in the list

![admin-add-result-desktop](images/d3/admin-add-result-desktop.png)

**admin-edit-modal-desktop** — edit modal

![admin-edit-modal-desktop](images/d3/admin-edit-modal-desktop.png)

**admin-delete-modal-desktop** — deactivate / delete modal

![admin-delete-modal-desktop](images/d3/admin-delete-modal-desktop.png)

**admin-delete-result-desktop** — after deletion

![admin-delete-result-desktop](images/d3/admin-delete-result-desktop.png)

**admin-users-desktop** — Users: disable / reinstate, upgrade / downgrade, delete

![admin-users-desktop](images/d3/admin-users-desktop.png)

**admin-users-search-desktop** — Users search

![admin-users-search-desktop](images/d3/admin-users-search-desktop.png)


## Admin portal, mobile (390 px)

**admin-login-mobile** — login

![admin-login-mobile](images/d3/admin-login-mobile.png)

**admin-dashboard-mobile** — dashboard cards

![admin-dashboard-mobile](images/d3/admin-dashboard-mobile.png)

**admin-drawer-mobile** — navigation drawer

![admin-drawer-mobile](images/d3/admin-drawer-mobile.png)

**admin-details-mobile** — supplier details

![admin-details-mobile](images/d3/admin-details-mobile.png)

**admin-users-mobile** — Users

![admin-users-mobile](images/d3/admin-users-mobile.png)
