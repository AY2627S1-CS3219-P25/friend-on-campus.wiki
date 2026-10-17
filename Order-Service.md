<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Wrote this wiki page from services/order-service (config.ts, order.routes.ts, order.service.ts, order.repository.ts, outbox.relay.ts, event.publisher.ts, expiry.sweeper.ts, clients/, schema.prisma, migration, seed, tests), packages/common-dtos and docker-compose.yml on main @ 7f2d972. Facts as built; no rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Order Service

Port **8003**, database **`order_db`**, entry `services/order-service/src/index.ts`. Owns the errand lifecycle: create with a synchronous escrow reserve, list and search, single-winner accept, pickup, deliver, requester confirmation, cancellation, expiry, and admin cancel / complete / unassign. Publishes the seven `order.*` events through a transactional outbox. Built in PR #112; admin routes in PR #116; `courierUsername` on events in PR #121.

Repository specification: [`docs/errand-specification.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/errand-specification.md).

## Run

```bash
npm run db:generate --workspace=@campus-errand/order-service
npm run db:deploy   --workspace=@campus-errand/order-service
npm run db:seed     --workspace=@campus-errand/order-service
npm run dev:order
```

In Docker the container start command runs `prisma migrate deploy`, then the seed (a failure is logged and start-up continues), then `exec node dist/index.js`.

## Configuration (`src/config.ts`)

| Variable | Used for | Default | Compose value |
|---|---|---|---|
| `PORT` | HTTP port | `8003` | `8003` |
| `DATABASE_URL` | Prisma connection | `postgresql://postgres:postgres@localhost:5432/order_db` | `…@postgres:5432/order_db` |
| `CREDIT_SERVICE_URL` | escrow reserve calls | `http://localhost:8004` | `http://credit-service:8004` |
| `SUPPLIER_SERVICE_URL` | supplier lookup | `http://localhost:8002` | `http://supplier-service:8002` |
| `JWT_PUBLIC_KEY` | access-token verification | empty (start-up fails unless `ORDER_DEV_AUTH=1`) | from `.env`, required |
| `JWT_ISSUER`, `JWT_AUDIENCE` | required `iss` / `aud` | `friend-on-campus-user-service`, `friend-on-campus-services` | same |
| `RABBITMQ_URL` | publisher connection | `amqp://order_service:order-service-dev@localhost:5672/campus` | `…@rabbitmq:5672/campus` |
| `EVENTS_EXCHANGE` | exchange published to | `campus.events` | not set |
| `RABBITMQ_TIMEOUT_MS` | broker connect timeout (≥ 1000) | `5000` | not set |
| `EXPIRY_SWEEPER_INTERVAL_MS` | expiry sweep period (≥ 5000) | `30000` | not set |
| `OUTBOX_RELAY_INTERVAL_MS` | outbox poll period (≥ 500) | `2000` | not set |
| `OUTBOX_BATCH_SIZE` | outbox rows per poll (≥ 1) | `20` | not set |
| `ORDER_DEV_AUTH` | `1` or `true`: with no `JWT_PUBLIC_KEY`, identity is taken from the `x-user-id` (and `x-user-role`) headers | unset | not set |

## API (mounted at `/api/orders`; every route needs an access token)

`:id` is the order uuid or its `orderCode` (`ORD-` + 8 hex characters).

| Method and path | Who | Body | Success |
|---|---|---|---|
| `GET /` | any token | — | 200 `{ success, data: OrderDTO[], total }` |
| `GET /user/activity` | any token | — | 200 `{ data: { requested, delivering, history } }` for the caller |
| `GET /:id` | any token | — | 200 `{ data: OrderDTO }` |
| `POST /` | any token (becomes the requester) | `CreateOrderRequest` | 201 `{ data: OrderDTO, message: "Order created and escrow reserved successfully" }` |
| `POST /:id/accept` | any token except the requester | optional `{ courierContactNote }` (≤ 255) | 200 `ACCEPTED` order |
| `POST /:id/pickup` | assigned courier | — | 200 `IN_TRANSIT` order |
| `POST /:id/deliver` | assigned courier | — | 200 `DELIVERED` order |
| `POST /:id/complete` | requester | — | 200 `COMPLETED` order |
| `POST /:id/cancel` | requester | — | 200 `CANCELLED` order |
| `POST /:id/admin/cancel` | ADMIN | `{ reason, expectedVersion? }` | 200 `CANCELLED` order |
| `POST /:id/admin/complete` | ADMIN | `{ reason, expectedVersion? }` | 200 `COMPLETED` order |
| `POST /:id/admin/unassign` | ADMIN | `{ reason, expectedVersion? }` | 200 `OPEN` order, courier cleared |

List query parameters:

| Parameter | Effect |
|---|---|
| `status` | absent or `OPEN`: `OPEN` orders with `expiresAt` in the future; `ALL`: every order; any other value: that status (upper-cased) |
| `campusZone` | case-insensitive equality |
| `search` | case-insensitive "contains" over `orderCode`, `itemDescription`, `dropoffLocation`, `supplierName` |
| `page`, `limit` | integers ≥ 1; `limit` ≤ 100, default 50; newest first |

Activity: `requested` = the caller's own orders that are not `COMPLETED`, `CANCELLED`, `EXPIRED` or past `expiresAt`; `delivering` = orders the caller couriers in `ACCEPTED`, `IN_TRANSIT`, `DELIVERED`; `history` = the caller's own finished or expired orders plus `COMPLETED` orders the caller couriered.

Create request (`CreateOrderRequest`):

```json
{
  "supplierId": "4f6c2c1e-…",
  "itemDescription": "1x Iced Latte, less ice",
  "dropoffLocation": "COM1 Level 2 lounge",
  "rewardCredits": 10,
  "durationMinutes": 30,
  "specialNotes": "Oat milk if available",
  "requesterContactNote": "Grey backpack"
}
```

| Field | Rule |
|---|---|
| `supplierId` | required UUID; the supplier must exist and be active |
| `itemDescription` | required, trimmed, ≤ 1000 |
| `dropoffLocation` | required, trimmed, ≤ 255 |
| `rewardCredits` | required positive integer; reserved from the requester's available credits |
| `durationMinutes` | optional integer 30–1440, default 30; sets `expiresAt` |
| `specialNotes`, `requesterContactNote` | optional, ≤ 1000 and ≤ 255 |

Response `data` (`OrderDTO`):

```json
{
  "id": "0b8e…", "orderCode": "ORD-3FA91C0D", "requesterId": "95a7…", "courierId": null,
  "supplierId": "4f6c…", "supplierName": "<supplier name>", "campusZone": "<supplier campus zone>",
  "itemDescription": "1x Iced Latte, less ice", "specialNotes": "Oat milk if available",
  "dropoffLocation": "COM1 Level 2 lounge", "requesterContactNote": "Grey backpack",
  "rewardCredits": 10, "status": "OPEN", "expiresAt": "2026-10-18T10:30:00.000Z",
  "acceptedAt": null, "pickedUpAt": null, "deliveredAt": null, "completedAt": null,
  "createdAt": "2026-10-18T10:00:00.000Z", "version": 1
}
```

`supplierName` and `campusZone` are copied from the Supplier Service at creation (`campusZone` falls back to `Campus`).

Errors: body `{ success: false, error }`.

| Status | When |
|---|---|
| 400 | validation failure; supplier missing or inactive; escrow reserve refused (text from the Credit Service, e.g. insufficient credits); accepting one's own errand; bad `page` / `limit`; invalid JSON |
| 401 | no or invalid token (`MISSING_TOKEN`, `INVALID_TOKEN`, `TOKEN_EXPIRED` from `@campus-errand/auth`) |
| 403 | not the assigned courier / not the requester; admin route without `ADMIN` |
| 404 | order not found |
| 409 | wrong state for the action; already claimed; expired; concurrent modification; `expectedVersion` mismatch |
| 503 | Supplier Service unreachable |

`GET /health` (process up) and `GET /ready` (database answers; 503 while stopping).

## Behaviour

### State machine

| Action | Who | From | To | Event |
|---|---|---|---|---|
| create | requester | — | `OPEN` | `order.created` |
| accept | any user but the requester | `OPEN`, `expiresAt` in the future | `ACCEPTED` (`courierId`, `acceptedAt`, `courierContactNote` set) | `order.accepted` |
| pickup | assigned courier | `ACCEPTED` | `IN_TRANSIT` (`pickedUpAt`) | `order.in_transit` |
| deliver | assigned courier | `IN_TRANSIT` | `DELIVERED` (`deliveredAt`) | `order.delivered` |
| complete | requester | `DELIVERED` | `COMPLETED` (`completedAt`) | `order.completed` |
| cancel | requester | `OPEN`, `ACCEPTED` | `CANCELLED` (`courierId` cleared) | `order.cancelled` |
| expire | sweeper | `OPEN` with `expiresAt` ≤ now | `EXPIRED` | `order.expired` |
| admin cancel | ADMIN | `OPEN`, `ACCEPTED`, `IN_TRANSIT`, `DELIVERED` | `CANCELLED` | `order.cancelled` |
| admin complete | ADMIN | `DELIVERED` | `COMPLETED` | `order.completed` |
| admin unassign | ADMIN | `ACCEPTED` | `OPEN` (`courierId`, `acceptedAt`, `courierContactNote` cleared) | none |

Admin actions need `reason` (1–500 characters) and append `[Admin Cancel by <adminId>: <reason>]` (or `Force-Complete`, `Courier Unassign`) to `specialNotes`. `OrderStatus` in `common-dtos` also lists `DISPUTED`; no route sets it.

Events from accept, pickup and deliver carry `courierUsername` when the caller's token has the `username` claim; `order.completed` carries `courierId` and `rewardCredits`; `order.cancelled` and `order.expired` carry `rewardCredits`.

### Concurrency

- Every transition runs in one transaction: read the row, check actor and state, then `updateMany` with `WHERE id, status = <expected>, version = <read version>` (plus `courierId` or `requesterId` where relevant) and `version + 1`. Zero rows updated → 409. The outbox row is inserted in the same transaction.
- Accept: of concurrent accepts on one `OPEN` order exactly one updates the row; the others get 409 ("already claimed" or "claimed by another courier concurrently").
- Admin routes additionally compare the optional `expectedVersion` with the stored `version` (409 on mismatch).
- Expiry sweeper: every `EXPIRY_SWEEPER_INTERVAL_MS`, up to 50 `OPEN` orders with `expiresAt` ≤ now, each in its own transaction with `WHERE status = 'OPEN'`, so an order accepted in between is not expired.

### Create and escrow

Supplier lookup, then a synchronous `POST /api/credits/escrow/reserve` (up to 3 attempts on 5xx or network errors), then the order insert and `order.created` outbox row in one transaction. If the insert fails after a successful reserve, a compensating `order.cancelled` outbox row is written (up to 5 attempts) and the request answers 500. Settlement and refund are done by the Credit Service from `order.completed`, `order.cancelled` and `order.expired`. See [[Architecture]].

### Outbox relay

Polls `outbox_events` with status `PENDING` oldest first, every `OUTBOX_RELAY_INTERVAL_MS`, and right after each write. Publishes to `campus.events` with routing key = `eventType`, `persistent`, `mandatory`, publisher confirms (10 s timeout), `contentType: application/json`, `messageId` = `eventId`. Confirmed → `DELIVERED`; failed → stays `PENDING`, `retry_count` + 1, and the batch stops; unparseable payload → `FAILED`.

## Data

`src/database/prisma/schema.prisma`, migration `20261007120000_init_order_service`.

| Table | Columns | Notes |
|---|---|---|
| `orders` | `id` uuid PK, `order_code` varchar(20) unique, `requester_id` uuid, `courier_id` uuid?, `supplier_id` uuid, `supplier_name` varchar(128)?, `campus_zone` varchar(64)?, `item_description` text, `special_notes` text?, `dropoff_location` varchar(255), `requester_contact_note` varchar(255)?, `courier_contact_note` varchar(255)?, `reward_credits` int (CHECK > 0), `status` varchar(30) default `OPEN`, `expires_at`, `accepted_at`?, `picked_up_at`?, `delivered_at`?, `completed_at`?, `created_at`, `updated_at`, `version` int default 1 | indexes on (`status`, `expires_at`), `requester_id`, `courier_id` |
| `outbox_events` | `id` uuid PK, `event_type` varchar(64), `payload` text (the event JSON), `status` varchar(20) default `PENDING`, `retry_count` int, `created_at`, `updated_at` | index on (`status`, `created_at`) |

Seed (`src/database/seed.ts`): when `orders` is empty, inserts two `OPEN` orders (`ORD-98214`, `ORD-54312`) with placeholder requester and supplier uuids and `expiresAt` 180 days ahead. It writes no outbox rows and no escrow in `credit_db`. Diagram: [[Data Model]].

## Tests

- Unit, 49 (`npm run test:unit --workspace=@campus-errand/order-service`, `node --test` via tsx): `test/order.service.test.ts` (create validation, insufficient funds, supplier missing / inactive / unavailable, compensating refund and its retries, accept with and without `courierUsername`, self-accept, single winner, expired accept, happy path to `COMPLETED`, actor checks, cancel rules, expiry sweeper, activity partition, admin cancel / complete / unassign and `expectedVersion`), `test/app.test.ts` (HTTP routes, 401 without a token, 409 on a second claim, 400 on bad paging, 403 for students on admin routes), `test/outbox.relay.test.ts` (delivered, retry kept `PENDING`, poisoned payload `FAILED`).
- No integration or acceptance script under `scripts/` calls the `/api/orders` routes. `scripts/uat/uat-notifications.mjs` and `uat-d2-ui.mjs` (UD3) publish order events straight to the broker as `order_service` instead.

See [[Testing and Evidence]].
