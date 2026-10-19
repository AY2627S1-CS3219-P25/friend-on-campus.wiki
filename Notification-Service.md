<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-19
Scope: Added four more "How it works" subsections: history and marking read over REST, a transient failure and the retry queue, one user with several tabs, start-up and shutdown (Mermaid sequence diagrams with descriptions), drawn from services/notification-service on main @ 6327aac; corrected the socket-states diagram's shutdown edge (hub.close is only called from tests). No design or rationale content.
Author review: <to be completed by Reallyeasy1>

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
  Authenticated --> Closed1001 : hub.close() (implemented, called only from the tests, index.ts installs no signal handler)
  Closed4401 --> [*]
  Closed1011 --> [*]
  Closed1001 --> [*]
  Terminated --> [*]
```

### History and marking read over REST

```mermaid
sequenceDiagram
  actor B as Browser (student app)
  participant R as notifications/routes.ts
  participant ST as notifications/store.ts
  participant DB as notification_db
  B->>R: GET /api/notifications with unread=true, page, limit (Bearer token)
  R->>R: authMiddleware, userId = token sub
  R->>R: page = parseInt or 1, at least 1. limit = parseInt or 20, clamped to 1..100
  R->>ST: list(userId, unreadOnly, page, limit)
  par three queries at once
    ST->>DB: findMany WHERE user_id (AND read_at IS NULL when unread=true)<br/>ORDER BY created_at DESC, id DESC, skip (page-1)*limit, take limit
  and
    ST->>DB: count WHERE the same filter (total)
  and
    ST->>DB: count WHERE user_id AND read_at IS NULL (unreadCount, always unfiltered)
  end
  ST-->>R: items, total, page, limit, totalPages = ceil(total / limit), unreadCount
  R-->>B: 200 { success, data }
  B->>R: PATCH /api/notifications/:id/read
  alt :id is not a UUID
    R-->>B: 404 NOTIFICATION_NOT_FOUND (the store is not called)
  else
    R->>ST: markRead(userId, id)
    ST->>DB: updateMany SET read_at = now WHERE id AND user_id AND read_at IS NULL
    ST->>DB: findFirst WHERE id AND user_id
    alt no row (missing, or another user's notification)
      ST-->>R: null
      R-->>B: 404 NOTIFICATION_NOT_FOUND
    else row found (already-read rows keep their first read_at)
      ST-->>R: NotificationDTO
      R-->>B: 200 { success, data: NotificationDTO }
    end
  end
  B->>R: POST /api/notifications/read-all
  R->>ST: markAllRead(userId)
  ST->>DB: updateMany SET read_at = now WHERE user_id AND read_at IS NULL
  ST-->>R: count
  R-->>B: 200 { success, data: { updated: count } }
```

The router (`createNotificationRouter`) puts `authMiddleware` in front of all three routes and takes the user id from `res.locals.auth`, never from the request, so a caller can only ever see or change rows with their own `user_id`. The list runs its three queries in parallel (`Promise.all`): the page of rows, the `total` for the current filter, and `unreadCount`, which is always the user's full unread count even when `unread=true` narrows the page. `page` has no upper bound, `limit` is clamped to 1–100 with a default of 20, and anything unparseable falls back to the default.

`markRead` is two statements, not one: the conditional update stamps `read_at` only on an unread row (so a second PATCH keeps the first read time), then `findFirst` by `id` and `user_id` returns the row as it now is. A missing row and another user's row both come back `null` and answer the same 404, and an `:id` that is not a UUID is answered 404 before the store is called. `read-all` returns how many rows the single `updateMany` touched.

### A transient failure and the retry queue

```mermaid
sequenceDiagram
  participant Q as notification-service.events
  participant C as consumer (process)
  participant H as handler (events.ts)
  participant P as confirmed publisher
  participant RQ as notification-service.events.retry
  participant W as retry worker (forwardRetry)
  participant DLQ as notification-service.events.dlq
  Q->>C: order.accepted (prefetch 1)
  C->>H: parseOrderEvent, toNotification, store.insert
  H--xC: throws (for example the database is down)
  C->>C: classifyNotificationFailure: not InvalidNotificationEvent, so transient
  alt retry count below NOTIFICATION_RETRY_LIMIT (30)
    C->>P: publish to exchange notification-service.events.retry, key notification-service.events.retry<br/>headers: x-notification-retry-count = n + 1, x-notification-original-routing-key = order.accepted,<br/>x-notification-not-before = now + 2000 ms, failure category and reason, failed-at
    P-->>C: publisher confirm (10 s timeout)
    C->>Q: ack the original (only after the confirm)
    RQ->>W: the retry copy (its own channel, prefetch 1)
    W->>W: sleep until x-notification-not-before (at most NOTIFICATION_RETRY_DELAY_MS)
    W->>P: publish through the default exchange to notification-service.events, headers kept
    P-->>W: confirm
    W->>RQ: ack the retry copy
    Q->>C: the same message again, routing key read from x-notification-original-routing-key
    C->>H: handler runs again
  else 30 retries used
    C->>P: publish to notification-service.events.dlx, key notification-service.events.dlq, same headers
    P-->>C: confirm
    C->>Q: ack the original
    P->>DLQ: stored, nothing consumes it
  end
  note over C,DLQ: InvalidNotificationEvent is permanent and takes the dead-letter branch on the first failure, whatever the count.
```

Every failure ends with an `ack` of the original, but only after the copy has been confirmed by the broker, so a crash in the middle leaves the original unacknowledged and RabbitMQ redelivers it. The retry path is two durable queues and a worker rather than a TTL: `forwardRetry` reads the `x-notification-not-before` header, sleeps the remaining time (capped at the configured delay), and republishes through the default exchange with the main queue's name as the routing key, so only this service's queue receives the copy. With the defaults (2 s, 30 retries) a message gets about a minute of retries before it is dead-lettered. `classifyNotificationFailure` knows only two classes: `InvalidNotificationEvent` is permanent and anything else is transient, so a database outage, a Prisma error or a bug in the handler are all retried. The dead-letter queue is declared by the service itself (`notification-service.events.dlx`, not the shared `campus.events.dlx`) and nothing reads from it.

### One user, several tabs

```mermaid
sequenceDiagram
  participant T1 as Tab 1
  participant T2 as Tab 2
  participant H as ws/hub.ts
  participant D as createDeliver
  participant DB as notification_db
  participant R as REST routes
  T1->>H: AUTH frame, valid token
  H-->>T1: AUTH_OK
  T2->>H: AUTH frame, same user
  H-->>T2: AUTH_OK
  note over H: byUser.get(userId) is a Set of the two sockets
  D->>DB: INSERT notifications ... ON CONFLICT (event_id) DO NOTHING RETURNING
  DB-->>D: one row
  D->>H: push(requesterId, NotificationDTO)
  H-->>T1: NOTIFICATION frame
  H-->>T2: NOTIFICATION frame
  note over H: push returns 2, the number of open sockets sent to
  T1->>R: PATCH /api/notifications/:id/read
  R->>DB: read_at stamped
  R-->>T1: 200
  note over H,T2: nothing is pushed about read state, Tab 2 learns it at its next GET /api/notifications
  H->>T2: ping (every 30 s)
  note over T2: no pong before the next tick
  H->>T2: terminate, close handler removes it from the Set
  D->>H: push(requesterId, next notification)
  H-->>T1: NOTIFICATION frame
  note over H: push returns 1
```

The hub keeps one `Set` of sockets per user id (`byUser`) and `push` writes the same frame to every socket in that set whose `readyState` is open, returning the count. The notification row is written once per `eventId` whatever the number of sockets, because the insert, not the push, is the deduplicated step (see "From an order event to a notification"). The hub only ever sends `AUTH_OK` and `NOTIFICATION` frames: marking a row read over REST changes the database and nothing else, so another tab of the same user keeps its own badge until it fetches history again. The ping loop runs over every socket (`all`), terminates any socket that did not answer the previous ping, and the socket's close handler removes it from its user's set (and drops the set when it becomes empty), so a dead tab stops counting in `connectionCount` and stops receiving pushes.

### Start-up and shutdown

```mermaid
sequenceDiagram
  participant N as node dist/index.js
  participant A as @campus-errand/auth
  participant MQ as RabbitMQ
  participant DB as notification_db
  participant GW as gateway healthcheck
  note over N: container command: prisma migrate deploy, then exec node dist/index.js (no seed)
  N->>N: config.ts reads env (dotenv), throws on a bad NOTIFICATION_RETRY_* integer
  N->>A: authMiddleware(config.auth) and createSocketAuthenticator: readPublicKey
  alt JWT_PUBLIC_KEY is not a 59-character Base64URL string
    A--xN: throw, the process exits before listening
  end
  N->>N: createApp (REST), http.createServer, WebSocketServer attached to the same server
  N->>N: server.listen(8005) - /health answers UP from here on, /ready answers 503
  N->>MQ: amqp.connect (5 s timeout)
  N->>MQ: three channels: consume, retry, confirm (publisher)
  N->>MQ: assertExchange campus.events (topic), notification-service.events.retry (direct), notification-service.events.dlx (direct)
  N->>MQ: assertQueue notification-service.events, .retry, .dlq (all durable)
  N->>MQ: bind the main queue to campus.events for the seven order.* keys,<br/>the retry queue to the retry exchange, the dlq to the dlx
  N->>MQ: prefetch 1 on the consume and retry channels, start both consumers
  N->>N: consumerReady = consumer.isReady (true)
  GW->>N: GET /ready
  N->>DB: SELECT 1 (store.ping)
  N-->>GW: 200 READY when the consumer is ready and the database answers, otherwise 503
  note over N,MQ: any later connection or channel error or close: onFatal logs, process.exit(1), Compose restarts (restart: unless-stopped)
  note over N: SIGTERM: no handler is installed, the process ends at once (init: true forwards the signal).<br/>hub.close (close 1001 to every socket) and consumer.close exist but are not called from index.ts
```

`index.ts` wires the pieces in this order: store and hub, the Express app, the shared HTTP server with the `WebSocketServer` on it, `listen`, and only then `startNotificationConsumer`. The public key is read when `authMiddleware` and the socket authenticator are created, so a missing or malformed `JWT_PUBLIC_KEY` stops the process before it listens. Prisma connects lazily on the first query; there is no explicit connect or migration step inside the process, the container command runs `prisma migrate deploy` first. `/health` reports `UP` with `activeWsClients` and `rabbitmq: UP|DOWN` as soon as the server listens, while `/ready` (the Compose healthcheck, every 5 s, 10 retries after a 10 s start period) needs both the consumer flag and a `SELECT 1`.

Shutdown is abrupt as built: `index.ts` installs no signal handler, so a `SIGTERM` from Compose ends the process immediately. In-flight messages are left unacknowledged and redelivered after restart, and open sockets simply drop (clients reconnect with backoff). The hub's `close()` (which would send close code 1001 to every socket and stop the ping timer) and the consumer's `close()` (cancel the consumers, wait for in-flight handlers, close channels and the connection) are implemented but have no caller outside the tests. A broker failure at any time after start-up is fatal: `onFatal` logs and calls `process.exit(1)`, and the container's restart policy brings it back.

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
