<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-18
Scope: Demo script now drives the order lifecycle through the API, since the student app's order tabs are local previews on main @ 7f2d972; failure-mode table: a failed escrow reserve surfaces as 400, not 503; open items extended.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-17
Scope: Wrote this page from the author's D3 design (demo script, failure-mode table, evidence list) against main @ a5e732b plus the F5.1.1 courier-name branch. Facts from the code, docker-compose.yml, the CI workflow, the merged PRs and issues #63, #42, #109. The consistency trade-offs are the author's decisions as recorded in docs/errand-specification.md and the design doc; no rationale written by the AI.
Author review: <to be completed by Reallyeasy1>
-->

# Milestone D3

The Week 10 progress check (issue #63): demonstrate the integrated order and credit lifecycle with asynchronous communication, describe the architecture and its consistency trade-offs, and show implementation evidence. **Appointment: to be confirmed** (Sprint 3 ends 2026-10-23). Rehearse once the courier-name PR is on `main`.

## 1. What is built

All five services run on `main` @ `a5e732b`; nothing is a mock any more.

| Service | Port | Role in the lifecycle | Built by |
|---|---|---|---|
| User Service | 8001 | Registration, login, Ed25519 access tokens (now with a `username` claim); publishes `user.registered` from its outbox | #76, #85, #91 |
| Supplier Service | 8002 | Pickup points; the Order Service checks the supplier is active before creating an errand | #92, #114 |
| Order Service | 8003 | State machine `OPEN → ACCEPTED → IN_TRANSIT → DELIVERED → COMPLETED` (plus `CANCELLED`, `EXPIRED`), single-winner claim with optimistic locking, transactional outbox, expiry sweeper, admin overrides | #112, #116 |
| Credit Service | 8004 | Wallets and ledger; escrow reserve over HTTP at create; settle and refund by consuming `order.completed`, `order.cancelled`, `order.expired`; welcome grant of 100 credits on `user.registered` | #91 |
| Notification Service | 8005 | Consumes all `order.*` keys; stores one row per event and pushes it over an authenticated WebSocket; REST list, mark read, read all | #111 |
| Gateway | 80 | `/api/*` to the services, `/ws/` to notifications, `/admin/` to the admin portal | #105 |

Broker: one durable topic exchange `campus.events` in the `campus` vhost, routing key = event type, one queue per consumer with a retry queue and a dead-letter queue. Full event table: [[Architecture]] and `docs/errand-specification.md`.

## 2. Demo script (about 10 minutes)

Set-up as in [[D2 Demo Script]] §0: `npm run generate:jwt-keys -- --print > .env` once, then `docker compose up --build -d`. Seed accounts `alice`, `bob` (`STUDENT`), `admin` (`ADMIN`), password `Password123!`. Open two browser windows at `http://localhost/`: alice (requester) and bob (courier); their headers show the live wallet and escrow, and the Alerts bell is live. Admin portal at `http://localhost/admin/` (Orders page is live). RabbitMQ management UI at `http://localhost:15672/` (`campus_admin`, vhost `campus`).

**The order steps run through the API, not the student app.** On `main` @ 7f2d972 the student app's Feed, Post and Tasks tabs are local previews ("Preview Errand … does not reserve credits") and make no `/api/orders` call; only wallet, suppliers and Alerts are wired to the services. Drive the lifecycle with `curl` through the gateway (or a short Node script) and let the browsers show the effects. Get tokens with `POST /api/auth/login`; `SUPPLIER` is any active supplier id from `GET /api/suppliers?isActive=true`.

```bash
A=$(curl -s localhost/api/auth/login -H 'content-type: application/json' -d '{"email":"alice@u.nus.edu","password":"Password123!"}' | jq -r .data.accessToken)
B=$(curl -s localhost/api/auth/login -H 'content-type: application/json' -d '{"email":"bob@u.nus.edu","password":"Password123!"}' | jq -r .data.accessToken)
ORDER=$(curl -s localhost/api/orders -H "authorization: Bearer $A" -H 'content-type: application/json'   -d "{\"supplierId\":\"$SUPPLIER\",\"itemDescription\":\"Kopi from The Deck\",\"dropoffLocation\":\"COM1 lobby\",\"rewardCredits\":10,\"durationMinutes\":60}" | jq -r .data.id)
curl -s -X POST localhost/api/orders/$ORDER/accept  -H "authorization: Bearer $B" -H 'content-type: application/json' -d '{"courierContactNote":"on my way"}'
curl -s -X POST localhost/api/orders/$ORDER/pickup  -H "authorization: Bearer $B"
curl -s -X POST localhost/api/orders/$ORDER/deliver -H "authorization: Bearer $B"
curl -s -X POST localhost/api/orders/$ORDER/complete -H "authorization: Bearer $A"
```

| Step | Who | Action | What to show | Mechanism being demonstrated |
|---|---|---|---|---|
| 1 | both | Log in as alice and bob in the two browser windows | Headers show each wallet at its seeded balance | — |
| 2 | admin | Register a new student (`POST /api/auth/register` or the student app's Sign Up) and log them in | Their header shows 100 credits within a second or two | `user.registered` from the User Service outbox → Credit Service welcome grant |
| 3 | alice (API) | Create the order (first `curl`), reward 10, 60 minutes | Admin portal → Orders lists it `OPEN`; alice's header drops by 10 and shows "Escrow: 10 C Held" | Synchronous `POST /api/credits/escrow/reserve` inside create; `order.created` published |
| 4 | bob (API) | Accept | alice's Alerts bell shows 1; the card reads "bob accepted your errand and will pick the items up next."; admin Orders shows `ACCEPTED` with bob as courier | Single-winner `updateMany` on `status = OPEN AND version = n`; `order.accepted` carries `courierUsername` from bob's token (F5.1.1) |
| 5 | bob / alice (API) | Repeat the accept with bob's token, then with alice's token on a fresh order | 409 (already claimed), 400 (self-accept) | Optimistic lock; self-accept refused |
| 6 | bob (API) | Pickup, then deliver | alice's Alerts add "picked up" and "delivered — Review the delivery and confirm it." | `order.in_transit`, `order.delivered` |
| 7 | alice (API) | Complete | bob's header rises by 10, alice's escrow returns to 0; `GET /api/credits/ledger` for both shows the settlement rows | `order.completed` → Credit Service settlement in a Serializable transaction, deduplicated on `eventId` |
| 8 | alice (API) | Create a second order, then `POST /api/orders/:id/cancel` | alice's wallet back to the pre-order balance; ledger shows reserve then refund | `order.cancelled` → refund |
| 9 | admin | RabbitMQ UI → Queues | `credit-service.events`, `notification-service.events`, their `.retry` and `.dlq` queues, all at 0 after the run | Retry and dead-letter topology |
| 10 | admin | Admin portal → Orders | Force-complete or unassign a test order | Admin overrides (#116) |

Fallback if the stack misbehaves on the day: `node scripts/uat/uat-notifications.mjs` (17 checks, publishes the events itself) and the screenshots from `uat-d2-ui.mjs`.

## 3. Consistency trade-offs

The team's decision, recorded in `docs/errand-specification.md`: the escrow **reserve** is synchronous (an errand must never be posted without credits held), while settlement, refunds and notifications are **eventually consistent** through the transactional outbox and RabbitMQ. Under normal conditions the window is about one outbox poll, 2 seconds.

| Failure | What happens | Where it is handled |
|---|---|---|
| Credit Service down when alice posts | The credit client retries 3 times, then the create fails with **400** "Credit service unavailable: …" (the service wraps every failed reserve in a validation error, so the client's 503 is not passed through); no order row, nothing published | `services/order-service/src/clients/credit.client.ts`, `order.service.ts` |
| Order Service crashes after the escrow hold but before the order insert | The create transaction never commits; a compensating `order.cancelled` refund is written to the outbox so the hold is released | `order.service.ts` `[create_order_failed_after_escrow_hold]` |
| Broker down | Outbox rows stay `PENDING`; the relay retries every 2 s and logs every 10th failure; everything drains on reconnect | `services/order-service/src/messaging/outbox.relay.ts` |
| Consumer crashes mid-event | Message is unacknowledged and redelivered; consumers deduplicate on `eventId` (`processed_credit_events`, `notifications.event_id` unique) | Credit and Notification consumers |
| Poison message (bad JSON, bad UUID) | Permanent failure: dead-lettered at once; the queue keeps draining | `classifyNotificationFailure`, credit equivalent |
| Transient failure (database hiccup) | Retry queue: credit 1 s × 5 attempts, notifications 2 s × 30, then dead letter | `config.ts` of each consumer |
| Two couriers accept at once | One `updateMany` wins; the other gets 409 and the feed refreshes | `order.repository.ts` |
| Serialisation conflict settling credits | Serializable transaction retried up to 9 times on P2034/P2002 | `services/credit-service/src/credits/store.ts` |
| Requester offline when the courier accepts | Row is stored before the push; the badge and board catch up from REST on reconnect | `createDeliver`, `useNotifications.ts` |
| Errand deadline passes unaccepted | Sweeper (every 30 s) marks it `EXPIRED` and publishes `order.expired`; escrow refunded | `expiry.sweeper.ts` |

What is **not** claimed: no performance numbers (issues #41, #74, #50 are deferred to Sprint 4); admin unassign publishes no event, so the requester is not told; and the student app has no live order flow (Post, Feed and Tasks are previews), so a mentor cannot click through create → accept in the UI. A failed escrow reserve surfaces as 400, not 503.

## 4. Evidence

- **Merged PRs:** #91 (credits, broker), #111 (notifications), #112 (orders, outbox), #116 (admin order management), #115 (CI orchestration), #120 (container signals), plus the F5.1.1 courier-name PR (link once opened).
- **CI on every push and PR** (`.github/workflows/ci.yml`): lint, build, typecheck, test-config, unit-tests, integration-tests (PostgreSQL), messaging-tests (PostgreSQL + RabbitMQ), migration-tests, seed-tests, acceptance-tests (full Compose stack), browser-uat (Chromium), and a final gate that needs all of them. Mapping in `docs/ci.md`.
- **Unit coverage of the lifecycle:** order-service 49 tests (state machine, single winner, sweeper, admin), notification-service 32 (event validation, mapping, hub), user-service 124 (tokens incl. the `username` claim, auth module, admin guards).
- **Acceptance drivers:** `scripts/uat/uat-notifications.mjs` (N0–N14: push order, courier name, redelivery, REST scoping and read state), `uat-d2-api.mjs`, `uat-d2-ui.mjs` (UD2–UD5 bell, toast, Alerts board).
- **Known open defects, with owners:** #42 Credit Service endpoints not all authenticated (ngkhengyang); #109 last-admin guard counts roles, not enabled admins (unassigned).

## 5. Open items before the appointment

1. Confirm the Week 10 date on #63 and set the rehearsal the day before.
2. Merge the courier-name PR, then re-run `npm test` on `main` and record the counts above.
3. Decide who drives each window (requester, courier, admin) and who runs the `curl` steps during the demo.
4. Decide whether to wire the student app's Post, Feed and Tasks tabs to `/api/orders` before the appointment, or to present the API-driven flow as above. No issue tracks this gap yet.
