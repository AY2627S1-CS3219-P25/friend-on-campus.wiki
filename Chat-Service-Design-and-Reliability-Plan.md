<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-10-24
Scope: At Reallyeasy1's request, reorganized the main body around D4, moved post-D4 design material into Appendix A, and added a copyable Claude Code prompt for drafting D4 specifications only. Existing policies remain proposals; no application changes.
Author review: <to be completed by Reallyeasy1>

Tool: Codex (model: GPT-6), date: 2026-10-24
Scope: At Reallyeasy1's explicit request, inspected Chat PR #148, current main, related PR #184, issue #56 and the wiki; drafted this design proposal, implementation recommendations, diagrams and bounded delivery plan. Proposed policies and interfaces are not represented as human-approved decisions or implemented behavior.
Author review: <to be completed by Reallyeasy1>
-->

# Chat Service: design and reliability plan

**Status:** Proposal for review, with a verified description of PR #148. **Reviewed:** 24 October 2026. **Feature:** F8, [issue #56](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/56). **Intended owner:** Reallyeasy1, as assigned on that issue.

**Recommendation:** finish the existing Chat Service with reliable permission checks, message acknowledgements and history recovery. Keep one Chat instance, PostgreSQL and the existing WebSocket path. Use the Order Service's existing versioned response for authorization in the D4 release; do not make Chat completion depend on the full notification redesign.

**D4 scope boundary:** the main body describes the current system and the proposed D4 work only. All post-D4 design options are collected in [Appendix A](#appendix-a--post-d4-options-not-release-requirements); they are not implementation tasks or D4 release gates. Section 12 contains the copyable Claude Code specification prompt. Publishing the proposal does not approve its policy changes, merge the PR, or establish test completion. The [AWS Deployment and D4 Delivery Plan](AWS-Deployment-and-D4-Delivery-Plan) remains the overall delivery plan.

## Reading guide

| Start here | Purpose |
|---|---|
| [1. Evidence and scope](#1-evidence-and-scope) | Inspected sources and the D4 boundary |
| [2. Current design](#2-current-design) | What PR #148 currently does |
| [3. Requirements and access policy](#3-requirements-and-access-policy) | F8 behavior and policy decisions still awaiting review |
| [4. D4 architecture](#4-recommended-d4-architecture) | Authoritative access checks and the limited role of events |
| [5. Message reliability](#5-message-reliability) and [6. Recovery](#6-history-reconnect-and-interface-behavior) | Send, acknowledge, retry and recover history |
| [7. Data and contracts](#7-data-and-contract-changes) | D4 schema and API changes |
| [8. Security](#8-security-and-failure-behavior) and [9. AWS rollout](#9-aws-deployment-and-migration) | Bounds, failure handling and safe deployment |
| [10. Verification](#10-verification-and-release-evidence) and [11. Delivery plan](#11-prioritized-improvements-and-delivery-plan) | Acceptance cases, capacity and release gates |
| [12. Claude Code prompt](#12-claude-code-prompt--d4-specifications-only) | Copyable instructions to draft implementation-ready specifications |
| [13. Sources](#13-source-index-and-review-bookkeeping) | Evidence and attribution |
| [Appendix A — post-D4](#appendix-a--post-d4-options-not-release-requirements) | Deferred options for reference only; excluded from D4 specifications |

## 1. Evidence and scope

| Source | Reviewed state |
|---|---|
| [Chat PR #148](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148) | Open and unmerged; head `7622df52e8b219dbac32c3d3b64154e5d08e91e0`; base recorded by the PR is `a6aff2361f0711d84d2ad2fa5f30f781c5cbf1a5` |
| [Main](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/tree/52d791e4eea28ce7d817f025ef096f8d96bda467) | `52d791e4eea28ce7d817f025ef096f8d96bda467`; includes courier unassignment, Order versions and shared messaging infrastructure |
| Wiki | Reviewed clone `a97119d2d8b2b1a428bce478175c9dd21e0f518f`; Architecture, Services, Order Service, Authentication and Roles, Decisions and Open Questions, Roadmap, Team Conventions and the AWS plan |
| [Notification PR #184](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/184) | Open and unmerged at `1f5fc35df5be12a0c91b28e646be95b49402595a`; proposes versioned Order events and `order.unassigned`. These are a possible shared dependency, not functionality already on main |
| Review evidence | Seven unresolved threads on #148 when checked on 24 October; links appear in section 11 |

The implementation has a useful foundation: separate service/database ownership, durable messages, server-side authentication, a per-conversation sequence, plaintext rendering and existing automated tests. The main work is to close correctness gaps and integrate with newer main changes.

**D4 scope:** private text chat attached to an accepted errand; current participants; retained chronological history; live delivery; clear failure feedback; read-only terminal errands; one deployed instance. **Outside D4 scope:** attachments, typing indicators, read receipts, presence, search, message editing/deletion, group chat, mobile push, Chat-generated notification campaigns, horizontal scaling and another database or broker technology.

## 2. Current design

### 2.1 Ownership and request paths

```mermaid
flowchart TB
    Student["Student app · Tasks panel"]
    Gateway["NGINX gateway"]
    subgraph ChatBoundary["Chat Service · port 8006"]
        API["REST history + WebSocket hub"]
        Rules["Conversation rules"]
        Consumer["Order-event consumer"]
    end
    DB[("PostgreSQL · chat_db")]
    Order["Order Service · authority"]
    Events["Order outbox publisher → RabbitMQ"]
    Student -->|"HTTP / WS in current local setup"| Gateway
    Gateway -->|"/api/chat and /ws/chat/"| API
    API --> Rules
    Rules -->|"Messages and local membership"| DB
    Rules -.->|"Order lookup only if row absent"| Order
    Order -->|"Committed lifecycle events"| Events
    Events --> Consumer
    Consumer -->|"Local lifecycle projection"| DB
    classDef client fill:#eff6ff,stroke:#2563eb,color:#172554
    classDef service fill:#f0fdfa,stroke:#0f766e,color:#134e4a
    classDef data fill:#f5f3ff,stroke:#7c3aed,color:#3b0764
    class Student,Gateway client
    class API,Rules,Consumer,Order,Events service
    class DB data
    style ChatBoundary fill:#f8fafc,stroke:#94a3b8
```

*Figure 1 — Current PR topology.* Solid arrows show normal paths; the dashed arrow is the existing fallback. PR #148 defaults to the polling outbox publisher, with CDC available as an optional profile; reviewed main uses the three Debezium publishers. Integration must preserve main's newer publishing path. Authentication uses the shared Ed25519 verifier; Chat does not call User Service for every message. [S1–S4, S8]

| Component | Current responsibility |
|---|---|
| Order Service | Owns assignment and lifecycle. Chat accesses its API, never its database |
| Chat Service | Owns conversations, messages, sequence allocation, REST history and socket connections |
| PostgreSQL | One unique conversation per order; append-only messages with unique `(conversationId, sequence)` |
| RabbitMQ consumer | Reacts to accepted, in-transit, delivered, completed, cancelled and expired events |
| Student app | Opens chat within Tasks; reconnects its socket; merges messages by ID and sorts by sequence |
| Notification Service | Owns the bell/inbox. It does not store or deliver Chat's message history |

Current HTTP contract: `GET /api/chat/:orderId?afterSequence=0&limit=50`, with a maximum page size of 100. Current socket contract: first `AUTH`, then `SEND`; server replies with `AUTH_OK`, `MESSAGE` or `ERROR`. `SEND` may include `clientId`, but successful `MESSAGE` frames do not return it. The socket authenticates within five seconds, pings every 30 seconds, and closes when its access token expires. [S2–S4]

### 2.2 Where the present design breaks down

| Current mechanism | Failure consequence |
|---|---|
| An existing local conversation bypasses Order lookup | Unassignment is invisible; the former courier may retain access |
| Every accepted event overwrites `courierId` | An old acceptance replay can restore a former courier after a new courier has taken over |
| Permission and closure checks happen before the append transaction | A concurrent local closure or reassignment can commit before a message is inserted |
| Any incoming message settles every pending send | Another participant's message can incorrectly mark a failed send successful and clear its draft |
| No persisted send identifier | A response lost after commit can cause duplicate messages when the student retries |
| The client loads only the first 100 messages | Reopened threads can hide their newest messages; reconnecting does not recover missed history |
| Closure is refreshed only when the panel reloads | The open composer can remain enabled after the errand finishes |
| Lifecycle events for an absent row are ignored | A terminal event arriving before acceptance can be lost; later acceptance can create an apparently open thread |

These are specific failure modes, not evidence that every normal chat journey fails. Existing test counts and CI success do not cover these interleavings. [S1–S5, R1–R7]

## 3. Requirements and access policy

### 3.1 Traceability

| Requirement | Proposed behavior and completion evidence |
|---|---|
| F8.1 / F8.1.1 | An accepted errand opens a private thread for its requester and current courier; lazy creation is allowed to recover event lag. Verify through two student accounts |
| F8.1.2 | Other students and former couriers cannot read, send or receive new content after a completed reassignment is observed. Test REST, sockets and already-open tabs |
| F8.2 | New messages only in `ACCEPTED`, `IN_TRANSIT`, `DELIVERED`; validate at the server |
| F8.2.1 | Connected participants receive live messages; missed delivery is recovered through REST automatically |
| F8.2.2 | Plain text, authenticated sender username and server timestamp; sequence defines stable conversation order |
| F8.2.3 | Reject blank input; correlate errors with the attempted send; preserve drafts and distinguish rejection from unknown outcome |
| F8.3 / F8.3.1 | Retain accepted messages; load all pages and recover gaps after reconnect |
| F8.3.2 | Retain authorized read access after supported terminal statuses; reject new writes. `FAILED` needs an Order contract decision because it is absent from the current status union |

### 3.2 Proposed permissions

| Order state | Requester | Courier held on current Order record | Former courier / other student |
|---|---|---|---|
| `ACCEPTED`, `IN_TRANSIT`, `DELIVERED` | Read + send | Read + send | Deny |
| `OPEN` after unassignment, with an existing conversation | Read only | None assigned | Deny |
| `COMPLETED`, `CANCELLED`, `EXPIRED`, with history | Read only | Read only if the authoritative Order still identifies that courier | Deny |
| Never accepted; `PENDING` or `REJECTED` | No thread | No thread | Deny |
| `DISPUTED` | Deny writes; read only after participant verification | Same | Deny |
| Unsupported future or malformed status | Deny all until the contract is understood | Deny all | Deny all |

Do not manufacture a `FAILED` status or `order.failed` event inside Chat. Likewise, `DISPUTED` exists in the shared type but is not justification to invent a new lifecycle transition. Unknown or malformed upstream states fail closed.

```mermaid
flowchart TB
    Unknown["Unverified state"] -->|"Fetch authoritative Order"| Check{"Known status and participant?"}
    Check -->|"No"| Denied["No content returned"]
    Check -->|"Active assignment"| Active["Read + send"]
    Check -->|"Retained terminal history"| ReadOnly["Read only"]
    Active -->|"Unassigned"| Paused["Requester reads · no sends"]
    Paused -->|"New courier accepts"| Active
    Active -->|"Completed or cancelled"| ReadOnly
    Paused -->|"Cancelled or expired"| ReadOnly
    classDef active fill:#ecfdf5,stroke:#059669,color:#064e3b
    classDef restricted fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef neutral fill:#eff6ff,stroke:#2563eb,color:#172554
    class Active active
    class Denied,ReadOnly,Paused restricted
    class Unknown,Check neutral
```

*Figure 2 — Proposed Chat permissions.* These are derived access states, not additional Order statuses. Every arrow requires a verified newer Order state; timestamps or message arrival order alone do not authorize a transition.

### 3.3 Decisions to record before implementation is accepted

| Decision | Source conflict / recommendation |
|---|---|
| **D1: unassignment** | PR comments record the author's earlier S1 policy of retaining the old courier until the next acceptance. F8.1.1 says currently assigned courier. Recommend revoking the former courier on unassignment, with the in-flight boundary below |
| **D2: administrator access** | Current code allows admin reads under an author-recorded D8 extension; issue #56 says reject other users. Recommended F8 baseline denies non-participant admins. If the team retains moderation access, amend the requirement explicitly and add an audited read-only path before enabling it |
| **D3: history after reassignment** | To preserve the one-conversation model, proposed D4 behavior lets the new courier read the existing errand thread and removes the former courier. This exposes the earlier discussion to the new courier and must be an explicit product decision. Assignment-private history would require separate segments/access rules and extra tests |
| **D4: access timing** | Authorize each operation against a fresh Order snapshot. An operation already authorized while a transition is concurrent may finish against that snapshot. Requests started after a completed transition must see the new assignment/status. This is not instantaneous cancellation of in-flight data |
| **D5: terminal history** | Retain the courier identified by the terminal Order record. If the desired policy is access for every historical courier, F8.1.2 and the data model need an explicit amendment; do not infer it from old messages |
| **D6: size and abuse limits** | Current author-recorded S2 uses unlimited text. Recommend the bounded defaults in section 8; record the change rather than silently altering the interface |

These decisions are **proposals awaiting the author's review**, not approvals supplied by this document. They do not prevent preparing the design, but they affect acceptance tests and release readiness.

## 4. Recommended D4 architecture

### 4.1 Treat Order as the authority on each operation

The current Order DTO already supplies `version`, `status`, `requesterId` and `courierId`. Extend Chat's Order client to retain and validate these fields. For **every history page and SEND**, fetch that snapshot using the caller's verified token, authorize against its participants, and synchronize Chat's local row under a lock. Do not use a time-based permission cache for the D4 baseline. [S6]

The browser must never supply authoritative sender identity, recipients, Order version or write permission. Keep the authenticated token in the server-side socket context only until expiry so SEND can perform the same Order lookup as REST. Do not log it or place it in a URL. An HTTP 200 from Order is not itself permission to read chat: Order discovery exposes some orders to non-participants, so Chat must compare participant IDs.

```mermaid
flowchart LR
    subgraph Preflight["Before the transaction"]
        direction TB
        Request["History page or SEND"] --> Auth["Verify identity and input"]
        Auth --> Order["Read current Order snapshot"]
    end
    subgraph Transaction["One short database transaction"]
        direction TB
        Lock["Lock row and apply newer version"] --> Access["Recheck participant access"]
        Access --> Work["Read page or resolve clientId"]
        Work -->|"New send"| Insert["Require writable state and append"]
        Work -->|"History or identical retry"| Result["Commit result"]
        Insert --> Result
    end
    Reply["Reply after commit"]
    Preflight -->|"Verified snapshot"| Transaction
    Transaction --> Reply
    classDef input fill:#eff6ff,stroke:#2563eb,color:#172554
    classDef txn fill:#f5f3ff,stroke:#7c3aed,color:#3b0764
    class Request,Auth,Order,Reply input
    class Lock,Access,Work,Insert,Result txn
    style Preflight fill:#f8fafc,stroke:#94a3b8
    style Transaction fill:#faf5ff,stroke:#a78bfa
```

*Figure 3 — Proposed authorization boundary.* The Order HTTP call finishes before opening the database transaction. This avoids holding a database lock across a network timeout. Both reads and writes use the same policy. Any failed check stops the operation with a denial or retryable error; the diagram shows the successful path.

Apply these transaction rules:

1. Ensure the conversation row exists for an eligible order using the unique `orderId`, then acquire its row lock. Handle concurrent creation by re-reading the winning row.
2. Compare the fetched `Order.version` with `Conversation.orderVersion`. Apply a higher version; accept an equal consistent snapshot; never overwrite a higher local version with an older response. An inconsistent equal-version payload is an error to investigate.
3. If the local version advanced while this request was fetching, re-evaluate against that newer verified state. If it cannot be validated, retry the lookup once, then return a retryable error. Never retry indefinitely while holding the lock.
4. Recheck participant access inside the transaction. For SEND, first return an authorized identical existing message if the idempotency key matches; check active write state before any new insert. This permits acknowledgement of an already stored message after closure without permitting a new message. Return recipients from the validated transaction result, not an earlier read.
5. History reads authorize and select their page under the same conversation lock. This serializes them with local permission changes. Keep the transaction short and page size bounded.

PostgreSQL row locks protect the Chat transaction from other local updates. They **do not lock the Order Service's transaction**. The proposed guarantee is access at the fresh Order snapshot plus serialization against newer state already known locally; it does not promise an atomic commit across both services. If the team requires “no message can commit after the Order terminal commit, even for an overlapping request,” it needs an Order-side coordination protocol and additional failure handling. Do not claim that a second HTTP check or a database lock in Chat provides that guarantee. [T1]

### 4.2 What happens to the event consumer

For the D4 baseline, events are **advisory lifecycle signals**, not permission grants. Unversioned events must not replace verified membership or reopen a thread. A missing conversation can be created lazily on an authorized open; an accepted-event provisional row must remain unverified until an Order snapshot is obtained.

Keep consumer connectivity visible, but do not let a replayed event bypass the mandatory lookup. The minimal implementation can stop applying legacy events to authorization fields and retain their processing for diagnostics. This deliberately trades an extra internal HTTP request for a smaller correctness dependency. The versioned event-projection design is retained in [Appendix A](#appendix-a--post-d4-options-not-release-requirements) and is not part of the D4 implementation specification.

**Failure trade-off:** an Order outage temporarily prevents Chat reads and sends, even though message history remains stored. Return a clear retryable response; do not fall back to a potentially stale courier assignment. This is a proposed availability trade-off for D4, not a property of the current PR.

## 5. Message reliability

### 5.1 Give each attempted message a stable identity

Generate a UUID `clientId` once when the student submits a draft. Persist it with the message and enforce unique `(conversationId, senderId, clientId)`. A retry uses the **same** ID and normalized text. A deliberately new message gets a new ID, even if its text is identical.

Inside the transaction, authorize the caller first, then look for that ID. If it already exists with identical normalized text, return the existing message; do not allocate another sequence. If the ID was reused for different text, return `IDEMPOTENCY_CONFLICT`. Comparing the stored normalized text is sufficient here; a separate hash is unnecessary for this small payload.

An authorized duplicate may be acknowledged after closure because it represents an already stored message. A new ID after closure is rejected. A former courier who has lost read access receives no message content, including through duplicate lookup.

```mermaid
sequenceDiagram
    autonumber
    participant Sender as Sending tab
    participant Chat as Chat Service
    participant DB as chat_db
    participant Peer as Other participant
    Sender->>Chat: SEND with stable clientId
    Note over Chat: Fresh Order check and participant validation
    Chat->>DB: Lock, authorize, find clientId
    alt First valid submission
        Chat->>DB: Insert message with next sequence
        DB-->>Chat: Commit message
    else Identical retry
        DB-->>Chat: Return existing committed message
    end
    Chat-->>Sender: ACK with clientId and message
    Chat-->>Peer: MESSAGE after commit
    Note over Sender,Peer: REST recovers any missed committed messages
```

*Figure 4 — Proposed durable acknowledgement.* The Order lookup is summarized to keep the diagram to four participants. ACK confirms storage, not delivery to the other student's device or a read receipt.

Return `ACK` to the originating socket and settle **only its matching `clientId`**. Continue `MESSAGE` fan-out to the participants' tabs; incoming MESSAGE frames update history and never settle unrelated sends. Replayed MESSAGE frames are harmless when clients deduplicate by message ID.

### 5.2 State the outcome honestly

| UI state | Meaning | Student action |
|---|---|---|
| Sending | Request was submitted; no authoritative answer yet | Keep the pending bubble/draft |
| Sent | Matching ACK confirms durable storage | Clear that draft; display server sequence/time |
| Not sent | Server rejected before a new insert, for example blank text or closed thread | Preserve text; show the reason |
| Confirmation pending | Timeout, disconnect or internal error left commit outcome uncertain | Reconnect and retry using the same clientId |

The current wording “Connection lost; your message was not sent” is unsafe after the request has reached the server. Replace it with an uncertain-outcome message. Automatically reconcile pending sends after reconnect, with bounded retries; do not silently generate a new ID. A full browser reload need not recover an unsent draft in D4—avoid introducing persistent local storage of private chat text merely for convenience.

The existing row lock and unique sequence constraint remain useful. Allocate sequence only for a new committed insert. There is no requirement for a global message order across different errands. A process crash after commit but before ACK leaves one stored message, recoverable by the same ID or REST history. [S1, T1]

## 6. History, reconnect and interface behavior

### 6.1 Recover from the database, not from socket memory

Keep `GET /api/chat/:orderId` and forward sequence pagination. On first open, start at zero and fetch pages of 100 until complete, yielding between pages and supporting cancellation when the panel closes. Show “Loading earlier conversation…” while incomplete. This is the D4 fix for the current first-100-only behavior. A different history-loading interface is outside this release scope; see Appendix A.

Proposed response metadata adds `highWaterSequence`, `nextAfterSequence` and `hasMore`. The first page captures the highest sequence for that conversation; subsequent pages pass it as `throughSequence`, so new traffic cannot make catch-up endless. The query is `afterSequence < sequence <= throughSequence`, ordered ascending. Authorization is repeated for every page.

```mermaid
sequenceDiagram
    autonumber
    participant UI as Open chat panel
    participant WS as Chat socket
    participant REST as Chat history API
    UI->>WS: Reconnect and AUTH
    WS-->>UI: AUTH_OK
    UI->>REST: GET after confirmed REST cursor
    REST-->>UI: Page and high-water H
    loop Until REST cursor reaches H
        WS-->>UI: Concurrent MESSAGE if one arrives
        UI->>REST: GET after cursor, through H
        REST-->>UI: Ordered page and next cursor
    end
    Note over UI: Merge by ID and display by sequence
    UI->>REST: Reconcile again on focus or timer
```

*Figure 5 — Proposed reconnect recovery.* A socket frame with sequence 105 must not advance a REST cursor from 100 to 105 while messages 101–104 are missing. Maintain the cursor of completed REST coverage separately from the largest live sequence seen.

Refresh open threads after `AUTH_OK`, when the tab regains focus, when an order status/assignment changes, and on a modest reconciliation timer while a panel is visible. **Proposed default: 15 seconds**, with only one catch-up request chain per thread and backoff on failures. This also repairs an isolated missed push when the socket itself stayed connected. Measure the extra Order/Chat requests before treating the interval as final.

Cancel or ignore obsolete responses after logout, account switch, panel close or a newer refresh generation. Do not let a slow earlier response restore revoked content. On a definitive 403, clear that thread's messages and disable its composer. On a temporary service error, preserve the display with a visible stale/unavailable indicator and disable sends; do not label an unknown state as open.

### 6.2 Keep the interface simple

| Situation | Required interface behavior |
|---|---|
| Never-accepted errand | Hide chat or explain that chat starts after acceptance; avoid a misleading empty thread |
| Terminal errand | Show retained history and a clear read-only reason |
| Unassigned/reassigned while panel is open | Refresh authoritative state; disable old courier access; update composer for remaining participants |
| Reconnecting | Visible connection indicator; no false “sent” state |
| One send fails while another succeeds | Update only the corresponding pending bubble; retain the failed text |
| Plain text containing markup | Render as text; no raw HTML or automatic execution |

For D4, reuse the Tasks status update plus REST reconciliation; no additional state-broadcast frame is required. Client controls improve usability; server authorization remains mandatory.

## 7. Data and contract changes

### 7.1 Proposed minimal schema

| Entity | Keep | Add / change for D4 |
|---|---|---|
| Conversation | UUID id, unique orderId, requesterId, createdAt, lifecycle timestamps, message relationship | Nullable `courierId`; nullable `orderVersion` and `orderStatus` for migration; `verifiedAt` for diagnostics. Null version means unverified, never permission to send |
| Message | UUID id, conversationId, sequence, authenticated sender snapshot, text, sentAt | Nullable `clientId` on old rows; required for new protocol sends; unique `(conversationId, senderId, clientId)` |
| Indexes | Unique orderId and `(conversationId, sequence)` | Unique idempotency key; use the sequence index for bounded ordered pagination |

`closedAt` is an audit/display timestamp, not the sole permission flag. Derive `canSend` from the verified Order status and participant. An unassigned thread is paused, not permanently terminal; a later acceptance can resume it. Do not infer original terminal time from the moment a delayed event happens to arrive.

Do not generate synthetic Order versions or retroactive client IDs for legacy messages. PostgreSQL uniqueness permits multiple null client IDs; new frames must supply one. Legacy rows become verified through authoritative lookup. Retain original message IDs, sequence and attribution. Lifecycle timestamps that a current snapshot cannot establish should remain unknown rather than being invented.

### 7.2 Proposed protocol delta

Keep existing URL paths and `clientId` terminology. Extend the shared `packages/common-dtos` contract in a coordinated Chat/UI change.

| Direction | Proposed frame / response |
|---|---|
| Client → server | `AUTH { token, protocolVersion: 2 }`; reject unsupported versions with a refresh instruction |
| Server → client | `AUTH_OK { protocolVersion: 2 }` |
| Client → server | `SEND { orderId, clientId, text }`; UUID clientId required |
| Server → originating socket | `ACK { orderId, clientId, message }` after commit or an authorized identical retry |
| Server → participant tabs | Existing `MESSAGE { orderId, message }`; merge only, no blanket pending-send settlement |
| Server → originating socket | `ERROR { orderId?, clientId?, code, message, retryable }` with the matching ID whenever the request supplied a valid one |
| REST history | Existing `{ success: true, data: { conversation, messages } }`, plus data fields `highWaterSequence`, `nextAfterSequence`, `hasMore`; conversation adds verified `orderVersion`, `orderStatus`, `canSend` |

Use explicit errors for `FORBIDDEN`, `CLOSED`, `EMPTY`, `INVALID_INPUT`, `IDEMPOTENCY_CONFLICT`, `RATE_LIMITED`, `ORDER_SERVICE_UNAVAILABLE`, `TEMPORARILY_UNAVAILABLE` and `UNSUPPORTED_PROTOCOL`, alongside existing authentication errors. A generic internal error after a lost commit response must preserve the pending ID and be treated as uncertain, not a proven rejection.

Validate integer query parameters strictly: `afterSequence` and `throughSequence` in `0..2147483647`, `limit` in `1..100`. Reject negative, fractional, malformed or overflowing values with 400 instead of letting Prisma produce a 500. Require `throughSequence >= afterSequence`. Treat IDs as canonical UUIDs and runtime-validate upstream Order fields rather than casting arbitrary strings to `OrderStatus`.

Old tabs must not continue sending without idempotency identifiers during cutover. Deploy schema first, then the matching backend and built frontend; reject an unsupported handshake. The new client must display a reload instruction for an unsupported protocol. The pre-v2 client ignores uncorrelated ERROR frames and reconnects automatically, so that message alone cannot update its interface: require an explicit browser refresh during the planned cutover, or ship compatible frontend version handling beforehand. Preserve the existing login/refresh flow and clear socket state on logout. This is a deliberate protocol boundary, not an assumption that every browser reloads itself.

## 8. Security and failure behavior

### 8.1 Proposed bounded defaults

These are design starting points for review, not measured course NFRs or existing PR settings.

| Control | Proposed value / rule |
|---|---|
| Message text | At most 4,000 Unicode code points after trimming; validate consistently on client and server |
| WebSocket message payload | `maxPayload = 64 KiB`, including JSON and AUTH; text limit remains separately enforced |
| Send rate | Per-user token bucket: refill 1 send/second, burst 10; shared across that user's tabs on the one Chat process |
| Slow client | Close a socket if buffered outgoing data exceeds 256 KiB; recover through REST after reconnect |
| History | At most 100 rows per page; one active catch-up chain per open thread |
| Order lookup | Retain the existing 4-second timeout; bounded retry only where necessary; no network waits inside the database lock |
| Socket lifecycle | Retain AUTH timeout, token-expiry closure and ping/pong; add graceful shutdown and bounded drain |
| Origin / credentials | Allow the configured web origins; authenticate independently of Origin; keep tokens out of URLs and logs |

The current `ws` server does not configure a payload ceiling of its own. The library documents `maxPayload` and `bufferedAmount`; use these controls explicitly rather than relying on a large library default. [S4, T3]

Log identifiers, timings and error categories, not message text, access tokens or full frames. Store the sender username as the token snapshot at send time; later renames need not rewrite old messages. Do not silently add administrator access or automated retention deletion. The team's retention policy should cover backups as well as live messages.

### 8.2 Failure matrix

| Failure | Required behavior | Recovery / evidence |
|---|---|---|
| Database unavailable | No success ACK; preserve pending clientId when outcome is uncertain | Retry after recovery; prove at most one insert |
| Order unavailable | No new authorization based on cached membership; clear retryable error | Retry after Order recovers |
| RabbitMQ unavailable | Report consumer degradation; current PR may restart on broker failure, so recovery must be tested | Reconnect and REST catch-up; removing broker startup coupling is separate work |
| Commit succeeds, process dies before ACK | Message remains stored; sender sees uncertain outcome | Same clientId returns original message |
| Push fails after commit | Do not undo the stored message or claim rejection | Scheduled/focus/reconnect REST reconciliation |
| Old event is redelivered | Cannot replace verified newer membership | Replay A → B → A regression test |
| Closure/reassignment races a send | Local transaction rechecks the latest verified state | Controlled database interleaving; document cross-service in-flight boundary |
| Token expires | Close socket and refresh/reconnect through existing auth flow | Catch up open threads after AUTH_OK |
| Consumer repeatedly fails | Avoid endless hot retries; retain diagnostic dead letters | Inspect cause and replay safely after correction |

Measure connected sockets, send outcomes, commit-to-ACK latency, Order lookup failures/latency, database errors, recovery duration and broker retry/dead-letter counts. Log `orderId`, `messageId`, `clientId`, request/correlation ID and verified Order version where useful. Avoid user IDs as unbounded metric labels. An initial operator trigger can be any dead letter or repeated readiness failure; threshold tuning follows measured traffic.

## 9. AWS deployment and migration

### 9.1 Fit into the existing deployment plan

Reuse the [AWS plan's illustrated network and container diagrams](AWS-Deployment-and-D4-Delivery-Plan#4-d4-aws-deployment-design). The following is a Chat-specific view; service names identify AWS resources without adding new managed services.

```mermaid
flowchart TB
    Browser["Student browser"] -->|"HTTPS / WSS · 443"| ALB["AWS Application Load Balancer + ACM"]
    subgraph EC2["One AWS EC2 host · Docker Compose"]
        Nginx["NGINX · HTTPS 8443"]
        Chat["One Chat container · 8006"]
        Order["Order container · 8003"]
        PG[("PostgreSQL · chat_db")]
        Broker["RabbitMQ + existing CDC path"]
        Nginx -->|"Chat routes"| Chat
        Chat -->|"Authorize through API"| Order
        Chat -->|"History and messages"| PG
        Broker -.->|"Lifecycle events"| Chat
    end
    ALB -->|"Restricted target traffic"| Nginx
    PG --- Disk["Encrypted EBS · retained data"]
    Chat -.->|"Redacted logs"| CW["AWS CloudWatch"]
    classDef aws fill:#fff7ed,stroke:#c2410c,color:#7c2d12
    classDef app fill:#eff6ff,stroke:#2563eb,color:#172554
    classDef data fill:#f5f3ff,stroke:#7c3aed,color:#3b0764
    class ALB,Disk,CW aws
    class Browser,Nginx,Chat,Order,Broker app
    class PG data
    style EC2 fill:#f8fafc,stroke:#94a3b8
```

*Figure 6 — Proposed D4 deployment.* One host remains one failure domain. EBS is persistent storage, not an independently accessible database. Only NGINX's target port is exposed to the ALB; Chat, PostgreSQL and RabbitMQ ports remain internal. Other application containers are omitted here.

| Deployment concern | Required treatment |
|---|---|
| Socket routing | Preserve `/ws/chat/` separately from Notification's `/ws/`; keep the more-specific Vite proxy ahead of the generic development proxy and verify NGINX prefix/upstream behavior |
| ALB | Supports WebSocket upgrades. Proposed idle timeout 120 seconds; retain 30-second WebSocket heartbeat and verify an idle session through the real ALB. HTTP/2 PING is not a substitute for WebSocket heartbeat [T4, T5] |
| Images / secrets | Use the AWS plan's pinned ECR release images, SSM deployment and protected configuration. Chat gets its own DB/broker credentials; no public service ports or default demo passwords |
| Database ownership | Separate `chat_db` and role inside the existing PostgreSQL engine; no cross-service table access |
| Broker permissions | Add only the queue/exchange/topic permissions needed by the D4 consumer; test unauthorized binding/publishing failures. No new Order event contract is a D4 dependency |
| Readiness / startup | Distinguish process health from dependency readiness. Check gateway startup does not make an optional Chat failure take the whole core demo offline; the current Compose dependency needs integration review |
| Shutdown / rollback | Stop accepting new sends, drain in-flight transactions within a bound, close sockets, then stop; restart clients catch up. A short planned interruption is acceptable for this single-host design |
| Backup | Include `chat_db` in the existing coordinated backup/restore procedure. Restore to an isolated environment and verify message count, sequence and participant state |

Run exactly one Chat instance for D4. The in-memory socket map does not support multiple replicas; scaling design is retained only in Appendix A.

### 9.2 Safe migration and rollout

1. Reconcile #148 with current main before judging integration. Preserve main's newer Order behavior and shared messaging package; do not resurrect deleted `docs/` pages from the older branch. Publish canonical documentation in this wiki.
2. On an existing PostgreSQL volume, create the Chat role/database with an explicit, repeatable administrative bootstrap. Editing `docker/postgres-init/01-init-databases.sql` only covers fresh initialization; restarting a populated volume does not rerun it. Never delete volumes to force initialization. [S8, T6]
3. Back up, then run additive Chat migrations: nullable version/status, nullable courier where needed, nullable legacy clientId and its unique constraint. Use the service-owned Prisma client and deployment migration command.
4. Deploy protocol-v2 backend and matching frontend as one identified release. Disconnect old sockets and require old tabs to reload. Keep core login/order/credit/notification journeys in the smoke test.
5. Test two students through the public HTTPS URL: send, reconnect, duplicate retry, complete, unassign/reassign, denial to a third student, retained history and more than 100 messages.
6. If the new release fails, disable the Chat entry point and route while retaining its data, or deploy a previously verified compatible Chat build. Do not roll back to the original vulnerable authorization behavior merely because it starts successfully. Leave additive columns in place; do not run destructive down migrations.

No fourth Debezium publisher or Chat notification outbox is required for D4: message persistence plus REST recovery supplies its durability.

## 10. Verification and release evidence

**Evidence status:** this page is a design/source review. The PR reports 27 Chat unit tests, four database integration tests and two messaging tests, with no dedicated browser Chat scenario. These are PR-reported results, not a fresh execution performed for this document. All proposed tests below remain acceptance work until their results are linked. [S9]

| Layer | Essential scenario | Pass condition |
|---|---|---|
| Unit / contract | Non-participant, former courier, terminal status, unsupported state, missing username, invalid cursor/frame | Deterministic denial/error; no persistence or leaked content |
| Unit / client | Peer message arrives while own send is pending; two pending sends with one rejection | Only the matching ACK/ERROR settles its send; failed draft retained |
| Database | Two tabs submit same clientId concurrently; same ID with different text | One row/sequence; identical retry returns same ID; mismatch rejected |
| Database | Close or reassign commits locally before append obtains lock | No unauthorized new message; recipients come from the validated row |
| Database / API | Older Order lookup completes after a newer lookup | Version never regresses; stale response cannot restore membership |
| Messaging / API | Acceptance A → acceptance B → replay A; terminal before acceptance; duplicate consumer delivery, followed by authoritative history/SEND checks | Legacy/advisory events cannot restore access or override current Order state; this does not require the Appendix A projection |
| Failure injection | Kill process after insert commit and before ACK | Same-ID retry returns one stored message; no false “not sent” claim |
| Browser | Two students, multiple tabs, logout/account switch, denied third student | No cross-user cache or socket leak; correctly attributed plaintext |
| Browser | 250-message history; disconnect during sends; live message ahead of missing page | Complete ordered history, no duplicates, no skipped sequence gap |
| Browser | Complete/unassign while panel open, then attempt send/read | Updated composer/access and server-side enforcement |
| Cloud | Idle WSS, token expiry, container restart and backup restore | Reconnect works, history persists, real ALB path verified |
| Integration | Existing core and Notification journeys after Chat merge | Chat changes do not break the agreed release candidate |

Use a real PostgreSQL test for transaction interleavings, not only an in-memory mock. Use broker-backed tests for consumer behavior and browser tests for pending-send/reconnect state. Add tests to the repository's existing CI matrix and run `npm run ci:validate-tests` when scripts/categories change. Run the relevant suites, typecheck and lint; run the required full release gate on the integrated candidate.

Capture commit, environment, exact command, result and evidence link. For timing measurements, specify clients, concurrent connections, messages per second, payload size and duration. Do not substitute an invented Chat latency target for course NFRs. Test send-to-ACK and send-to-peer latency separately; they measure different guarantees.

## 11. Prioritized improvements and delivery plan

### 11.1 Improvements tied to the code review

| Priority | Improvement | Why / source |
|---|---|---|
| **Release blocker** | Fresh Order authorization, monotonic local version, unassignment policy | Prevent stale/replayed membership; [replay review](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148#discussion_r4357291704) |
| **Release blocker** | Recheck access/status under the append lock; history uses the same policy | Close the local race; [transaction review](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148#discussion_r4357291713) |
| **Release blocker** | Matching ACK plus persisted clientId and safe retry | Stop false success and duplicate uncertain sends; [acknowledgement review](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148#discussion_r4327265331) |
| **Release blocker** | Page history and reconcile on reconnect | Recover the newest/missed messages; [history review](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148#discussion_r4327267304) |
| **D4 completion** | Refresh terminal/assignment UI state | Make read-only behavior visible; [UI review](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148#discussion_r4327268936) |
| **D4 completion** | Strict query validation and bounded payloads | Avoid invalid-input 500s and unbounded work; [cursor review](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148#discussion_r4327268064) |
| **D4 completion** | Update wiki, DTOs, CI and release instructions together | Remove stale scaffold claims and branch drift; [documentation review](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148#discussion_r4327272273) |

### 11.2 Fit the work to remaining capacity

The AWS plan allocates Yong Zhe **10 hours for Chat build work, four hours for notification correctness, four hours for cross-service verification and six hours for artifacts/rehearsals**, plus six unallocated reserve hours. This page does not create another 20-hour Chat commitment. The plan below targets **10 build hours plus up to four of the existing verification hours**, and therefore competes with test coordination inside that allocation.

| Increment | Target window, SGT | Planning range | Exit evidence |
|---|---|---:|---|
| **A. Access correctness** | 24–26 Oct | 4–6 h build | Policy decisions recorded; main reconciled; versioned Order lookup and locked checks; former-courier and closure regressions pass |
| **B. Send reliability** | 26–28 Oct | 2–3 h build | Stable ID, unique constraint, matching ACK, uncertain retry and old-client handling |
| **C. Recovery and UI** | 28–30 Oct | 2–3 h build | Full history, reconnect/focus recovery, bounded inputs, current read-only UI |
| **D. Integrated evidence** | 30 Oct–1 Nov | 3–4 h verification | Database/broker/browser regressions; cloud smoke; requirement evidence indexed |
| **Release work** | 2–4 Nov | Existing team verification allocation | Full candidate regression, recovery drill and freeze |
| **Final deliverables** | 5–10 Nov | Existing documentation/rehearsal allocation | Wiki matches shipped behavior; slides, declaration, rehearsals and submission |

**Estimate: 8–12 build hours plus 3–4 verification hours, not a guarantee.** The target is credible only if the existing PR is reusable and policy decisions do not introduce assignment-private history or a distributed authorization protocol. The top end exceeds the original 10-hour build allocation; review that at the 26 October checkpoint instead of assuming spare evenings.

At that checkpoint, compare actual progress with the remaining budget. Keep every Appendix A item excluded. Do not add optional interface polish before the correctness and evidence gates pass. If required access/retry/recovery correctness still cannot fit, explicitly reallocate a bounded part of existing reserve or another optional feature with the team. Do not ship known privacy defects, silently reduce F8 evidence, or consume the documentation week to conceal an overrun.

Keep implementation increments independently reviewable; avoid editing shared DTOs, Order contracts and notification semantics simultaneously without coordination. Yong Zhe owns Chat work; proposed collaboration uses Yan Hwee's existing Order-contract allocation, Jagdeep's UI/review allocation and Kheng Yang's cloud-smoke allocation. These are suggestions consistent with the AWS plan, not newly assigned commitments.

**Gates:** first integrated browser demonstration by 28 October; complete selected feature path and evidence by 1 November; release freeze 4 November; internal submission by **10 November, 18:00 SGT**; official deadline **11 November, 10:00 SGT**. Sprint 4's 13 November end is later than the submission deadline and cannot be used as extra implementation time.

### 11.3 Definition of done

- F8 policy conflicts are explicitly resolved and reflected in tests.
- The integrated PR has passing required checks, with the listed privacy, concurrency, retry and browser recovery cases covered.
- History survives restart; no unrelated message can falsely acknowledge a send; repeated same-ID submissions create one message.
- The deployed and local fallback releases are identified; migrations, rollback and evidence are reproducible.
- This page is updated to mark shipped behavior and remaining proposals; human author review and AI usage bookkeeping are completed without claiming an AI draft is a team-approved decision.

## 12. Claude Code prompt — D4 specifications only

Copy the block below into Claude Code from the project workspace. It requests a **local specification draft**, not application implementation or automatic publication. The unresolved choices in section 3.3 remain decisions for the human author; this prompt does not pre-approve them.

```text
Work in AY2627S1-CS3219-P25/friend-on-campus. Produce implementation-ready Chat Service
specifications for D4 only. This is a documentation/specification task, not permission to
implement application changes.

Primary design:
https://github.com/AY2627S1-CS3219-P25/friend-on-campus/wiki/Chat-Service-Design-and-Reliability-Plan

1. Inspect before specifying
Read AGENTS.md, CLAUDE.md, the design page's D4 main body, issue #56, PR #148 and its review
threads, current main, and the AWS Deployment and D4 Delivery Plan. Record the actual commit
SHAs and wiki revision you inspect. Compare the branch with current main; do not assume the
wiki's pinned snapshots are still current. Verify exact source paths and existing tests.
Never read or print .env files.

I explicitly request proposed D4 specifications. Keep author-review fields pending and
record source conflicts. This request does not approve every policy proposal in the wiki or
authorize changing repository AI-policy files.

2. Enforce the D4 boundary
Specify only: authoritative participant/lifecycle checks; transactional access checks;
stable message clientId and matching durable ACK; duplicate-safe retries and uncertain
outcomes; complete paginated history and reconnect recovery; correct read-only/error UI;
input/resource bounds; additive migrations; single-instance AWS integration; and acceptance
evidence.

Appendix A is reference only. Do not add its processed-event inbox, full event projection,
new Order event family, live state-broadcast frame, latest-page API, assignment-private
history, moderation tools, offline notifications, attachments, presence, read receipts or
multiple replicas. Do not require the full notification PR #184 to complete Chat. WebSocket
protocol v2 is separate from the deferred Order event v2 contract.

3. Handle unresolved decisions explicitly
Create a decision register for unassignment, administrator reads, new-courier access to
earlier history, terminal-history membership, concurrent-operation timing and resource
limits. For each, give the source conflict, proposed D4 default, affected
requirements/contracts/tests and approval status. Do not silently pick a conflicting policy
or label it approved. Draft independent sections now; mark dependent sections conditional
and batch only essential questions at the end. Do not invent FAILED or another Order
status/event absent from the authoritative contract.

4. Deliver one Markdown specification
Create Chat-Service-D4-Implementation-Specification.md in a local wiki checkout, ready for
review but not published. Preserve existing work. Do not recreate the deleted repository
docs/ hierarchy. Include:

- Evidence baseline and scope: current behavior versus proposed changes, exact dependencies
  and exclusions.
- F8 traceability: stable CHAT-D4 requirement IDs, invariants and Given/When/Then acceptance
  criteria mapped to issue #56.
- Access/state specification: role-by-status matrix; authoritative lookup on every history
  page/SEND; runtime validation, timeout/fail-closed behavior, monotonically applied Order
  versions, and the stated in-flight authorization boundary.
- Persistence specification: field types, nullability, constraints/indexes, ownership,
  legacy-row handling, concurrent creation and precise transaction/pseudocode ordering.
  Authorize access before returning an existing clientId; allow an authorized identical
  retry after closure; require writable state only for a new insert. No network calls while
  holding the Chat row lock. Chat locks do not make Order and Chat commits atomic.
- REST/WebSocket contracts: complete request/response examples; runtime validation; HTTP
  statuses and socket error/close semantics; ACK versus peer delivery; clientId scope,
  normalization and mismatch behavior; history high-water mark/cursors; protocol
  compatibility and old-tab refresh procedure. Resolve omitted details rather than merely
  listing field names.
- Frontend specification: pending/sent/rejected/uncertain states; preserve drafts; correlate
  ACK/ERROR; reconnect/focus/timer recovery; REST coverage cursor separate from largest live
  sequence; pagination cancellation; logout/account-switch isolation; stale-response
  handling and access revocation.
- Operational specification: D4 consumer remains advisory for permissions;
  input/rate/backpressure bounds; safe logs/metrics; health/readiness, shutdown and
  dependency failures. Preserve main's CDC setup and existing service boundaries.
- Migration/release specification: additive schema changes, existing-volume bootstrap,
  coordinated backend/frontend cutover, single Chat instance, AWS routing/heartbeat checks,
  backup/restore and safe rollback. Describe procedures; do not execute them.
- Verification matrix: unit, real PostgreSQL concurrency, broker, browser and cloud cases.
  Include stale acceptance replay, unassignment, closure races, identical concurrent
  retries, conflicting IDs, crash after commit before ACK, unrelated MESSAGE during a
  pending send, 250-message recovery and invalid cursors. Give setup, expected observations,
  existing test locations, proposed additions and evidence fields. Never claim planned tests
  have passed.
- File-impact table and small implementation increments: actual paths/symbols, required
  changes, dependencies and acceptance gates. Use the existing planning target of about 10
  build hours plus up to 4 verification hours; flag overruns and preserve other
  deliverables. Do not expand scope to fill the calendar.

Use compact Mermaid diagrams for permission flow, transaction/ACK behavior and reconnect
recovery where they clarify the contracts. Keep names and semantics consistent with tables
and examples. Include a failure matrix and a short list of unresolved release blockers.

5. Validate and stop at specifications
Check every F8 criterion, source link, cross-reference, example and diagram. Label inherited
proposals, new clarifications, confirmed code facts and decisions awaiting human review.
Maintain the required consolidated disclosure and ai/usage-log.md bookkeeping without
claiming human sign-off.

Do not edit application code, schemas, migration scripts, infrastructure or CI; install
dependencies; run migrations; commit, push, merge, create PRs/issues or publish wiki
changes. Specification examples and a file-impact plan are allowed. Finish with the local
Markdown path, the D4 scope summary, essential policy questions and verification
limitations. Stop before implementation.
```

## 13. Source index and review bookkeeping

**Repository sources** — immutable references describe the reviewed implementation, not necessarily the latest branch:

- **S1:** [Chat conversation service](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/services/chat-service/src/conversations/service.ts), [store](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/services/chat-service/src/conversations/store.ts), [events](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/services/chat-service/src/conversations/events.ts).
- **S2:** [Prisma schema](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/services/chat-service/prisma/schema.prisma), [Chat routes](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/services/chat-service/src/chat/routes.ts).
- **S3:** [Shared Chat DTOs](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/packages/common-dtos/src/index.ts).
- **S4:** [Socket hub](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/services/chat-service/src/ws/hub.ts), [entry point](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/services/chat-service/src/index.ts), [Order client](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/services/chat-service/src/clients/order.client.ts).
- **S5:** [useChat](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/apps/student-app/src/chat/useChat.ts), [ChatPanel](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/apps/student-app/src/chat/ChatPanel.tsx).
- **S6:** [Order DTO on reviewed main](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/52d791e4eea28ce7d817f025ef096f8d96bda467/packages/common-dtos/src/index.ts); [Order Service wiki](Order-Service), [Services](Services), [Authentication and Roles](Authentication-and-Roles).
- **S8:** [Chat branch Compose](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/docker-compose.yml), [database bootstrap](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/docker/postgres-init/01-init-databases.sql), [broker definitions](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/docker/rabbitmq/definitions.json).
- **S9:** [PR description and checks](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148), [F8 acceptance criteria](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/56), [Testing and Evidence](Testing-and-Evidence).
- **R1–R7:** The seven individual review discussions linked in section 11.1; the [23 October review](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148#pullrequestreview-5625378549) contains the replay and transaction findings.

**Primary technical references** — checked 24 October 2026:

- **T1:** [PostgreSQL 16: explicit locking](https://www.postgresql.org/docs/16/explicit-locking.html).
- **T2:** [RabbitMQ 3.13: consumer acknowledgements and publisher confirms](https://www.rabbitmq.com/docs/3.13/confirms).
- **T3:** [`ws` API: payload limits and buffered output](https://github.com/websockets/ws/blob/master/doc/ws.md).
- **T4:** [AWS ALB listeners: WebSockets](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html).
- **T5:** [AWS ALB connection idle timeout](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html).
- **T6:** [Official PostgreSQL container: initialization scripts](https://hub.docker.com/_/postgres).

**Original AI usage record:** 24 October 2026; Codex (GPT-6); requester Reallyeasy1; wiki branch `master`. Prompt: inspect the Chat PR and wiki, create a detailed wiki design and recommend improvements; retry access. Scope: source inspection, proposed policies/contracts, seven diagrams, test matrix and capacity-bounded plan. Changed wiki pages: this page, Home and sidebar. No application code or deployment was changed. Human review is pending. The corresponding repository `ai/usage-log.md` entry is prepared locally for inclusion with the implementation work; this wiki record preserves disclosure with the published artifact.

**D4 refactor record:** 24 October 2026; Codex (GPT-6); requested by Reallyeasy1. Main-body requirements and six diagrams now cover D4; future projection, scaling, notification and interface options are in Appendix A with its own diagram. Added section 12 as a copyable specification-only Claude Code prompt. Only this wiki page and local AI usage bookkeeping were edited; prior Home/sidebar links still point to this page. No policy approval, application implementation or test execution is claimed.

## Appendix A — Post-D4 options, not release requirements

**Do not include this appendix in the D4 implementation specification, estimate, migration set or acceptance gate.** It preserves future design work without making it a dependency of reliable D4 chat. Any item here requires a separate scoped decision after D4.

| Deferred option | Why it stays outside D4 |
|---|---|
| Full versioned event projection and processed-event inbox | Adds event-contract, schema, replay and reconciliation work; request-time Order checks cover the D4 access path |
| Live conversation-state frame and latest-page/backward history API | Additional client/server protocols; D4 uses existing Tasks updates and forward REST recovery |
| Assignment-private history or administrator moderation tools | Changes privacy policy, visibility rules and tests; the D4 proposal's explicit policy register remains authoritative |
| Offline notification events or push campaigns | Adds notification ownership, delivery and privacy work |
| Multiple replicas or a shared socket fan-out layer | Adds distributed routing and shared controls; D4 deploys one Chat instance |
| Attachments, typing indicators, presence, read receipts, search, editing/deletion or group chat | New product behavior beyond the F8 text-chat completion scope |

### A.1 Versioned event projection

This section is a **later enhancement**, not a prerequisite for the request-time authorization baseline. Its purpose is efficient background state, better live status updates and a path to reduced lookup traffic once the consistency policy is agreed.

Reuse the version-2 Order envelope proposed in #184: `eventId`, `schemaVersion`, `producer`, `orderId`, `orderVersion`, `status`, `previousStatus`, participant fields and `order.unassigned` with `priorCourierId`. Coordinate the common contract with the Order owner; do not introduce a second competing Chat-specific lifecycle event family. [S7]

```mermaid
flowchart TB
    Event["Order event"] --> Validate{"Supported and valid?"}
    Validate -->|"No"| Quarantine["Dead-letter + diagnostic"]
    Validate -->|"Yes"| Lock["Lock projection row"]
    Lock --> Duplicate{"Known event ID?"}
    Duplicate -->|"Same payload"| Ack["ACK after durable outcome"]
    Duplicate -->|"Different payload"| Quarantine
    Duplicate -->|"New ID"| Compare{"Newer Order version?"}
    Compare -->|"Older / equal consistent"| Record["Record receipt; no state regression"]
    Compare -->|"Newer"| Apply["Apply full state + receipt atomically"]
    Record --> Ack
    Apply --> Ack
    classDef normal fill:#eff6ff,stroke:#2563eb,color:#172554
    classDef store fill:#f5f3ff,stroke:#7c3aed,color:#3b0764
    classDef warning fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    class Event,Validate,Duplicate,Compare,Ack normal
    class Lock,Record,Apply store
    class Quarantine warning
```

*Figure A1 — Post-D4 monotonic event projection.* A processed-event record and projection mutation commit together before consumer acknowledgement. A duplicate event cannot restore a former courier.

Detailed rules:

- Add an inbox/processed-event table with unique `(producer, eventId)` and a stable payload fingerprint. A repeated ID with different content is quarantined; a matching replay is harmless.
- Apply only newer versions to authorization state. Equal-version conflicting state is quarantined rather than treated as an ordinary replay. A verified REST snapshot and an event use the same monotonic update rules.
- Create a minimal state row even if a terminal or unassignment event arrives before acceptance. This preserves a higher-version closed/unassigned state so a delayed acceptance cannot reopen access. A state row alone does not imply that a student should see a conversation.
- Version gaps are safe only if the event supplies the complete state required for access. Otherwise mark the row unverified and reconcile through a suitably authenticated Order API. Do not assume every version emits a Chat-consumed event.
- Legacy version-1 events can invalidate state but cannot overwrite versioned membership. Timestamps are not a replacement for an Order version.
- On unassignment, clear current courier membership and prevent future content pushes to that user. A previously connected socket is not a permanent authorization grant.
- ACK after the database transaction commits. Broker redelivery remains possible; a publisher confirmation is not proof that the consumer completed its database work. Preserve retries and a diagnostic dead-letter path. [T2]

Do not remove mandatory request-time authorization just because this projection exists. That would change the access-staleness guarantee and needs a separate decision and tests. Broker recovery time is not a finite security revocation bound during an outage.

### A.2 Live-state and history interface options

A future `CONVERSATION_UPDATED` socket frame could accelerate lifecycle updates, but it cannot replace server authorization or recovery after missed delivery. Latest-page loading and backward scrolling may improve long-thread usability; they require explicit cursor and merge semantics beyond D4's complete forward pagination.

### A.3 Multiple Chat instances

The current in-memory user-to-socket map supports one Chat process. A shared consumer queue distributes events; it does not broadcast them to every instance. Later scaling needs cross-instance socket fan-out and shared rate-limit policy while PostgreSQL remains the source for recovery. Redis or another fan-out layer is deferred, not a D4 dependency.

### A.4 Offline notifications

If offline Chat notification events are added later, publish them through an outbox committed with the message. Define recipient eligibility, idempotency, coalescing and message-content minimization before introducing a publisher or another notification channel. D4 does not require a Chat outbox or a fourth Debezium publisher.

### A.5 Policy extensions and sources

Assignment-private history would require assignment segments or additional visibility rules, a migration and revised recovery cursors/tests. A moderation interface requires an explicitly approved exception to F8.1.2 and audited read access. Neither extension is implied by the D4 proposal.

- **S7:** [Proposed v2 Order events in #184](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/1f5fc35df5be12a0c91b28e646be95b49402595a/packages/common-dtos/src/index.ts). This PR was still open at review time.
