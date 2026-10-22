<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-21
Scope: Refreshed to main @ 1bcd842 after the release check of 2026-10-21: Debezium CDC for all three outboxes (no polling relays), the student app's lifecycle buttons from PR #157, generate-jwt-keys without --print, the acceptance-run counts and the D3 Screenshots page in the evidence list. Facts only; the trade-offs remain the team's recorded decisions.
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153): updated D3 service table, demo script, and consistency trade-offs for the Approach B2 asynchronous reservation saga (202 PENDING -> OPEN/REJECTED), Debezium CDC outbox, RabbitMQ quorum queues, live student-app order UI wiring, resolved issue #42, and removed links to deleted docs/ files.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-18
Scope: Demo script now drives the order lifecycle through the API, since the student app's order tabs are local previews on main @ 7f2d972; failure-mode table: a failed escrow reserve surfaces as 400, not 503; open items extended.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-17
Scope: Wrote this page from the author's D3 design (demo script, failure-mode table, evidence list) against main @ a5e732b plus the F5.1.1 courier-name branch. Facts from the code, docker-compose.yml, the CI workflow, the merged PRs and issues #63, #42, #109. The consistency trade-offs are the author's decisions as recorded in docs/errand-specification.md and the design doc; no rationale written by the AI.
Author review: <to be completed by Reallyeasy1>
-->

# Milestone D3

The Week 10 progress check (issue #63): demonstrate the integrated order and credit lifecycle with asynchronous communication, describe the architecture and its consistency trade-offs, and show implementation evidence. **Appointment: to be confirmed** (Sprint 3 ends 2026-10-23).

## 1. What is built

All five services plus three Debezium CDC connectors run on `main` @ `1bcd842`; nothing is a mock any more.

| Service | Port | Role in the lifecycle | Built by |
|---|---|---|---|
| User Service | 8001 | Registration, login, Ed25519 access tokens (with `username` claim); writes `user.registered` to its outbox, which `debezium-user` publishes | #76, #85, #91, #121, #156 |
| Supplier Service | 8002 | Pickup points; the Order Service checks the supplier is active before creating an errand | #92, #114 |
| Order Service | 8003 | State machine `PENDING → OPEN → ACCEPTED → IN_TRANSIT → DELIVERED → COMPLETED` (plus `REJECTED`, `CANCELLED`, `EXPIRED`), single-winner claim with optimistic locking, transactional outbox tailed by `debezium-order`, `credit.reservation.*` consumer, expiry sweeper, admin overrides (cancel, complete, unassign, dispute cancel) | #112, #116, #127, #144, #153, #157 |
| Credit Service | 8004 | Wallets and ledger; reserves escrow from `order.reservation.requested` and emits `credit.reservation.succeeded` / `credit.reservation.failed` through `credit_outbox_events`, tailed by `debezium-credit`; settles and refunds by consuming `order.completed`, `order.cancelled`, `order.expired`; welcome grant of 100 credits on `user.registered` | #91, #127, #156 |
| Notification Service | 8005 | Consumes all `order.*` keys; stores one row per event and pushes it over an authenticated WebSocket; REST list, mark read, read all | #111 |
| Gateway | 80 | `/api/*` to the services, `/ws/` to notifications, `/admin/` to the admin portal | #105 |

Broker: one durable topic exchange `campus.events` in the `campus` vhost, routing key = event type, one RabbitMQ **Quorum Queue** (`x-queue-type: quorum`) per consumer (`order-service.events`, `credit-service.events`, `notification-service.events`) with native `x-delivery-count` retry tracking and a dead-letter queue (`.dlq`). Full event table: [[Architecture]].

## 2. Demo script (about 10 minutes)

Set-up as in [[D2 Demo Script]] §0: copy `.env.example` to `.env`, run `npm run generate:jwt-keys` once and paste the two printed keys into `.env`, then `docker compose up --build -d`. Seed accounts `alice`, `bob` (`STUDENT`), `admin` (`ADMIN`), password `Password123!`. Open two browser windows at `http://localhost/`: alice (requester) and bob (courier); their headers show the live wallet and escrow, and the Alerts bell is live. Admin portal at `http://localhost/admin/` (Orders page is live). RabbitMQ management UI at `http://localhost:15672/` (`campus_admin`, vhost `campus`).

Both the **student app** (Post and Feed since PR #126; pickup, deliver, confirm-delivery and cancel buttons in the Tasks tab since PR #157) and the **HTTP API** (`curl`) can drive the full order lifecycle. Screenshots of every step: [[D3 Screenshots]].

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
| 3 | alice | Create the order (student app Post tab, acceptance duration 60 minutes, or `curl`), reward 10 | Returns `202 Accepted` (`PENDING`); within ~1 s transitions to `OPEN` once escrow is reserved; alice's header drops by 10 and shows "Escrow: 10 C Held" | Asynchronous reservation saga: `order.reservation.requested` (Debezium CDC) → Credit Service reserve → `credit.reservation.succeeded` → `OPEN` + `order.created` |
| 4 | bob | Accept | alice's Alerts bell shows 1; the card reads "bob accepted your errand and will pick the items up next."; admin Orders shows `ACCEPTED` with bob as courier | Single-winner `updateMany` on `status = OPEN AND version = n`; `order.accepted` carries `courierUsername` from bob's token (F5.1.1) |
| 5 | bob / alice | Repeat the accept with bob's token, then with alice's token on a fresh order | 409 (already claimed), 400 (self-accept) | Optimistic lock; self-accept refused |
| 6 | bob | Tasks tab → Tasks accepted → **Mark Picked Up** (`IN_TRANSIT`), then **Mark Delivered** (`DELIVERED`) | alice's Alerts add "picked up" and "delivered — Review the delivery and confirm it." | `order.in_transit`, `order.delivered` |
| 7 | alice | Tasks tab → Tasks posted → **Confirm Delivery** | bob's header rises by 10, alice's escrow returns to 0; `GET /api/credits/ledger` for both shows the settlement rows | `order.completed` → Credit Service settlement in a Serializable transaction, deduplicated on `eventId` |
| 8 | alice | Create a second order, then **Cancel Errand** in Tasks posted (or `POST /api/orders/:id/cancel`) | alice's wallet back to the pre-order balance; ledger shows reserve then refund | `order.cancelled` → refund |
| 9 | admin | RabbitMQ UI → Queues | Quorum queues `order-service.events`, `credit-service.events`, `notification-service.events`, and their `.dlq` queues, all at 0 after the run | Quorum queue retry (`x-delivery-count`) and dead-letter topology |
| 10 | admin | Admin portal → Errands & Orders | Force Cancel, Unassign Courier, Force Complete or Dispute Cancel a test order; every action asks for an audit reason | Admin overrides (#116, #157) |

Fallback if the stack misbehaves on the day: `node scripts/uat/uat-notifications.mjs` and `uat-cdc.mjs` (both publish or trigger the events themselves) and the screenshots on [[D3 Screenshots]].

## 3. Consistency trade-offs

The team's decision (Approach B2 Asynchronous Reservation Saga): order creation, escrow reservation, settlement, refunds and notifications are **eventually consistent** through transactional outboxes (Debezium WAL CDC on `user_db`, `order_db` and `credit_db`: containers `debezium-user`, `debezium-order`, `debezium-credit`) and RabbitMQ quorum queues. `POST /api/orders` returns `202 Accepted` with `status: "PENDING"` and only transitions to `OPEN` after `credit.reservation.succeeded` confirms that credits are held in escrow (or to `REJECTED` on `credit.reservation.failed`).

| Failure | What happens | Where it is handled |
|---|---|---|
| Insufficient credits when alice posts | `POST /api/orders` returns `202 PENDING`; Credit Service consumes `order.reservation.requested`, emits `credit.reservation.failed`, and Order Service transitions the order to `REJECTED` with `rejectionReason` | `services/credit-service/src/credits/service.ts`, `services/order-service/src/orders/order.service.ts` |
| Credit Service or Broker down when alice posts | Order commits as `PENDING` with `order.reservation.requested` in `outbox_events`; once the broker and Credit Service recover, the reservation completes (`OPEN`, or `EXPIRED` + `order.expired` refund if `expiresAt` already passed) | `debezium-order`, `debezium-credit`, `order.service.ts` |
| Consumer crashes mid-event | Message is unacknowledged and redelivered on the quorum queue; consumers deduplicate on `eventId` (`processed_credit_events`, `notifications.event_id` unique, and conditional `PENDING` status checks) | Order, Credit and Notification consumers |
| Poison message (bad JSON, bad UUID) | Permanent failure (`ConsumerStatus.DROP`): dead-lettered at once to `.dlq`; the queue keeps draining | `@campus-errand/messaging`, failure classifiers |
| Transient failure (database hiccup) | Quorum queue `x-delivery-count`: sleeps `retryDelayMs` and returns `ConsumerStatus.REQUEUE` (order and credit 1 s × 5 attempts, notifications 2 s × 30), then `DROP` to `.dlq` | `@campus-errand/messaging` |
| Two couriers accept at once | One `updateMany` wins; the other gets 409 and the feed refreshes | `order.repository.ts` |
| Serialisation conflict settling credits | Serializable transaction retried up to 9 times on P2034/P2002 | `services/credit-service/src/credits/store.ts` |
| Requester offline when the courier accepts | Row is stored before the push; the badge and board catch up from REST on reconnect | `createDeliver`, `useNotifications.ts` |
| Errand deadline passes unaccepted | Sweeper (every 30 s) marks it `EXPIRED` and publishes `order.expired`; escrow refunded | `expiry.sweeper.ts` |

## 4. Evidence

- **Merged PRs:** #91 (credits, broker), #111 (notifications), #112 (orders, outbox), #116 (admin order management), #115 (CI orchestration), #120 (container signals), #121 (courier username), #126 (student-app order wiring), #127 (Approach B2 reservation saga, Debezium outbox CDC), #144 and #156 (CDC for every outbox, polling relays removed), #145 (quorum queues), #153 (order query filters), #155 (Debezium start fix), #157 (student lifecycle buttons, admin dispute cancel).
- **CI on every push and PR** (`.github/workflows/ci.yml`): lint, build, typecheck, test-config, unit-tests, integration-tests (PostgreSQL), messaging-tests (PostgreSQL + RabbitMQ), migration-tests, seed-tests, acceptance-tests (full Compose stack), browser-uat (Chromium), and a final gate that needs all of them. See [[Testing and Evidence]].
- **Acceptance run on `main` @ 1bcd842, 2026-10-21, Docker stack through the gateway:** `uat-d2-api.mjs` 62/62, `uat-notifications.mjs` 17/17, `uat-cdc.mjs` 7/7 (registration grant, reservation, refund over CDC), `uat-d2-ui.mjs` 40/40 (Chromium, including UO1–UO6: post, accept, pick up, deliver, confirm, cancel in the student app), plus a 24-check order-lifecycle driver (202 `PENDING` → `OPEN`, accept conflicts, pickup, deliver, complete, cancel, expiry, notifications). Details on [[Testing and Evidence]]; screens on [[D3 Screenshots]].
- **Release-blocking defect found by that check and fixed:** Debezium Server crash-looped on start because Quarkus expanded `${routedByValue}` to null, so no order event was ever published and orders stayed `PENDING` (PR #155).
- **Resolved & open defects:** #42 Credit Service unauthenticated reserve endpoint **resolved** (`403` at gateway, `404` on service); #109 last-admin guard counts roles, not enabled admins (open).

## 5. Open items before the appointment

1. Confirm the Week 10 date on #63 and set the rehearsal the day before.
2. Re-run `npm test` on `main` and record the latest counts.
3. Decide who drives each window (requester, courier, admin) during the demo.
