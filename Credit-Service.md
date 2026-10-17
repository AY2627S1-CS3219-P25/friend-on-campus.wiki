<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Wrote this wiki page from services/credit-service (config.ts, credits/routes.ts, service.ts, store.ts, events.ts, consumer.ts, messaging/rabbitmq.ts, schema.prisma, migration, seed, tests), packages/common-dtos, docker-compose.yml and docker/rabbitmq/definitions.json on main @ 7f2d972. Facts as built; no rationale or design content.
Author review: <to be completed by huangjiaxi1111>
-->

# Credit Service

Port **8004**, database **`credit_db`**, entry `services/credit-service/src/index.ts`. Owns wallets (available, escrow, total earned), the ledger, the welcome grant and the escrow of every order: reserve over HTTP when an order is created, settle to the courier on `order.completed`, refund on `order.cancelled` / `order.expired`. Built in PR #91.

Repository specification: [`docs/errand-specification.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/errand-specification.md) (credit economy and escrow model).

## Run

```bash
npm run db:generate --workspace=@campus-errand/credit-service
npm run db:deploy   --workspace=@campus-errand/credit-service
npm run db:seed     --workspace=@campus-errand/credit-service   # needs the User Service running and seeded
npm run dev:credit
```

In Docker the container start command runs `prisma migrate deploy`, then the seed (a failure is logged and start-up continues), then `exec node dist/index.js`. Compose starts it after postgres, rabbitmq and a healthy user-service, with `restart: unless-stopped`.

## Configuration (`src/config.ts`)

| Variable | Used for | Default |
|---|---|---|
| `PORT` | HTTP port | `8004` |
| `DATABASE_URL` | Prisma connection | `postgresql://postgres:postgres@localhost:5432/credit_db` (Compose: `…@postgres:5432/credit_db`) |
| `USER_SERVICE_URL` | seed only: log in as the seeded users to read their ids | `http://localhost:8001` (Compose: `http://user-service:8001`) |
| `JWT_PUBLIC_KEY` | access-token verification | required; start-up fails without it |
| `JWT_ISSUER`, `JWT_AUDIENCE` | required `iss` / `aud` | `friend-on-campus-user-service`, `friend-on-campus-services` |
| `RABBITMQ_URL` | consumer connection | `amqp://credit_service:credit-service-dev@localhost:5672/campus` (Compose: `…@rabbitmq:5672/campus`) |
| `CREDIT_EXCHANGE` | exchange bound to | `campus.events` |
| `CREDIT_QUEUE` | main queue | `credit-service.events` |
| `CREDIT_RETRY_EXCHANGE`, `CREDIT_RETRY_QUEUE` | delayed retry | `credit-service.events.retry` |
| `CREDIT_DLX`, `CREDIT_DLQ` | dead letter | `campus.events.dlx`, `credit-service.events.dlq` |
| `CREDIT_RETRY_DELAY_MS` | delay before a retry | `1000` |
| `CREDIT_RETRY_LIMIT` | retries before dead-lettering | `5` |

## API (mounted at `/api/credits`)

| Method and path | Auth | Body | Success | Errors |
|---|---|---|---|---|
| `GET /wallet` | access token; the wallet of the token's `userId` | — | 200 `{ success, data: CreditWalletDTO }` | 401; 404 `Wallet not found` |
| `GET /ledger` | access token | — | 200 `{ data: CreditTransactionDTO[] }`, rows where the caller is sender or receiver, newest first | 401 |
| `POST /escrow/reserve` | none (service-to-service; called by the Order Service; also routed by the gateway, issue #42) | `{ orderId, requesterId, amount }` | 200 `{ data: CreditWalletDTO, message: "Escrow reserved successfully" }` | 400 bad UUID / amount, insufficient available credits; 409 same `orderId` with a different requester or amount |

`orderId` and `requesterId` must be UUIDs; `amount` an integer 1–2147483647. There are no HTTP routes for settle or refund.

Wallet (`CreditWalletDTO`):

```json
{ "success": true, "data": { "userId": "95a7…", "availableCredits": 90, "escrowCredits": 10, "totalEarnedCredits": 0, "updatedAt": "2026-10-18T10:00:00.000Z" } }
```

Ledger entry (`CreditTransactionDTO`):

```json
{ "id": "…", "transactionCode": "TX-9f2c…", "fromUserId": "95a7…", "toUserId": null, "orderId": "0b8e…",
  "amount": 10, "transactionType": "ESCROW_HOLD", "description": "Escrow hold for order 0b8e…", "createdAt": "2026-10-18T10:00:00.000Z" }
```

`GET /health` (process up) and `GET /ready` (consumer connected and database answers).

## Events consumed

Queue `credit-service.events`, bound to `campus.events`. Topology, retry and dead-letter mechanics: [[Architecture]].

| Routing key | Fields read | Action |
|---|---|---|
| `user.registered` | `userId`, `email`, `initialGrant` | Create the wallet with `initialGrant` available and a `WELCOME_GRANT` ledger row (100 from the User Service) |
| `order.completed` | `orderId`, `requesterId`, `courierId`, `rewardCredits` | Settle: requester escrow − amount; courier available + amount and total earned + amount; `ESCROW_RELEASE` |
| `order.cancelled`, `order.expired` | `orderId`, `requesterId`, `rewardCredits` | Refund: requester escrow − amount, available + amount; `ESCROW_REFUND` |

Validation before any write: valid JSON object; `eventType` equals the routing key; `eventId` and ids are UUIDs; `timestamp` is ISO-8601 UTC (`…Z`, optional milliseconds); amounts integers 1–2147483647; `email` well-formed, ≤ 254. The service publishes nothing to `campus.events`.

## Behaviour

### Escrow rules

| Operation | Precondition | Effect | Repeat |
|---|---|---|---|
| reserve (HTTP) | no escrow row for `orderId`; available ≥ amount | escrow row `RESERVED`; available − amount, escrow + amount; `ESCROW_HOLD` | identical repeat returns the wallet unchanged, even after settle or refund; different requester or amount → 409 |
| settle (`order.completed`) | escrow row exists with the same requester and amount; not `REFUNDED` | `RESERVED` → `SETTLED` with `courierId`; balances as above | already `SETTLED` with the same courier → no change; another courier → conflict |
| refund (`order.cancelled` / `order.expired`) | escrow row exists with the same requester and amount; not `SETTLED` | `RESERVED` → `REFUNDED`; balances as above | already `REFUNDED` → no change |

- A wallet that does not exist yet is created on first reserve or settle, with 100 credits, a `credit_grants` row and a `WELCOME_GRANT` ledger row. A wallet without a grant row, or a grant with a different amount, is a conflict.
- Missing escrow, requester / amount mismatch, settle after refund and refund after settle are conflicts (`CreditConflict`, 409 over HTTP; permanent failure on the queue → dead-letter).
- Ledger codes are `TX-` + 24 hex characters. Types: `WELCOME_GRANT`, `ESCROW_HOLD`, `ESCROW_RELEASE`, `ESCROW_REFUND`.
- Balance changes are conditional updates (`available ≥ x`, `escrow ≥ x`); the database also enforces `available_credits ≥ 0`, `escrow_credits ≥ 0`, positive amounts, the three escrow states and `SETTLED` ⇔ `courier_id` present.

### Transactions and idempotency

- Every operation runs in one `Serializable` Prisma transaction (max wait 5 s, timeout 10 s). On `P2034` (serialization failure) or `P2002` (unique violation) the whole transaction is retried, up to 9 retries with 5 ms × attempt backoff.
- Each consumed event is recorded in `processed_credit_events` (`event_id`, `event_type`, `fingerprint` = SHA-256 of the validated event) in the same transaction as its effect. The same `eventId` with the same fingerprint is skipped; with different content it is a conflict and goes to the dead-letter queue.
- Failure classes: invalid event and business conflict → permanent; Prisma `P2000, P2003, P2004, P2005, P2006, P2007, P2011, P2020` → permanent; anything else → transient (retried 5 times, 1 s apart, then dead-lettered).
- A broker or channel failure closes the consumer and exits the process with code 1; Compose restarts it.

### Seed

`src/database/seed.ts` logs in to the User Service as `alice@u.nus.edu`, `bob@u.nus.edu` and `admin@nus.edu.sg` (`Password123!`), reads each user id, logs out, then initialises each wallet once (100 credits). Existing wallets, grants and ledgers are kept.

## Data

`src/database/prisma/schema.prisma`, migration `20260924050000_init` (one squashed migration; needs an empty `credit_db`).

| Table | Columns | Notes |
|---|---|---|
| `credit_wallets` | `user_id` uuid PK, `available_credits` int default 100, `escrow_credits` int default 0, `total_earned_credits` int default 0, `created_at`, `updated_at` | CHECK available ≥ 0, escrow ≥ 0 |
| `credit_transactions` | `id` uuid PK, `transaction_code` varchar(30) unique, `from_user_id`?, `to_user_id`?, `order_id`?, `amount` int, `transaction_type` varchar(30), `description` text?, `created_at` | CHECK amount > 0 |
| `credit_grants` | `user_id` uuid PK, `amount` int, `created_at` | one welcome grant per user; CHECK amount > 0 |
| `credit_escrows` | `order_id` uuid PK, `requester_id`, `courier_id`?, `amount` int, `state` varchar(16), `created_at`, `updated_at` | CHECK state in `RESERVED, SETTLED, REFUNDED`; CHECK `SETTLED` ⇔ courier set |
| `processed_credit_events` | `event_id` uuid PK, `event_type` varchar(64), `fingerprint` varchar(64), `processed_at` | event dedupe |

Diagram: [[Data Model]].

## Tests

All need PostgreSQL; the messaging suite also RabbitMQ (the `credit_test` broker account). Each is a script that prints `PASS` lines.

| Command | File | Covers |
|---|---|---|
| `test:integration` | `tests/credits.integration.test.ts` | 404 on a missing wallet without writes; JWT validation and wallet / ledger ownership; HTTP reserve, removed settle / refund routes, validation, concurrent create / reserve / settle, rollback on database failure |
| `test:messaging` | `tests/messaging.integration.test.ts` | Real RabbitMQ: grants, HTTP and event idempotency, concurrency, confirms and returns, DLQ, retries, readiness, durable retry across restart, redelivery after a crash between commit and ack |
| `test:migration` | `tests/migration.integration.test.ts` | The migration creates five empty tables and enforces the uniqueness and CHECK constraints |
| `test:seed` | `tests/seed.integration.test.ts` | Three 100-credit wallets with one grant each; balances and ledger kept on concurrent reruns; session cleanup |

Commands run with `--workspace=@campus-errand/credit-service`. See [[Testing and Evidence]].
