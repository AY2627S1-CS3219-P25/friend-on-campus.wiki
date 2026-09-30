<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/services/order-service.md, credit-service.md and notification-service.md on main @ 43ce6f0. Facts as built; no rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Order, Credit and Notification Services (mocks)

These three services are still the in-memory mocks from the starter template. Each is a single `src/index.ts` with no database code, no authentication and no message-broker connection. All their data is lost on restart. They are scheduled for D3 (Order and Credit) and D4 (Notification); see [[Roadmap]].

Detail pages: [`docs/services/order-service.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/services/order-service.md), [`credit-service.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/services/credit-service.md), [`notification-service.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/services/notification-service.md).

## Order Service (:8003)

Intended: create an errand with a credit reservation, show open errands, accept with exactly one winning courier, pickup / completion / cancellation / expiry, publish lifecycle events (D1 F3, Order N1–N4).

| Method and path | Identity used today | Result |
|---|---|---|
| `GET /api/orders?status=&campusZone=` | none | `OrderDTO[]`; only `OPEN` orders without `status` |
| `GET /api/orders/:id` | none | `OrderDTO` or 404 |
| `GET /api/orders/user/activity?userId=` | `userId` query, else a hard-coded user | `{ requested, delivering, history }` |
| `POST /api/orders` | `x-user-id` header, else a hard-coded user | 201 `OrderDTO` (`OPEN`, expires in 30 min); 400 on missing `supplierId, itemDescription, dropoffLocation, rewardCredits` |
| `POST /api/orders/:id/accept` | `x-user-id` header | 200 (`ACCEPTED`); 409 if not `OPEN`; 400 own errand |
| `POST /api/orders/:id/pickup`, `/complete`, `/cancel` | none | status changed from any state, by anyone |

As built: create does not check the supplier exists or call the Credit Service; "publishing" `order.created` is a `console.log`; nothing expires orders; `version` is incremented but never compared. `order_db` exists with an `orders` table from the init SQL that nothing uses.

## Credit Service (:8004)

Intended: initial grant on registration; available, reserved and total balances; reserve on errand creation, settle on completion, release on cancellation or expiry; ledger; idempotency (D1 F4, Credit N1–N3).

| Method and path | Identity used today | Result |
|---|---|---|
| `GET /api/credits/wallet` | `x-user-id` header | `CreditWalletDTO`; an unknown user gets a new wallet with 100 available credits |
| `GET /api/credits/ledger` | `x-user-id` header | `CreditTransactionDTO[]` |
| `POST /api/credits/escrow/reserve` | body `orderId, requesterId, amount` | wallet, or 400 insufficient available |
| `POST /api/credits/escrow/settle` | body `orderId, requesterId, courierId, amount` | both wallets, or 400 insufficient escrow |
| `POST /api/credits/escrow/refund` | body `orderId, requesterId, amount` | wallet, or 400 insufficient escrow |

As built: `amount` is not validated; repeating a reserve, settle or refund applies it again; nothing links a settle to its reserve; transaction codes are `TX-` plus a random 4-digit number. Only `/api/credits/` with the trailing slash is routed by the gateway. How initial credits reach a new user is not written down: `UserRegisteredEvent` exists in `common-dtos`, but the User Service emits nothing.

## Notification Service (:8005)

Intended: notify the requester when a courier accepts and on later status changes, in real time over WebSocket, driven by order events from RabbitMQ; later a private chat per errand (D1 F5, F8).

| Interface | Behaviour today |
|---|---|
| WebSocket on `/` (`ws://localhost/ws/` through the gateway) | Sends `{ type: "CONNECTION_ACK" }` on connect; any JSON a client sends is re-broadcast to every client |
| `POST /api/notifications/broadcast` `{ title?, message? }` | Sends `SYSTEM_BROADCAST` to every client; reachable only on port 8005 (the gateway has no route for it) |
| `GET /health` | adds `activeWsClients` |

As built: no authentication on the socket, no mapping from a connection to a user, no RabbitMQ subscription, no heartbeat. The student app opens `/ws/` on load.

## What the mocks share

- Identity, where used, is whatever the client puts in `x-user-id`. None of them verify the access token.
- `DATABASE_URL`, `RABBITMQ_URL` and `CREDIT_SERVICE_URL` are set in compose and read into constants, but no code uses them.
- `docker-compose.yml` healthchecks hit their `/health` routes, and the gateway waits for them.
- No tests cover them; `scripts/test-d2-e2e.ts` does not touch them.
