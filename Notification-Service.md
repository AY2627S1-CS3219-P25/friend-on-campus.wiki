<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added a "How it works" section: component, event-to-notification, WebSocket session and socket-state diagrams (Mermaid) with descriptions, drawn from services/notification-service on main @ 6327aac. No design or rationale content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Wrote this wiki page from services/notification-service (config.ts, index.ts, notifications/routes.ts, store.ts, events.ts, ws/hub.ts, messaging/rabbitmq.ts, schema.prisma, migration, tests), packages/common-dtos, docker-compose.yml, gateway/nginx.conf and scripts/uat/uat-notifications.mjs on main @ 7f2d972. Facts as built; notification text quoted from events.ts; no rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Notification Service

Port **8005**, database **`notification_db`**, entry `services/notification-service/src/index.ts`. Consumes order events from RabbitMQ, stores a notification for the requester when a courier accepts, picks up or delivers their errand, pushes it over an authenticated WebSocket, and serves the history over REST. Built in PR #111; courier name in the acceptance text in PR #121.

## How it works

Diagrams drawn from the code on main @ 6327aac (service code unchanged since 7f2d972).

### Components

```mermaid
flowchart LR
  MQ{{"campus.events"}} -->|"the seven order.* keys"| Q["notification-service.events"]
  Q --> CONS["messaging/rabbitmq.ts<br/>prefetch 1, manual ack"]
  CONS --> EV["notifications/events.ts<br/>parseOrderEvent, toNotification"]
  EV --> DEL["createDeliver<br/>store first, then push"]
  DEL --> ST["notifications/store.ts"]
  ST --> DB[("notification_db<br/>notifications")]
  DEL --> HUB["ws/hub.ts<br/>open sockets filed by userId"]
  HUB --> WS["WebSocket clients<br/>(student app bell and Alerts)"]
  APP["student app"] -->|"GET /api/notifications<br/>PATCH /:id/read, POST /read-all<br/>(Bearer token)"| R["notifications/routes.ts"]
  R --> ST
  APP -->|"ws://host/ws/ (gateway)<br/>forwarded to the service root"| HUB
  CONS -->|"transient failure"| RQ["notification-service.events.retry<br/>2 s delay, 30 retries"] --> Q
  CONS -->|"invalid event or retry limit"| DLQ["notification-service.events.dlq<br/>via notification-service.events.dlx"]
```

REST and WebSocket share one HTTP server (`index.ts` attaches a `WebSocketServer` to the Express server). The consumer is the only writer of `notifications`; the REST routes only read and mark rows read, scoped to the token's user.

### From an order event to a notification

```mermaid
flowchart TD
  E["order.* message from the queue"] --> P{"parseOrderEvent"}
  P -- "not a JSON object, eventType differs from the routing key,<br/>bad UUID or timestamp, orderCode longer than 32,<br/>courierUsername empty or longer than 50" --> DL["InvalidNotificationEvent:<br/>permanent, dead-letter at once"]
  P -- valid --> M{"toNotification"}
  M -- "order.created, order.completed,<br/>order.cancelled, order.expired" --> ACK["null: ack, no row, no push"]
  M -- "order.accepted" --> A["ORDER_ACCEPTED<br/>title: Your errand ORD-... was accepted<br/>body: courier name + accepted your errand and will pick the items up next.<br/>without courierUsername: A courier has been assigned to your errand."]
  M -- "order.in_transit" --> B["ORDER_PICKED_UP<br/>Your errand ORD-... was picked up<br/>Your courier has the items and is on the way."]
  M -- "order.delivered" --> C["ORDER_DELIVERED<br/>Your errand ORD-... was delivered<br/>Review the delivery and confirm it."]
  A --> I
  B --> I
  C --> I["INSERT notifications (user_id = requesterId, event_id, kind, title, body,<br/>created_at = event timestamp)<br/>ON CONFLICT (event_id) DO NOTHING RETURNING ..."]
  I --> N{"a row came back?"}
  N -- "no: this eventId was stored before (redelivery)" --> ACK2["ack, nothing pushed"]
  N -- yes --> PUSH["hub.push(requesterId, NotificationDTO)<br/>to every open socket of that user"]
  PUSH --> ACK3["ack"]
```

The unique index on `event_id` is the idempotency mechanism: the insert either returns the new row or nothing, and only a returned row is pushed. Because the row is written before the push, a crash between the two loses nothing: the client finds the notification in its next REST fetch. Any error other than validation (database down, for example) is transient and retried 30 times, 2 s apart.

### WebSocket session

```mermaid
sequenceDiagram
  participant B as Browser (student app)
  participant GW as gateway /ws/
  participant H as ws/hub.ts
  participant REST as notifications/routes.ts
  participant DB as notification_db
  B->>GW: WebSocket upgrade
  GW->>H: connection on the service root path
  note over H: 5 s auth timer starts, later frames on this socket are ignored
  B->>H: { "type": "AUTH", "token": "<access token>" }
  H->>H: verifyAccessToken (public key, issuer, audience, expiry)
  alt no frame within 5 s, not an AUTH frame, or the token fails
    H-->>B: close 4401
  else valid token
    H->>DB: count unread rows of the user
    alt the count query fails
      H-->>B: close 1011
    else
      H-->>B: { "type": "AUTH_OK", "unreadCount": n }
      note over H: socket filed under userId, expiry timer set to the token's exp
      B->>REST: GET /api/notifications?limit=50 (history over REST)
      REST-->>B: items, unreadCount
      loop each new notification for this user
        H-->>B: { "type": "NOTIFICATION", "data": NotificationDTO }
      end
      loop every 30 s
        H->>B: ping
        B-->>H: pong (a socket that missed the previous ping is terminated)
      end
      H-->>B: close 4401 when the token's exp is reached
      B->>B: refresh the access token, reconnect with backoff 1 s, 2 s, 4 s ... 30 s
    end
  end
```

A socket is registered for pushes only after `AUTH_OK` is sent, which keeps `AUTH_OK` the first frame the client ever sees; a notification stored between the count and the registration is picked up by the history fetch the client makes right after `AUTH_OK`. Closing at the token's `exp` (about every 15 minutes) means the hub never pushes to a socket whose token has lapsed; the student app treats 4401 after a successful `AUTH_OK` as "refresh and reconnect now".

### Socket states

```mermaid
stateDiagram-v2
  [*] --> Connected : upgrade accepted
  Connected --> Authenticated : AUTH frame with a valid token, AUTH_OK sent
  Connected --> Closed4401 : 5 s elapsed, a non-AUTH frame, or a bad token
  Connected --> Closed1011 : unread count query failed
  Authenticated --> Closed4401 : token exp reached
  Authenticated --> Terminated : no pong to the previous ping (every 30 s)
  Authenticated --> Closed1001 : service shutting down
  Closed4401 --> [*]
  Closed1011 --> [*]
  Closed1001 --> [*]
  Terminated --> [*]
```

## Run

```bash
npm run db:generate --workspace=@campus-errand/notification-service
npm run db:deploy   --workspace=@campus-errand/notification-service
npm run dev:notif
```

In Docker the container start command runs `prisma migrate deploy`, then `exec node dist/index.js`; there is no seed. Compose: `restart: unless-stopped`; the healthcheck probes `/ready`.

## Configuration (`src/config.ts`)

| Variable | Used for | Default |
|---|---|---|
| `PORT` | HTTP and WebSocket port | `8005` |
| `DATABASE_URL` | Prisma connection | `postgresql://postgres:postgres@localhost:5432/notification_db` (Compose: `…@postgres:5432/notification_db`) |
| `JWT_PUBLIC_KEY` | access-token verification (REST and WebSocket) | required |
| `JWT_ISSUER`, `JWT_AUDIENCE` | required `iss` / `aud` | `friend-on-campus-user-service`, `friend-on-campus-services` |
| `RABBITMQ_URL` | consumer connection | `amqp://notification_service:notification-service-dev@localhost:5672/campus` (Compose: `…@rabbitmq:5672/campus`) |
| `NOTIFICATION_EXCHANGE` | exchange bound to | `campus.events` |
| `NOTIFICATION_QUEUE` | main queue | `notification-service.events` |
| `NOTIFICATION_RETRY_EXCHANGE`, `NOTIFICATION_RETRY_QUEUE` | delayed retry | `notification-service.events.retry` |
| `NOTIFICATION_DLX`, `NOTIFICATION_DLQ` | dead letter (service-owned, not `campus.events.dlx`) | `notification-service.events.dlx`, `notification-service.events.dlq` |
| `NOTIFICATION_RETRY_DELAY_MS` | delay before a retry | `2000` |
| `NOTIFICATION_RETRY_LIMIT` | retries before dead-lettering | `30` |

## REST API (mounted at `/api/notifications`; every route needs an access token and acts on the token's user only)

| Method and path | Query / body | Success | Errors |
|---|---|---|---|
| `GET /` | `unread=true` (unread only), `page` (default 1), `limit` (default 20, clamped to 1–100) | 200 `{ success, data: { items, total, page, limit, totalPages, unreadCount } }`, newest first | 401 |
| `PATCH /:id/read` | — | 200 `{ data: NotificationDTO }` with `readAt` set; a second call keeps the first `readAt` | 401; 404 `NOTIFICATION_NOT_FOUND` for a non-UUID id, a missing row or another user's row |
| `POST /read-all` | — | 200 `{ data: { updated: <count> } }` | 401 |

`unreadCount` is the caller's unread total, independent of the `unread` filter.

List response:

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "7c1d…", "kind": "ORDER_ACCEPTED", "orderId": "0b8e…", "orderCode": "ORD-3FA91C0D",
        "courierId": "5e2a…", "title": "Your errand ORD-3FA91C0D was accepted",
        "body": "bob accepted your errand and will pick the items up next.",
        "readAt": null, "createdAt": "2026-10-18T10:05:00.000Z"
      }
    ],
    "total": 1, "page": 1, "limit": 20, "totalPages": 1, "unreadCount": 1
  }
}
```

`GET /health` adds `activeWsClients` and `rabbitmq: "UP" | "DOWN"`; `GET /ready` is 200 only when the consumer is ready and the database answers.

## WebSocket protocol

REST and WebSocket share one HTTP server. Through the gateway: `ws://localhost/ws/` (nginx forwards `/ws/` to the service root).

| Step | Direction | Frame |
|---|---|---|
| 1 | client → server, within 5 s of connecting | `{ "type": "AUTH", "token": "<access token>" }` |
| 2 | server → client | `{ "type": "AUTH_OK", "unreadCount": 3 }` |
| 3 | server → client, per new notification | `{ "type": "NOTIFICATION", "data": NotificationDTO }` |

| Condition | Result |
|---|---|
| No first frame within 5 s, not an `AUTH` frame, or the token fails verification (key, issuer, audience, expiry) | close code `4401` |
| The access token reaches its `exp` | close code `4401`; the client reconnects with a fresh token |
| Reading the unread count fails | close code `1011` |
| Frames after the first | ignored |
| No pong to the previous ping (pings every 30 s) | socket terminated |

A notification is pushed to every open socket of its user and to no one else. A socket is registered for pushes only after `AUTH_OK` is sent.

## Events consumed

Queue `notification-service.events`, bound to `campus.events` with all seven `order.*` keys. Topology, retry and dead-letter mechanics: [[Architecture]].

| Routing key | Notification | Title | Body |
|---|---|---|---|
| `order.accepted` | `ORDER_ACCEPTED` | `Your errand <orderCode> was accepted` | `<courierUsername> accepted your errand and will pick the items up next.`; without `courierUsername`: `A courier has been assigned to your errand.` |
| `order.in_transit` | `ORDER_PICKED_UP` | `Your errand <orderCode> was picked up` | `Your courier has the items and is on the way.` |
| `order.delivered` | `ORDER_DELIVERED` | `Your errand <orderCode> was delivered` | `Review the delivery and confirm it.` |
| `order.created`, `order.completed`, `order.cancelled`, `order.expired` | none | — | acknowledged without a row |

Without `orderCode` the title starts `Your errand was …`. Title and body are stored as rendered. The notification goes to the event's `requesterId`.

Validation: valid JSON object; `eventType` equals the routing key and is one of the seven keys; `eventId`, `orderId`, `requesterId` are UUIDs; `timestamp` ISO-8601 UTC; `orderCode`, when present, a string of 1–32 characters; `courierId` required (UUID) for accepted, in_transit, delivered and completed; `courierUsername`, when present, a string of 1–50 characters. A failed validation is permanent (dead-letter at once); every other error is transient (30 retries, 2 s apart, then dead-letter).

## Behaviour

- Store before push: the row is inserted (`INSERT … ON CONFLICT (event_id) DO NOTHING RETURNING …`) and only a newly inserted row is pushed. A redelivered event inserts nothing and pushes nothing.
- `created_at` is the event's `timestamp`, not the insert time.
- A broker or channel failure exits the process with code 1; Compose restarts it.
- The starter template's echo handler and `POST /api/notifications/broadcast` are removed.

## Data

`src/database/prisma/schema.prisma`, migration `20261005000000_init`.

| Table | Columns | Notes |
|---|---|---|
| `notifications` | `id` uuid PK, `user_id` uuid, `event_id` uuid, `kind` text, `order_id` uuid, `order_code` text?, `courier_id` uuid?, `title` text, `body` text, `read_at` timestamptz? (null = unread), `created_at` timestamptz | unique `event_id` (dedupe); index (`user_id`, `created_at` DESC) |

Diagram: [[Data Model]].

## Tests

| Command (`--workspace=@campus-errand/notification-service`) | File | Covers |
|---|---|---|
| `test:unit` (32 tests, `node --test` via tsx) | `test/events.test.ts`, `test/hub.test.ts` | Event validation, the three mappings and their text, `courierUsername` fallback and bounds, store-before-push, no re-push on redelivery; WebSocket 4401 without AUTH, AUTH_OK with unread count, push only to the owner, later frames ignored, 4401 at token expiry |
| `test:integration` (PostgreSQL) | `test/store-routes.integration.test.ts` | Duplicate event id yields one row; event-time ordering; every route needs a token; scoping to the caller; mark read / read-all; paging defaults and clamps; `/ready`; broadcast route gone |
| `test:messaging` (PostgreSQL + RabbitMQ) | `test/messaging.integration.test.ts` | One row and one frame per `order.accepted`, none on redelivery; unmapped events acknowledged; malformed message dead-lettered while the queue keeps draining |

Acceptance: `scripts/uat/uat-notifications.mjs`, checks N0–N16 through the gateway (401 without a token, AUTH_OK, accepted / picked up / delivered pushed in order, acceptance text names the courier, no notification for created / completed, redelivery adds nothing, listing and scoping, mark read, read-all, 4401 without AUTH and for a tampered token). Browser: `uat-d2-ui.mjs` UD2–UD5 (bell badge, toast, Alerts view). See [[Testing and Evidence]].
