<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-11-09
Scope: Explain the locally implemented RabbitMQ realtime design, its reliability limits, verification and integration with the newer ECS target.
Author review: <to be completed by Reallyeasy1>
-->

## What this solves

**A student should receive a live chat message or notification regardless of which service replica holds their connection.**

A replica is another running copy of a service. Alice might connect to Chat A while Bob connects to Chat B. Each copy knows only about its own WebSocket connections. Saving Alice's message to the database does not automatically tell Chat B to push it to Bob.

The solution has three parts:

1. **PostgreSQL keeps the permanent record.** It stores the message or notification and a reminder that a delivery signal still needs publishing.
2. **RabbitMQ distributes the signal to every active replica of that service.** Each replica has its own temporary queue.
3. **Each replica pushes to its eligible local connections.** Disconnected clients catch up from PostgreSQL through the existing APIs.

> **Status — 9 November 2026:** This page describes code implemented and tested locally on `codex/rabbitmq-realtime-delivery`, based on [`d49e883`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/d49e8832d1dd1b96f36c599867e645500aa3c06d). That code is **uncommitted, unpushed and not deployed**. The newer [`main` commit `fbd4f7e`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/fbd4f7efb39d67e5bf5d02a0c128e993552e0f4c) adds the ECS cloud target and runtime changes. Those changes still need integrating with this implementation. The [cloud architecture guide](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/fbd4f7efb39d67e5bf5d02a0c128e993552e0f4c/docs/new-cloud-architecture-guide.md) itself says the ECS infrastructure remains to be implemented; this page does not claim ECS is already deployed.

**Read first:** sections 1–6 explain the behaviour. Deployment, evidence and implementation details follow.

## 1. The complete picture

This diagram shows one service with two replicas. Chat and Notification each use this arrangement, with separate exchanges and their own service databases.

```mermaid
flowchart TB
  subgraph Connections["Existing WebSocket connections"]
    A["Alice"] <--> P1["Replica A · local sockets"]
    B["Bob"] <--> P2["Replica B · local sockets"]
  end
  P1 -->|"Commit data and intent"| DB[("PostgreSQL")]
  P2 -->|"Read current authorized data"| DB
  DB -->|"Pending outbox rows"| R["Relays running in replicas"]
  R -->|"Publish signal"| X["RabbitMQ fanout exchange"]
  X --> QA["Replica A queue"]
  X --> QB["Replica B queue"]
  QA --> P1
  QB --> P2
```

**No extra relay service is deployed.** A small background loop runs inside each Chat/Notification replica. The replicas share their service's database and broker exchange, but never share in-memory socket objects.

The load balancer and gateway establish a client's connection to one replica. RabbitMQ then lets the other replicas notify that connection's owner. A gateway, ECS Service Connect or a Kubernetes Service does not forward events through another process's WebSocket map. Sticky sessions alone do not solve this: Alice and Bob can still land on different replicas.

## 2. Why every replica needs its own queue

RabbitMQ supports two different delivery purposes here:

| Purpose | Queue arrangement | Why |
|---|---|---|
| Process an order event into a service's database | One shared work queue, consumed by the service replicas | One worker handles a delivery; existing idempotency handles redelivery. |
| Tell every replica about a committed realtime update | One queue per replica, all bound to a fanout exchange | Every active replica receives a copy and can find its own connected recipients. |

Putting every WebSocket replica on **one shared queue** would preserve the bug: RabbitMQ would give the event to one replica, which might not hold Bob's connection.

Broadcasting a signal does **not** mean broadcasting private messages to every student. Each receiving replica verifies the signal, loads the appropriate data and sends only to authenticated, eligible users in its local socket map. Multiple tabs/devices receive the update where permitted.

## 3. A chat message, step by step

```mermaid
sequenceDiagram
  participant A as Chat A · Alice connected
  participant D as PostgreSQL
  participant R as Relay
  participant Q as RabbitMQ
  participant B as Chat B · Bob connected
  A->>D: Check membership, save message and outbox together
  D-->>A: Commit succeeds
  R->>D: Claim pending delivery intent
  R->>Q: Publish message ID and recipients
  Q-->>R: Publisher confirmation
  R->>D: Remove confirmed outbox row
  Q->>A: Copy through A's queue
  Q->>B: Copy through B's queue
  B->>D: Load message, check latest conversation membership
  B-->>B: Push MESSAGE to Bob's local sockets
  A-->>A: Send Alice's correlated echo through the same subscriber path
```

1. Alice sends through her existing authenticated socket. Translation, moderation, conversation rules and message persistence remain part of the existing send flow.
2. The message and its outbox row commit in **one database transaction**. If either write fails, neither commits.
3. A relay claims the outbox row and publishes a small signal containing identifiers, not a second copy to insert into the message table.
4. RabbitMQ copies the signal to the active Chat replica queues.
5. Each subscriber loads the message, then checks the current Chat conversation membership immediately before pushing. Recipients must belong to both the original recipient set and the current conversation projection. A delayed signal cannot expand to a newly assigned courier or push to a courier already removed from that projection.
6. Alice receives the existing `MESSAGE` echo with her `clientId`; Bob does not receive Alice's correlation value. Successful messages use this one subscriber path, avoiding a second immediate local push.

Chat's stored sequence numbers determine display order because concurrent relays can publish out of order. The client's existing history cursor fetches missing messages instead of skipping gaps.

The sequences show responsibilities, not a guarantee that publication confirmation happens before subscriber delivery. RabbitMQ may deliver a signal while the relay is still waiting for its confirmation.

**Two important boundaries:** `clientId` correlates an echo; it does not make repeated client `SEND` commands idempotent. Repeating a send can create two different messages. A moderation peer notice is transient: it contains no blocked text, uses an event ID for deduplication, and is not stored for later history recovery.

## 4. A notification, step by step

```mermaid
sequenceDiagram
  participant W as Notification worker A
  participant D as PostgreSQL
  participant R as Relay
  participant Q as RabbitMQ
  participant B as Notification B · recipient connected
  Q->>W: Order event through existing shared work queue
  W->>D: Commit event dedup, projection, inbox and outbox
  W-->>Q: Acknowledge business event
  R->>D: Claim committed realtime signal
  R->>Q: Publish notification and recipient IDs
  Q-->>R: Confirm publication
  R->>D: Remove owned outbox row
  Q->>B: Signal through B's replica queue
  B->>D: Load recipient-owned current notification
  B-->>B: Push notification or inbox refresh hint
```

Only the business-event processing path creates the inbox record. The realtime subscribers do not insert another notification, so having three replicas does not create three database rows.

Subscribers fetch current data rather than replay an old serialized notification. This avoids unnecessarily restoring an obsolete `readAt` or order-status snapshot. A stale event may still belong in history, but it must not produce a new toast. Already-read notifications also do not generate a delayed toast.

Marking one notification—or the whole inbox—as read writes an `INBOX_CHANGED` signal transactionally. That signal reaches the user's other connected devices even when their sockets belong to another replica. The browser refreshes the inbox and unread count from REST; it does not calculate correctness by incrementing a counter for every frame.

## 5. What the transactional outbox does

An outbox is a database table of **delivery work still to do**. It closes this failure window: “the message saved successfully, but the process died before publishing.”

```mermaid
stateDiagram-v2
  [*] --> Pending: Commit application data and intent
  Pending --> Claimed: Relay acquires lease
  Claimed --> Confirmed: RabbitMQ confirms publish
  Confirmed --> Removed: Delete row with matching lease owner
  Claimed --> Pending: Publish fails or lease expires
  Confirmed --> Pending: Process dies before deletion, lease expires
  Removed --> [*]
```

A lease is a temporary claim on one row. Multiple relays can operate safely: PostgreSQL locks a candidate briefly, records its owner and expiry, then releases the database lock **before** the network publish. A replacement relay can reclaim abandoned work after expiry. Completion and retry updates must still match the owner.

If RabbitMQ accepted the event but the relay died before deleting the outbox row, another relay may publish it again. That is intentional: retrying is safer than silently losing the delivery intent. Stable IDs make repeated signals recognizable.

**A publisher confirmation means RabbitMQ accepted the publication. It does not mean Bob's browser received or displayed the message.** Once confirmed, an outbox row can be removed even if no clients are online. PostgreSQL still holds the actual message/notification for catch-up.

## 6. Failures and what a student experiences

| Situation | System behaviour | Recovery |
|---|---|---|
| Replica dies after committing, before publishing | Application data and pending intent remain in PostgreSQL | A surviving relay claims the row after lease expiry. |
| RabbitMQ becomes unavailable | Publishing stops; pending intents remain. Subscription loss closes existing sockets and new sockets are rejected while unavailable | Reconnect broker consumers, recreate replica queues, retry intents, then reconnect clients and fetch history. |
| Client is offline | No durable queue is reserved for that browser | Existing REST APIs return missed persisted data after reconnect. |
| Replica loses its subscriber connection | Its temporary queue can disappear | Recreate a fresh queue; force client reconnect so missed signals trigger reconciliation. |
| Same signal arrives twice | Replica/browser caches suppress recent duplicate effects | Persisted rows remain unique; message and notification lists merge by ID. |
| Delivery handler stalls on a database read | Bound the attempt and cancel it on timeout or lost subscription | A late read must not push after cancellation; reconnection is not blocked indefinitely. |
| A queue fills up or a signal expires | A live hint can be discarded | REST reconciliation repairs persisted state. |

This is **durable storage plus retryable publication and best-effort live push**, not end-to-end exactly-once delivery. Broker outages can interrupt user sends; the promise is preservation of already committed data, not uninterrupted availability.

Readiness currently depends on the database and domain/realtime consumers. If every replica is removed from routing while the broker is down, REST may also be temporarily unreachable through the gateway. Reconciliation resumes when healthy endpoints return. Direct-service outage tests do not establish gateway availability during that outage.

The browser already refreshes on reconnect and uses periodic/focus reconciliation. Message/notification ID merging prevents repeated list entries. New bounded caches suppress notification callbacks and moderation notices across socket reconnects; they are not permanent delivery receipts and reset on logout/page reload.

## 7. How this fits ECS, Kubernetes and local development

The core design needs multiple service processes, PostgreSQL and RabbitMQ. It does **not** depend on Kubernetes.

| Environment | A replica is | Networking responsibility |
|---|---|---|
| Target ECS deployment | A Chat or Notification task | Gateway/Service Connect reaches a task; each task separately connects to the shared AMQP endpoint. |
| Existing K3s deployment | A Chat or Notification pod | Kubernetes Service/gateway reaches a pod; each pod separately connects to RabbitMQ. |
| Local development and tests | A service process/container | Existing Compose broker and service databases; tests start two server instances explicitly. |

The newer cloud guide targets a three-node RabbitMQ cluster behind a private NLB and PostgreSQL on RDS. This delivery design can use those endpoints. Durable business queues and database failover remain separate concerns from disposable realtime queues: losing a replica queue is expected and repaired through history recovery. A three-node broker proposal does not, by itself, prove the actual cluster, queue replication or node-replacement procedure has been deployed and tested.

**Integration still required before release:**

1. Reconcile the local branch with `main`'s ECS preparation, particularly Chat's migration to shared messaging and the newer in-flight-send/shutdown handling. Preserve those improvements; do not overwrite the entry points wholesale.
2. Apply both additive outbox migrations and package the shared messaging workspace into the service images.
3. Configure per-service broker URLs through secrets and the matching exchange defaults. Keep existing service-scoped permissions; custom exchange names must fit those permissions.
4. Wire health/readiness checks and sufficient graceful stop time into the actual ECS task/service definitions. Local Kubernetes changes do not configure ECS.
5. Roll all replicas to the new code. During a mixed old/new rollout, old replicas still miss broadcasts and rely on REST catch-up.
6. Run the deployment acceptance checks below through the real gateway and across different tasks/hosts.

The local implementation retains Compose, updates the existing Kubernetes probes (`/health` for liveness, `/ready` for dependencies) and gives Chat/Notification a 30-second stop grace period. It does not provision ECS, RDS or a RabbitMQ cluster. No second broker, Redis or Kafka is introduced.

## 8. Evidence and release checks

The following results belong to the **local implementation**, not the current remote `main` or a deployed AWS build:

| Check | Observed result |
|---|---|
| Affected unit suites | 194 passed: Chat 56, Notification 74, student frontend 58, shared messaging 6 |
| PostgreSQL integration | 32 passed: Chat 10, Notification 22 |
| RabbitMQ/PostgreSQL messaging | 17 passed: Chat 6, Notification 11 |
| Typechecks, lint, builds and CI matrix validation | Passed; existing student build warnings remain |
| Supplementary real broker stop/start | Passed: a message committed during `stop_app` kept its outbox row; `start_app` restored delivery to both subscribers and drained the row |

The integration suites use real PostgreSQL, RabbitMQ and WebSockets. They verify cross-replica delivery, unrelated-user exclusion, duplicate handling, read-state propagation, REST recovery and stalled-handler cancellation. Versioned outage tests interrupt TCP connections; the writer test simulates shutdown and lease expiry. The supplementary RabbitMQ application restart is not a machine-power-loss test.

**Environment limits:** Node 24.22.1, PostgreSQL 16.15 and RabbitMQ 3.12.1; deployment configuration pins RabbitMQ 3.13.7. Docker image builds, full browser E2E, AWS/Kubernetes/ECS rollout, load tests, cluster failover and OS-level SIGKILL drills were not executed. No CI run or remotely inspectable implementation commit exists yet for these local changes.

Before calling the deployed feature complete, demonstrate:

- Alice on Chat A sends to Bob on Chat B; both see one persisted message and unrelated users receive nothing.
- A notification created by worker A reaches a user on B; read changes propagate to the user's other connection.
- The same signal replayed twice does not create duplicate database records or recent duplicate display effects.
- A client reconnects through another replica and recovers missed history.
- An approved isolated broker/task failure preserves committed data and drains pending work after recovery.
- These checks still pass on the integrated commit, actual container images, intended broker version and gateway path.

## Appendix A. Exact topology and default bounds

| Setting | Implemented value |
|---|---|
| Chat fanout exchange | `chat-service.events.realtime` |
| Notification fanout exchange | `notification-service.events.realtime` |
| Queue naming | `<exchange>.replica.<UUID>`; fresh UUID after connection loss |
| Exchange lifetime | Durable |
| Queue lifetime | Classic, exclusive, non-durable, auto-delete |
| Queue bounds | 60-second message TTL; 10,000 queued signals |
| Handler execution | Prefetch 20; concurrency 1; three attempts; five-second deadline per attempt |
| Relay defaults | 250ms idle poll; 30-second lease; one-second failed-publication delay |
| Publish/connection deadline | Five seconds; broker confirms required |
| Connection recovery delay | Backs off to at most ten seconds |
| Replica dedup cache | Most recent 10,000 successfully handled event IDs |
| Browser display-effect cache | Most recent 1,000 IDs per mounted session |
| Configuration | `RABBITMQ_URL` secret; optional per-service `RABBITMQ_REALTIME_EXCHANGE` |

Messages sent to these realtime queues are transient signals. Existing durable business-event queues keep their separate retry/dead-letter processing. Exhausted realtime handler attempts drop the hint and trigger client reconciliation; they do not create a durable offline-inbox queue.

Outbox tables are `chat_db.realtime_outbox` and `notification_db.notification_realtime_outbox` (database and table names). Monitor pending count, oldest pending timestamp, consumer readiness and repeated retry errors. Pending rows can grow throughout a prolonged outage; this change does not install dashboards or alarms.

## Appendix B. Implementation map and test commands

These paths describe the local branch; links to unpublished files are deliberately omitted.

| Responsibility | Location |
|---|---|
| Shared broadcast, relay and consumer recovery | `packages/messaging/src/realtime.ts` |
| Chat atomic write | `services/chat-service/src/conversations/store.ts` |
| Chat claim and delivery | `services/chat-service/src/realtime/outbox.ts`, `delivery.ts` |
| Notification atomic writes and current-state delivery | `services/notification-service/src/notifications/store.ts`, `realtime.ts` |
| Socket authorization and lifecycle | Both services' `src/ws/hub.ts` and `src/index.ts` |
| Browser display deduplication | `apps/student-app/src/realtime/recentDeliveries.ts` and the Chat/Notification hooks |
| Detailed repository design | `docs/architecture/rabbitmq-realtime-delivery.md` |

After dependency installation and disposable database/broker setup, set `CHAT_TEST_DATABASE_URL`, `NOTIFICATION_TEST_DATABASE_URL`, `CHAT_TEST_RABBITMQ_URL` and `NOTIFICATION_TEST_RABBITMQ_URL` to the test resources. The test accounts need permission to create/drop their isolated schemas and service-prefixed test exchanges/queues. Missing URL variables make integration suites skip, which is not passing evidence.

```bash
npm run typecheck
npm run lint
npm run ci:validate-tests
npm run test:unit
npm run test:integration -w @campus-errand/chat-service -w @campus-errand/notification-service
npm run test:messaging -w @campus-errand/chat-service -w @campus-errand/notification-service
```

Record the implementation commit and CI run here after the code is published and verified. Keep this page's status separate from the cloud deployment status.

## Related reading

- [Cloud architecture guide at the inspected ECS-preparation commit](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/fbd4f7efb39d67e5bf5d02a0c128e993552e0f4c/docs/new-cloud-architecture-guide.md)
- [Chat Service Design and Reliability Plan](Chat-Service-Design-and-Reliability-Plan)
- [Failed Asynchronous Message Recovery Design](Failed-Asynchronous-Message-Recovery-Design)
- [Automated System Testing and Evidence Design](Automated-System-Testing-and-Evidence-Design)
- [Centralised Logging, Health Monitoring and Alerts Design](Centralised-Logging-Health-Monitoring-and-Alerts-Design)
- [RabbitMQ queues](https://www.rabbitmq.com/docs/queues) and [publisher confirms versus consumer acknowledgements](https://www.rabbitmq.com/docs/confirms)
