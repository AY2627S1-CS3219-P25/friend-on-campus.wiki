<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-11-09
Scope: Explain the locally implemented RabbitMQ realtime design, its reliability limits, verification and integration with the newer ECS target.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-11-09
Scope: Updated the status, failure table, integration list, evidence, topology and implementation map to the implementation built on main fbd4f7e (issues #239 to #242), with the commands and results observed on 9 November 2026.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-11-09
Scope: Second update the same day: ECS only (no Kubernetes), the behaviour after the pull request #246 review fixes and CI fix, the facts about retries and dead letters with the decision left open for the author, and refreshed evidence.
Author review: <to be completed by Reallyeasy1>
-->

## What this solves

**A student should receive a live chat message or notification regardless of which service replica holds their connection.**

A replica is another running copy of a service. Alice might connect to Chat A while Bob connects to Chat B. Each copy knows only about its own WebSocket connections. Saving Alice's message to the database does not automatically tell Chat B to push it to Bob.

The solution has three parts:

1. **PostgreSQL keeps the permanent record.** It stores the message or notification and a reminder that a delivery signal still needs publishing.
2. **RabbitMQ distributes the signal to every active replica of that service.** Each replica has its own temporary queue.
3. **Each replica pushes to its eligible local connections.** Disconnected clients catch up from PostgreSQL through the existing APIs.

> **Status — 9 November 2026 (updated):** The design on this page is implemented on branch `feat/rabbitmq-realtime-delivery` (pull request #246), written on top of the [`main` commit `fbd4f7e`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/fbd4f7efb39d67e5bf5d02a0c128e993552e0f4c), so it already contains that commit's shared-messaging consumer and graceful-shutdown changes. The earlier `codex/rabbitmq-realtime-delivery` work was not available and was not reused. The work is tracked in [#239](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/239) (shared primitives), [#240](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/240) (Chat), [#241](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/241) (Notification) and [#242](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/242) (student app).
>
> | Stage | State |
> |---|---|
> | Local implementation | Complete for the four issues; results in section 8 |
> | Published code | [Pull request #246](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/246), open and unmerged: feature commit `3200f03`, a merge of `main` at `bdc1d19`, review fixes `2477153` and a follow-up fix `da3b89c` |
> | CI verification | [CI run 42576009363](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/actions/runs/42576009363) on head `da3b89c` succeeded on 9 November 2026: 28 checks passed; the Claude Code review check is switched off and was skipped. The run before it, on `2477153`, failed its acceptance job (notification checks N3 to N6 and N8); `da3b89c` is the fix |
> | Deployment | **None.** Not deployed to any environment |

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

The load balancer and gateway establish a client's connection to one replica. RabbitMQ then lets the other replicas notify that connection's owner. A gateway or ECS Service Connect does not forward events through another process's WebSocket map. Sticky sessions alone do not solve this: Alice and Bob can still land on different replicas.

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

**Two important boundaries:** `clientId` correlates an echo; it does not make repeated client `SEND` commands idempotent. Repeating a send can create two different messages. A moderation peer notice is transient: it contains no blocked text, uses an event ID for deduplication, and is not stored for later history recovery. Because nothing is stored for it, the notice is published straight to the fanout exchange without an outbox row; if that publication fails the notice is lost and the blocked message still never appears.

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

The stale flag is decided when the event commits, so it cannot know what happens while the intent waits to be published. The subscriber therefore also checks the order's current state when it re-reads the row: a notification that asks for a delivery review is not pushed once the order is no longer `DELIVERED` (the same rule the inbox uses for its "action needed" view). A newer order version alone does not hold a notification back: accepted, picked up and delivered notices that commit in quick succession are each pushed. In every case the recipient still receives the inbox refresh hint, and the row stays in history.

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
| RabbitMQ becomes unavailable | Publishing stops; pending intents remain in PostgreSQL. The replica's business-event consumer reports the lost connection and the process drains and exits with a non-zero code (the behaviour `main` already had) | Compose's restart policy or the orchestrator starts the replica again. It refuses sockets until its realtime queue exists, then relays the pending intents; clients reconnect and fetch history. |
| Client is offline | No durable queue is reserved for that browser | Existing REST APIs return missed persisted data after reconnect. |
| Replica loses only its realtime subscriber connection | Its temporary queue can disappear. Existing sockets are closed with code 1012 and new sockets are refused with code 1013 until the subscriber is ready again; `/ready` reports not ready | The subscriber declares a fresh queue under a new name; clients reconnect after their backoff and reconcile from REST. |
| Same signal arrives twice | Replica/browser caches suppress recent duplicate effects | Persisted rows remain unique; message and notification lists merge by ID. |
| Delivery handler stalls on a database read | Each attempt is abandoned at its five-second deadline, or at once when the subscriber closes, even though the read itself cannot be interrupted. An attempt that returns after its deadline is not counted as handled, so the signal's id is not remembered as done | A late read does not push after cancellation. After three attempts the hint is dropped and clients reconcile from REST. |
| A client sends a malformed WebSocket frame | Every socket has an error listener from the moment it connects, including one being refused with 1013 | The socket is closed; the replica keeps running. |
| A queue fills up or a signal expires | A live hint can be discarded | REST reconciliation repairs persisted state. |

This is **durable storage plus retryable publication and best-effort live push**, not end-to-end exactly-once delivery. Broker outages can interrupt user sends; the promise is preservation of already committed data, not uninterrupted availability.

Readiness currently depends on the database and domain/realtime consumers. If every replica is removed from routing while the broker is down, REST may also be temporarily unreachable through the gateway. Reconciliation resumes when healthy endpoints return. Direct-service outage tests do not establish gateway availability during that outage.

```mermaid
stateDiagram-v2
  [*] --> Starting: Process starts
  Starting --> Serving: Realtime queue declared, consumer and database ready
  Starting --> Starting: New socket refused (1013)
  Serving --> Resubscribing: Realtime connection lost, sockets closed (1012)
  Resubscribing --> Resubscribing: New socket refused (1013)
  Resubscribing --> Serving: Fresh queue declared
  Serving --> Draining: Business consumer lost or stop signal
  Resubscribing --> Draining: Business consumer lost or stop signal
  Draining --> [*]: Exit, orchestrator restarts the replica
```

The browser already refreshes on reconnect and uses periodic/focus reconciliation. Message/notification ID merging prevents repeated list entries. New bounded caches suppress notification callbacks and moderation notices across socket reconnects; they are not permanent delivery receipts and reset on logout/page reload.

### Retries and dead letters: what exists today

A dead-letter queue is a place where a message is parked after it could not be processed, so it stops being retried but is not lost and can be inspected or replayed. Three different paths in this design could have one. Only the first does.

| Path | What happens to a failure today | Dead-letter handling |
|---|---|---|
| Business events on the shared work queues (`notification-service.events`, `chat-service.events`) | Bounded retries, then the message moves to that service's dead-letter queue | Exists and is unchanged by this work; see [Failed Asynchronous Message Recovery Design](Failed-Asynchronous-Message-Recovery-Design) |
| Realtime signals on a replica queue | Three handler attempts, then the signal is acknowledged and dropped with a `realtime_signal_dropped` log line. A signal can also expire after 60 seconds or be pushed out when the queue holds 10,000 | None. The queues are exclusive to one replica and disappear with it; the signal carries identifiers only and the row it points to stays in PostgreSQL |
| Outbox rows waiting to be published | A failed publication releases the row and it is retried about every second, with no limit and no maximum age. The row's `attempts` column is incremented but nothing reads it. A row is deleted only after RabbitMQ confirms it | None. A row that can never be published (for example a payload larger than the broker accepts) is retried indefinitely; other rows are not blocked by it |

Two consequences of the last row are worth knowing. After a long broker outage the whole backlog is published when the broker returns; the subscribers then re-read current data, so a notification is pushed only if it is still unread and its action is still open, while a chat message is pushed whatever its age. And because the failure of an outbox row is a failure to reach RabbitMQ, parking such a row would mean a database-side state or table, not a RabbitMQ queue.

**Open decision (author):** whether realtime signals or outbox rows should get dead-letter handling, and if so after how many attempts or what age, where parked items are kept and who replays or discards them. Nothing is implemented for it and no choice is recorded here.

## 7. How this fits ECS and local development

The core design needs multiple service processes, PostgreSQL and RabbitMQ. It does **not** depend on a particular orchestrator. The cloud deployment is ECS; the earlier K3s deployment has been replaced and the repository no longer contains Kubernetes manifests.

| Environment | A replica is | Networking responsibility |
|---|---|---|
| ECS deployment | A Chat or Notification task | Gateway/Service Connect reaches a task; each task separately connects to the shared AMQP endpoint. |
| Local development and tests | A service process/container | Existing Compose broker and service databases; tests start two server instances explicitly. |

The newer cloud guide targets a three-node RabbitMQ cluster behind a private NLB and PostgreSQL on RDS. This delivery design can use those endpoints. Durable business queues and database failover remain separate concerns from disposable realtime queues: losing a replica queue is expected and repaired through history recovery. A three-node broker proposal does not, by itself, prove the actual cluster, queue replication or node-replacement procedure has been deployed and tested.

**Integration still required before release:**

1. ~~Reconcile the local branch with `main`'s ECS preparation.~~ Done locally: the implementation was written on `fbd4f7e` and keeps its shared-messaging consumers, in-flight-send handling and shutdown sequence; the relay and subscriber were added to that sequence.
2. Review and merge [pull request #246](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/246) once its CI run passes. Until then nothing below can start.
3. Apply both additive outbox migrations (`20261109000000_realtime_outbox` in each service). The service images already package the shared messaging workspace; the image builds themselves were not run for this change.
4. Configure per-service broker URLs through secrets. The exchange names have defaults; `RABBITMQ_REALTIME_EXCHANGE` is an optional per-service override and must not be set once for both services. The existing broker permissions (`chat-service\.events(?:\..+)?`, `notification-service\.events(?:\..+)?`) already cover the default exchanges and replica queues, so `docker/rabbitmq/definitions.json` is unchanged; a custom name must fit those permissions.
5. Confirm the ECS task settings against a running deployment. The ECS definitions that reached `main` after this work started (`infra/terraform/ecs/applications.tf`) already health-check backend containers on `/ready`, which now includes the realtime subscriber, and set a 30-second stop timeout, longer than the 10-second in-process drain bound. They were read, not exercised: no task has run this code.
6. Roll all replicas to the new code. During a mixed old/new rollout, old replicas still miss broadcasts and rely on REST catch-up.
7. Run the deployment acceptance checks below through the real gateway and across different tasks/hosts.

Docker Compose, the broker definitions and the ECS definitions needed no change: Compose already gives Chat and Notification a 30-second stop grace period and restarts them on exit. The implementation does not provision ECS, RDS or a RabbitMQ cluster. No second broker, Redis or Kafka is introduced.

## 8. Evidence and release checks

The following results were observed on **9 November 2026** on a **local checkout** of the branch behind [pull request #246](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/246) (head `da3b89c`, which includes `main` at `bdc1d19`). They are not results for remote `main`, for a CI run or for a deployed build, and they replace the counts recorded earlier for the unavailable `codex/` branch.

| Check | Observed result |
|---|---|
| `npm run typecheck` (all workspaces), `npm run lint`, `npm run ci:validate-tests` | Passed; the matrix reports 20 workspace suites and 4 system-test commands consistent |
| Affected unit suites | 196 passed, 0 failed, 0 skipped: shared messaging 12, Chat 52, Notification 74, student app 58 |
| PostgreSQL integration | 25 passed, 0 skipped: Chat 7, Notification 18 |
| RabbitMQ + PostgreSQL messaging | 23 passed, 0 skipped: Chat 10 (4 existing, 6 cross-replica), Notification 13 (7 existing, 6 cross-replica) |
| Builds | Shared messaging, Chat, Notification and student app built |
| Supplementary: Notification entry point with the broker application stopped and started | A new socket during startup: refused with 1013, then accepted once the subscriber was ready. `rabbitmqctl stop_app`: the process exited with code 1. After `start_app` and a restart of the service: 1013, then accepted, `/ready` 200 |
| Supplementary: one unmasked WebSocket frame sent to each real entry point while it was refusing sockets | Chat and Notification stayed up and became ready. With the error listener removed, the Notification process exited with code 1 |
| Supplementary: the acceptance driver's event burst (created, accepted, picked up, delivered, then completed) replayed against the real Notification entry point | Accepted, picked up and delivered pushed in order; nothing new for the requester after completion; the courier got exactly the completion notice |

The cross-replica suites start two instances of the service code (hub, subscriber and relay each) against one real PostgreSQL schema and one real RabbitMQ vhost, with WebSocket clients on both:

| Scenario | Test |
|---|---|
| Alice on Chat A sends to Bob on Chat B once; her echo carries her `clientId`; outsiders receive nothing | RT2.1 |
| A writer that stops after commit leaves a pending intent; delivery follows the membership at delivery time, so a replaced courier receives nothing | RT2.2, RT2.4 |
| A replayed signal pushes nothing and creates no row | RT2.3, RT3.2 |
| A relay that dies after publishing is superseded after its lease; completion or release by the old owner is refused | RT2.4, RT3.5 |
| The broker connection is cut through a TCP proxy: the committed message and its intent survive, the queue is recreated and the intent drains | RT2.5 |
| An order event consumed on Notification A reaches the recipient on B once; an unrelated user receives nothing | RT3.1 |
| A stale event and an already-read notification are kept as history and never pushed | RT3.3 |
| A delivery review overtaken by completion while its intent waited is kept as history and not pushed | RT3.3 (second test) |
| Accepted, picked up and delivered that all commit before any signal is published are each pushed | F5.1 to F5.3 test in the Notification cross-replica suite |
| A subscriber closed while its reconnect is in flight leaves no queue or broker connection behind | Chat cross-replica suite |
| A `clientId` of 200 characters is echoed unchanged to the sender and never to the other participant | Chat hub unit test |
| Read and read-all on A refresh the user's sockets on B and nobody else's | RT3.4 |
| A client that was offline recovers the missed notification over REST | RT3.5 |
| A handler attempt that cannot be interrupted is abandoned at its deadline; an attempt that returns late is not counted as handled; no further attempt starts after cancellation | Shared messaging unit tests |
| A repeated notification id or moderation notice id produces one display effect; the cache holds 1,000 ids | RT4.1 to RT4.3 (student app unit tests) |

**Limits of this evidence:**

- Environment: Windows 11 with Docker Desktop, Node 22.16.0, PostgreSQL 16.14 and RabbitMQ 3.13.7 in throwaway containers.
- The browser checks (RT4) exercise the cache and the two rules as pure functions; the React hooks were not driven in a browser.
- The refusal of new sockets with 1013 and the error listener on every socket live in the two entry points and have no automated test; they were checked by hand as described above.
- The acceptance job (`npm run test:acceptance` against the Compose stack) could not be run locally: the image builds failed on package downloads. It is covered by CI only.
- The broker-interruption test cuts the realtime connections of the test instances. In the real entry points a broker outage also ends the business consumer, so the process exits and is restarted, as the supplementary check shows.
- Not executed: the full `npm test`, the suites of services this change does not touch, Docker image builds, the browser UAT drivers, any ECS rollout, load tests, RabbitMQ cluster failover and OS-level kill drills.
- CI ran the repository test matrix and the acceptance job on Linux for pull request #246 and passed on head `da3b89c`. The counts in the table above are from the local Windows checkout, not from that run.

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
| Queue bounds | 60-second message TTL; 10,000 queued signals; the oldest signal is dropped when full (`drop-head`) |
| Handler execution | Prefetch 20; concurrency 1; three attempts; five-second deadline per attempt |
| Relay defaults | 250ms idle poll; 30-second lease; one-second failed-publication delay; up to 20 rows claimed per pass |
| Socket close codes | 1012 when the replica's subscription is lost; 1013 for a new socket while the subscriber is not ready |
| Publish/connection deadline | Five seconds; broker confirms required |
| Connection recovery delay | Backs off to at most ten seconds |
| Replica dedup cache | Most recent 10,000 successfully handled event IDs |
| Browser display-effect cache | Most recent 1,000 IDs per mounted session |
| Configuration | `RABBITMQ_URL` secret; optional per-service `RABBITMQ_REALTIME_EXCHANGE` |

Messages sent to these realtime queues are transient signals. Existing durable business-event queues keep their separate retry/dead-letter processing. Exhausted realtime handler attempts drop the hint and trigger client reconciliation; they do not create a durable offline-inbox queue.

Outbox tables are `chat_db.realtime_outbox` and `notification_db.notification_realtime_outbox` (database and table names). Monitor pending count, oldest pending timestamp, consumer readiness and repeated retry errors. Pending rows can grow throughout a prolonged outage; this change does not install dashboards or alarms.

## Appendix B. Implementation map and test commands

These paths are in pull request #246; they are not on `main` until it is merged.

| Responsibility | Location |
|---|---|
| Fanout publisher, per-replica subscriber, leased relay, recent-event cache | `packages/messaging/src/realtime.ts` |
| Outbox claim, owner-checked complete and release (SQL, shared by both services) | `packages/messaging/src/outbox-sql.ts` |
| Outbox tables | `prisma/migrations/20261109000000_realtime_outbox/` in both services |
| Chat atomic write | `services/chat-service/src/conversations/store.ts` |
| Chat delivery with the current-membership check | `services/chat-service/src/realtime/delivery.ts` |
| Notification atomic writes | `services/notification-service/src/notifications/store.ts` |
| Notification current-state delivery | `services/notification-service/src/notifications/realtime.ts` |
| Socket authorization and lifecycle | Both services' `src/ws/hub.ts` and `src/index.ts` |
| Browser display deduplication | `apps/student-app/src/hooks/recentIds.ts`, used by `chat/useChat.ts` and `notifications/useNotifications.ts` |
| Cross-replica tests (two instances, real PostgreSQL and RabbitMQ) | `test/realtime.integration.test.ts` in both services |

After dependency installation and disposable database/broker setup, set `CHAT_TEST_DATABASE_URL`, `NOTIFICATION_TEST_DATABASE_URL`, `CHAT_TEST_RABBITMQ_URL` and `NOTIFICATION_TEST_RABBITMQ_URL` to the test resources. The test accounts need permission to create/drop their isolated schemas and service-prefixed test exchanges/queues. Missing URL variables make integration suites skip, which is not passing evidence.

On Windows, write `127.0.0.1` rather than `localhost` in the test URLs when the containers publish on `127.0.0.1` only. With `localhost` every new database connection first tries IPv6, and the Chat concurrent-append test fails with `Unable to start a transaction in the given time`; this was reproduced on an unmodified checkout and disappears with `127.0.0.1`.

```bash
npm run typecheck
npm run lint
npm run ci:validate-tests
npm run test:unit -w @campus-errand/messaging -w @campus-errand/chat-service -w @campus-errand/notification-service -w @campus-errand/student-app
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
