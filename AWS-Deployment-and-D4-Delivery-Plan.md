<!--
AI Assistance Disclosure:
Tool: Codex, 2026-10-22
Original scope: Repository/wiki review and broad AWS deployment proposal.
Revision scope: Reduced D4 deployment design, feature scope, workload estimates, dependency gates and submission plan for a 2–3 week window.
Illustration revision: Expanded AWS topology, container, event, release and recovery explanations with official AWS icons; preserved the D4 scope, owners and delivery gates.
Publication scope: Published the existing revised document to the GitHub Wiki at Reallyeasy1's request, with page navigation and an explicit proposal status. No implementation or human review is claimed.
Author review: Pending. Estimates and recommendations require team validation. This document does not claim implementation, test results or team availability.
-->

# Friend on Campus — AWS Design and D4 Delivery Plan

**Revision:** 3 — illustrated AWS design; delivery within 2–3 weeks

**Planning date:** 22 October 2026

**Hard deadline:** 11 November 2026, 10:00 a.m. Singapore time

**Internal submission target:** 10 November, 6:00 p.m. Singapore time

**Status:** Proposal for team review. Scope, estimates and assignments require team validation; publication does not indicate implementation or acceptance.

**Related pages:** [[Deployment and Configuration]] · [[Architecture]] · [[Roadmap]] · [[Testing and Evidence]]

## Contents

- [Decision and deployment scope](#1-decision-reduce-deployment-complexity-and-protect-the-submission)
- [Starting point and deliverables](#2-verified-starting-point-and-delivery-obligations)
- [Scope and notification work](#3-scope-contract)
- [AWS deployment design](#4-d4-aws-deployment-design)
- [Nice-to-haves](#5-smallest-complete-version-of-each-nice-to-have)
- [Capacity and ownership](#6-capacity-and-ownership)
- [Execution plan and gates](#7-dated-execution-plan-and-gates)
- [Verification](#8-verification-reuse-evidence-preserve-the-actual-requirements)
- [Submission and demonstration](#9-submission-and-demonstration-preparation)
- [Cut rules and two-week version](#10-cut-rules-and-the-two-week-version)
- [After D4](#11-after-d4)
- [Sources and assumptions](#12-sources-and-assumptions)

## 1. Decision: reduce deployment complexity and protect the submission

The previous two-EC2-plus-RDS proposal is too broad for this window when the same five people must finish features, integration, tests, documentation, slides and the demonstration.

For D4, deploy **the existing container stack on one AWS EC2 instance**, with encrypted EBS for persistent state, an Application Load Balancer and ACM for HTTPS, ECR for release images, SSM for administration/deployment, and basic CloudWatch monitoring. Keep PostgreSQL, RabbitMQ and the three Debezium connectors in Compose. Keep one instance of each application service.

The delivery objective is **a correct, reproducible and demonstrable system with five integrated nice-to-haves**. It is not a highly available campus production platform. This revision supersedes the earlier AWS topology for D4; the larger architecture remains a later migration option.

There are **20 calendar days from 22 October through 10 November**, not three unrestricted development weeks. Finish feature integration by **1 November**, freeze the release candidate on **4 November**, and protect **5–10 November** for final evidence, fixes, slides, signatures, rehearsals and submission. Verify and reuse completed work.

| Earlier proposal | D4 decision | Work avoided |
|---|---|---|
| Two private EC2 hosts | One EC2 host containing the existing Compose services | Cross-host discovery, network migration and separate host operations |
| RDS migration | Keep PostgreSQL 16 in its container with durable storage | New replication permissions, slot migration and database cutover |
| Private hosts with NAT/endpoints | Public-subnet EC2 with outbound connectivity; inbound gateway restricted to ALB | NAT gateway and endpoint operation |
| New Assistants microservice | Isolated modules in existing Order and Credit services | Another service, image and deployment lifecycle |
| Full Terraform platform | Versioned provisioning/bootstrap scripts and resource inventory | Reusable modules and a second infrastructure pipeline |
| Permanent cloud staging | CI's isolated integration stack plus controlled releases to one cloud demo environment | A second always-on stack |
| Full notification redesign | Current alerts plus correctness/recovery fixes; one bounded improvement only if Chat is ready | Concurrent event/schema/UI migrations |
| ECS, Amazon MQ, Multi-AZ and autoscaling | Deferred beyond D4 | Stateful migration and distributed WebSocket routing |

This reduces physical deployment scope. Services still run as separate processes with existing APIs, database ownership and asynchronous contracts; colocating them does not merge them into one application process. The architecture lectures distinguish process boundaries from deployment arrangement. [L1–L2]

## 2. Verified starting point and delivery obligations

The repository was rechecked at main commit [`52d791e4eea28ce7d817f025ef096f8d96bda467`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/52d791e4eea28ce7d817f025ef096f8d96bda467). The original wiki review used `309a36156c5aee8a7d2a17c8b57addb638681930`; this illustration revision updates the subsequently published page from wiki commit `ade7fd1`. Main was rechecked at the same commit for this revision. Chat PR [#148](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148) was still open/unmerged at head `7622df52e8b219dbac32c3d3b64154e5d08e91e0`. These are review snapshots, not deployment evidence. [R1–R4]

Existing assets include five backend services, two built React frontends, NGINX, PostgreSQL with five service databases, RabbitMQ, three Debezium publishers, and substantial CI coverage. Admin functionality already exists. Chat has a branch to finish. No cloud deployment definitions were found on reviewed main. Open issues are not completion counts: some contain implemented work with missing evidence or remaining acceptance criteria.

The brief requires meaningful asynchronous behavior, containerization and a working demonstration; local deployment satisfies the must-have deployment requirement. Cloud delivery is one of your selected enhancements. Every member must contribute a meaningful N2H-sized implementation. Kubernetes, autoscaling and a trained ML model are not universal course requirements. [P1]

### Complete submission inventory

| Deliverable | Required result | Proposed owner / reviewer | Internal due |
|---|---|---|---|
| D3 check, if outstanding | Confirm actual appointment and reuse integrated demo/evidence | Yong Zhe / service owners | 23 Oct; do not infer completion from the calendar |
| Core product | User, Supplier, Order, Credit, current notifications and async flows work together | Each service owner / paired reviewer | 1 Nov integrated; 4 Nov frozen |
| Five selected N2Hs | Working paths, failure behavior and owner evidence | Section 5 allocation | 1 Nov |
| AWS release | HTTPS URL, identifiable images, protected configuration, recovery and deployment evidence | Kheng Yang / Jagdeep | 4 Nov |
| Verification evidence | Regression, authorization, concurrency, recovery and agreed NFR results | Owners produce; Yong Zhe indexes | 4 Nov first complete set |
| README/wiki/runbook | Setup, actual architecture, API examples, deployment/recovery and limitations | Jagdeep edits; owners supply facts | 5 Nov draft; 9 Nov final |
| Presentation | Approximately 15–20 slides covering system, choices, integration and contributions | Jagdeep assembles; everyone supplies their section | 5 Nov draft; 9 Nov final |
| Signed declaration | Printed/completed/scanned declaration as the **last slide** | Yong Zhe coordinates; all five sign | Collect by 6 Nov; verify 9 Nov |
| Demonstration | Synthetic accounts/data, coherent story, rehearsed handoffs and local fallback | Yong Zhe / all | Rehearsals 7 and 9 Nov |
| Final code and files | Submitted commit identified; `ProjectGroup25.pptx`; additional-files ZIP if needed | Yong Zhe submits; Jagdeep verifies | 10 Nov, 6 p.m. |
| Assessed demo slot | Confirm slot within 11–14 Nov; keep submitted release available | Yong Zhe / Kheng Yang | Confirm by 23 Oct; retain through actual slot |

The brief names the additional archive `ProjectGroup25-additionalfiles.zip`, submitted separately under **FoC Other Documents** when additional files are needed. Include run instructions and safe configuration templates; production AWS credentials and signing keys are not presentation materials. Keep required attribution and AI-use disclosures accurate. [P1, pp. 12–17]

**13 November is the repository's Sprint 4 planning end, not the submission deadline.** Do not schedule assessed implementation for 11–13 November. [R5]

## 3. Scope contract

### Required for this release

- Preserve core lifecycle, account/role checks, credit invariants, async recovery and local Compose.
- Finish the bounded N2H slices in Section 5, including UI integration and verification.
- Deliver the full stack on AWS if the cloud gates pass. Keep the same commit/images runnable locally.
- Provide a deployment script, rollback demonstration, restore rehearsal, basic centralized monitoring and useful errors.
- Produce the submission package and demo evidence alongside implementation.

### Explicitly deferred

RDS/Amazon MQ migration; multiple application replicas; ECS/EKS; autoscaling; Redis; service mesh; permanent staging; blue/green deployment; authentication replacement; a separate Assistants service; trained credit-estimation models; chat typing indicators, attachments, read receipts, translation and chat notifications; notification preferences, subscriptions, digests, reminders, email/push and advanced matching; a new analytics warehouse; an elaborate tracing stack.

Do not start one of these because another task finishes early. Use spare capacity for failing acceptance criteria, evidence and rehearsals.

### Notification redesign within this deadline

Your notification redesign remains useful, but implementing all of #179–182 alongside Chat is too much work for one owner in this plan. [R6]

| Work | D4 treatment |
|---|---|
| Current accepted/picked-up/delivered alerts | Preserve and regression-test |
| History independent of live socket; unread/reconnect behavior; stale delivery actions | Fix defects affecting the demo; share UI work with Jagdeep |
| Financial wording | Correct claims that order completion/cancellation means credits have already settled/refunded; Credit remains authoritative |
| One useful new outcome | Optional **unaccepted OPEN errand expiry alert to its requester**, using the existing event; at most four combined hours after Chat passes its gate |
| Multi-recipient storage, general inbox redesign and all cancellation/unassignment/saga outcomes | Defer as a coordinated follow-up; do not claim #179–181 complete |
| New settled/refunded receipt events | Defer; keep accurate ledger/status fallback, as #182 permits |

The optional expiry slice must distinguish genuine OPEN expiry from expiry before publication. If the event cannot support accurate wording within the timebox, defer it. The earlier notification document remains the longer-term design, not a second mandatory D4 project.

## 4. D4 AWS deployment design

**Read this as a proposed deployment, not a report of infrastructure already running.** The design still uses one EC2 host and the existing Compose stack. The additional diagrams explain that decision; they do not add new features to the 2–3 week plan.

Start with **4.1** for the AWS layout and **4.2** for the containers. Read **4.3** to follow a student-facing event, **4.5–4.6** to understand releases, and **4.7–4.8** for recovery. The configuration and evidence tables turn each drawing into implementation work.

### 4.1 The AWS layout: one public entry point, one application host

![AWS network diagram: HTTPS enters an Application Load Balancer spanning two public subnets, then reaches one EC2 host on port 8443. ACM supplies the public certificate and retained EBS holds application state.](https://github.com/user-attachments/assets/54356da9-6726-4262-bb0f-5669544834a1)

**Walk through the diagram:**

1. A student opens the team's domain. Its DNS record points to the **Application Load Balancer (ALB)**. The existing DNS provider is sufficient; Route 53 is optional.
2. The ALB accepts **HTTPS and secure WebSocket connections on port 443**. **AWS Certificate Manager (ACM)** supplies the browser-facing certificate.
3. The ALB forwards requests to NGINX on **EC2's private IP, port 8443, using HTTPS**. A security-group rule permits this connection only from the ALB.
4. NGINX routes requests to the correct frontend or backend container. The application services and stateful containers all run on that one EC2 host.
5. A separate encrypted **Elastic Block Store (EBS)** volume keeps the database, broker and CDC state when containers are replaced.

An **Availability Zone (AZ)** is an isolated location within an AWS Region. An ALB requires subnets in at least two AZs, which explains the two subnet boxes. The application still has **one host failure domain**: there is no second EC2 instance or standby database in AZ B. The EBS box shows its attachment and AZ relationship, not a public network endpoint. [W8, W9]

EC2 is deliberately in a **public subnet**, with a public IPv4 address for outbound access through an Internet Gateway. The inbound rules below prevent students from bypassing the ALB. This avoids introducing NAT gateways or private endpoints during D4. It supports planned maintenance and recovery, not zero-downtime operation.

| Name / symbol in the drawings | Plain-language purpose | D4 responsibility |
|---|---|---|
| EC2 | The virtual machine running Docker Compose | Team maintains Linux, Docker, application processes and capacity |
| ALB + ACM | Public HTTPS entry point and certificate | AWS runs the services; team configures domain validation, listeners, targets and rules |
| VPC + subnets + security groups | Network boundaries and permitted connections | Team records routes and allowed traffic |
| EBS + snapshots | Persistent disk and recoverable checkpoints | Team chooses mounts, backup timing, retention and restore procedure |
| Elastic Container Registry (ECR) | Stores tested container images | Team publishes and retains the exact release digests |
| Systems Manager (SSM) | Administration and deployment without inbound SSH | Team configures SSM Agent, permissions and release commands |
| Parameter Store | Stores protected configuration values | Team supplies, versions and restricts access to secrets |
| Identity and Access Management (IAM) | Controls which AWS actions an identity may perform | Separate permissions for GitHub deployment and the EC2 host |
| CloudWatch | Central logs, metrics and alarms | Team installs/configures collection and chooses useful signals |
| Bedrock | Model invocation for the optional natural-language draft path | Order Service calls one approved model; manual creation remains usable |

The illustrations use [official AWS architecture icons](https://aws.amazon.com/architecture/icons/). Icons identify AWS services; plain boxes identify project components. Each arrow is labelled: request traffic, deployment commands, events and storage mounts are different relationships. [W10]

### 4.2 Inside EC2: reuse the existing service boundaries

![EC2 runtime diagram: NGINX routes to two built frontends and backend containers; PostgreSQL, three Debezium publishers and RabbitMQ share retained storage; only Order calls Bedrock.](https://github.com/user-attachments/assets/c9faa0f5-52a2-4a8f-a93b-01497f1cd997)

NGINX is the **only container with a published host port** in the proposed production configuration. The frontends are built static applications, not development servers. User, Supplier, Order, Credit and Notification remain separate backend processes. Add Chat only after its integration gate passes.

One PostgreSQL engine hosts separate service-owned databases and credentials; add `chat_db` when Chat is integrated. Colocation does not permit one service to read another service's tables. RabbitMQ remains one broker. Its queue settings do not create a second broker or protect against host loss.

There are **three Debezium publishers: User, Order and Credit**. Each reads its database's write-ahead log (WAL) and publishes committed outbox events. Preserve these connectors, their offsets and the PostgreSQL replication slots. Do not add a polling publisher or a fourth Chat connector as part of this deployment. [R1–R3]

| Request path | Destination | Deployment detail |
|---|---|---|
| `/` | Student frontend | Built assets, same public origin as the API |
| `/admin/` | Admin frontend | Backend authorization remains mandatory |
| `/images/` | Packaged supplier images | Include in the gateway release artifact |
| `/api/auth/`, `/api/users` | User Service | Verify login, cookies, refresh and logout through HTTPS |
| `/api/suppliers`, `/api/orders`, `/api/credits` | Respective service | Preserve the gateway's denial of public `/api/credits/escrow` access |
| `/api/notifications` | Notification Service | Persisted history remains available after reconnect |
| `/ws/` on reviewed main | Notification Service | Preserve upgrade headers and test heartbeat/reconnect |
| Chat HTTP and socket routes | Chat Service, when integrated | Agree explicit paths; place any more-specific Chat socket route before the existing generic `/ws/` rule |
| Minimal `/healthz` | NGINX | Proposed ALB target probe; expose no internal diagnostics |

This table distinguishes current routes from proposed production changes. Reviewed main still listens on HTTP port 80 and publishes several development ports. **HTTPS 8443 and the production-only port layout must be implemented and verified.** [R1, R10]

Bedrock is an AWS service outside EC2. Order calls it over HTTPS for a draft; the browser receives the draft, not AWS credentials. Credit estimation remains a module in Credit Service. Neither enhancement needs another microservice. See Section 5 for their bounded definitions of done.

### 4.3 Follow an event: an accepted errand becomes a notification

The sequence below is the delivery contract to preserve and verify during migration. It groups Order with its database to keep the drawing readable; **CDC reads PostgreSQL's WAL, not an HTTP endpoint on Order**. Browser HTTP and WebSocket connections pass through the ALB and NGINX, omitted here so the event order is clear.

```mermaid
sequenceDiagram
    participant C as Courier
    participant O as Order + DB
    participant E as CDC + RabbitMQ
    participant N as Notification
    participant R as Requester
    C->>O: Accept errand via HTTPS
    O->>O: Commit state and outbox together
    O-->>C: Acceptance response
    E->>O: Read committed outbox through WAL
    E->>N: Deliver event, possibly more than once
    N->>N: Deduplicate and persist notification
    N-->>E: Acknowledge durable processing
    opt Requester is connected
        N-->>R: Best-effort WebSocket update
    end
    R->>N: Fetch history after reconnect
    N-->>R: Persisted notifications
```

The acceptance response does not wait for the requester to be online. A disconnected socket must not erase the notification. A replayed event must not create a second visible item. Acknowledgement and live delivery must be arranged so that a lost WebSocket update can be recovered from history. Check the actual consumer and transaction boundaries against this contract; the drawing is not evidence that all edge cases already pass.

The same cloud infrastructure carries existing order/credit events. **An order event is not proof that credits have settled or been refunded**; use Credit's authoritative state and the wording rules in Section 3. Full notification preferences, matching and receipt events remain deferred.

### 4.4 Network and HTTPS configuration

| Source → destination | Port / protocol | Required rule |
|---|---|---|
| Browser → ALB | TCP 443 / HTTPS, WSS | Public listener; optional port 80 only redirects to HTTPS |
| ALB security group → EC2 security group | TCP 8443 / HTTPS | Only application ingress on the host; ALB targets the private IP |
| EC2 → AWS service endpoints | TCP 443 / HTTPS | SSM, ECR, ECR's S3 image layers, Parameter Store, CloudWatch and approved Bedrock calls |
| EC2 → required host services | DNS, time sync and approved package sources | Document bootstrap/OS requirements; do not accidentally block them with an incomplete egress rule |
| Administrator → SSM → EC2 Agent | Outbound agent connection | No inbound SSH rule; no shared SSH key |
| Container → container | Existing Docker service ports | Internal networks only; no host publication of PostgreSQL, AMQP, broker management or backend ports |

Security groups are stateful: reply traffic for permitted connections does not need a second public inbound rule. For this short deployment, ordinary outbound HTTPS plus documented host-service access is sufficient; domain-filtering infrastructure is outside scope. [W1, W11, W14]

**Two TLS connections:** the browser-facing certificate is attached to the ALB in its Region. NGINX needs its own server certificate and protected key for the ALB-to-host connection; attaching ACM to the ALB does not configure NGINX. ALB supports HTTPS targets without validating the target certificate. This provides encrypted transport with security-group-based isolation, not mutual TLS or target-certificate identity verification. Record certificate expiry and renewal responsibilities. [W3, W15]

**Health and maintenance are separate:** the ALB probe should check a minimal gateway endpoint. Probe service readiness privately and exercise dependencies in the release smoke test. Remove or protect the current detailed `/api/health/...` routes; hide an unsecured admin health panel until its authorization is fixed. An ALB can **fail open when all targets are unhealthy**, so failing a probe is not a maintenance mechanism. Use an explicit ALB fixed `503` maintenance response, with a tested operator-only validation route, before quiescing the system. [R10, W12]

Start with a **120-second ALB idle timeout** and roughly **30-second WebSocket heartbeat**, align NGINX timeouts, and test disconnect/reconnect through the real domain. These are proposed settings, not measured guarantees. Keep one Notification and one Chat process; sticky sessions alone would not supply cross-instance message routing. [W4]

### 4.5 Configuration and permissions: who can do what?

| Identity | Minimum intended access | Boundary to preserve |
|---|---|---|
| GitHub release role | Publish to project ECR repositories; invoke the chosen deployment command on the designated EC2 instance; inspect its result | OIDC trust restricted to this repository and approved ref/environment, with the expected audience; no permanent AWS keys |
| EC2 instance role | Pull project images; read required parameters; decrypt only where needed; report logs/metrics; participate in SSM | Host-wide permission boundary, not separate per-container IAM roles |
| Checkpoint/recovery operator | Snapshot the designated data volume, inspect completion and perform the documented restore/cutover | Separate provisioning/recovery authority from routine image publication; record destructive cleanup decisions |
| Application DB users | Own service database and necessary privileges | No shared application superuser or cross-service table reads |

GitHub's OIDC token supplies temporary AWS credentials after its trust policy matches. Pin the deployment to an approved commit/environment and retain the existing CI gates. Use SSM for administration. Require IMDSv2 and verify that the intended server-side AWS SDK can obtain the instance role from its container; do not solve access problems by inserting access keys into frontend configuration. [W2, W6]

Choose **Parameter Store SecureString** for this proposal, or reuse Secrets Manager if already established; do not maintain both. Names such as `/foc/d4/order/database-url` are illustrative references, never values. Inject credentials consistently into services, RabbitMQ definitions and CDC configuration. Record parameter versions needed for recovery without putting their values in the release manifest.

Fetch configuration into restricted, untracked host files and mount/inject only what each component needs. Never publish secrets as `VITE_*` variables, bake them into images, or print the rendered secret-bearing configuration in CI logs. Remove default/test credentials and **automatic account/password/role resets from normal startup**; `SEED_SAMPLE_ORDERS=false` alone does not remove other seeding behavior.

### 4.6 A release from GitHub to EC2

![Release diagram: GitHub Actions obtains an OIDC role, publishes tested ECR images and invokes Systems Manager. EC2 pulls exact digests, reads configuration and sends telemetry to CloudWatch.](https://github.com/user-attachments/assets/9ad8ea75-9162-47d1-b9a3-e6e5bb449ddd)

The numbers show a logical workflow, not separate machines. GitHub uses the assumed IAM role to call AWS; IAM does not itself run the deployment. The SSM connection represents command delivery through the agent's outbound connection, not an inbound port. Configuration is loaded **before** migrations and container startup; the numbered side connections identify responsibilities rather than prescribing that ordering.

**Build once, promote deliberately:** after required CI checks pass for the selected commit, publish images to ECR and produce a release manifest. Store that manifest as a versioned CI/release artifact and retain an operator-accessible copy. It should identify the source commit, every image digest, Compose/gateway configuration revision, migration version and configuration references. Use the same release artifacts locally and in AWS; do not rebuild on EC2 or deploy the latest branch tip accidentally.

| Release step | What the script/operator does | Stop condition |
|---|---|---|
| 1. Prepare | Acquire deployment lock; verify mount, free space, SSM connectivity and selected manifest; fetch config and pre-pull images | Missing volume, inaccessible image/config or overlapping deployment |
| 2. Checkpoint | Record previous manifest; enter explicit maintenance; quiesce and snapshot the stateful system as in 4.7 | Cannot establish a usable recovery point |
| 3. Migrate | Restart only required infrastructure; keep application writers stopped; run each required migration once | Migration failure or incompatible rollback plan |
| 4. Replace | Start the selected containers by digest; wait for private readiness; reload NGINX so replaced upstream IPs resolve correctly | Unhealthy dependency, startup loop or gateway error |
| 5. Verify | Through the restricted validation route, test public-domain HTTPS, login, a core journey, notifications and integrated Chat | External smoke test or authorization failure |
| 6. Reopen | Remove maintenance rule; record manifest, checkpoint, test result and operator | Keep maintenance active until the chosen release is verified |

Use additive, backward-compatible migrations. A failed compatible release rolls back **images and configuration while keeping current data**. If the schema prevents rollback, keep maintenance active and use the reviewed repair/recovery procedure. Never automatically restore old financial state, reverse migrations blindly, or run `docker compose down -v` in the cloud release script.

Manual promotion is enough for D4; automatic deployment on every merge would interrupt integration and rehearsals. Verify the gateway restart defect and bounded error behavior tracked in #173 and #169. Check supported base images and CI/runtime alignment early; avoid major runtime, database or broker upgrades after freeze. [R7]

**Proposed implementation files — these are not present merely because this page names them:**

| File / artifact | Smallest useful content |
|---|---|
| `docker-compose.prod.yml` | Digest-based images, restart/health behavior, explicit retained mounts, only gateway host port; validate the final merged configuration |
| `gateway/nginx.prod.conf` | HTTPS listener, routes, socket upgrades, bounded timeouts, minimal health and maintenance behavior |
| `scripts/deploy.sh` | Release lock, checkpoint, one-time migration orchestration, replacement, verification and compatible rollback |
| Backup/restore scripts + runbook | Coordinated checkpoint and rehearsed recovery with recorded IDs |
| `.github/workflows/deploy.yml` | Controlled promotion using repository-scoped OIDC and SSM |
| `infra/README.md` + bootstrap scripts | Reproducible resource configuration, identifiers, volume mount guard, IAM/configuration setup and cleanup date |

Production Compose must not accidentally inherit the development `ports` entries: an empty override list is not proof they disappeared. Inspect the rendered configuration without exposing secrets. Reuse a working small Terraform stack if one exists; learning an infrastructure framework is not a new D4 gate.

### 4.7 Persistent data, checkpoints and recovery

![Backup and recovery diagram: quiesce the complete data volume, create an EBS snapshot, restore it in the target Availability Zone and rebuild EC2 using the matching release manifest.](https://github.com/user-attachments/assets/486a5075-ffcb-4280-abae-f1fa3f1459a6)

| State | Location / handling | Why it matters |
|---|---|---|
| PostgreSQL data and replication slots | Dedicated directory on encrypted EBS | Orders, balances, escrow, notifications and integrated Chat history must survive container replacement |
| RabbitMQ data and identity | Separate EBS directory; preserve configured broker identity | Keep durable queue state with the matching database checkpoint |
| User, Order and Credit CDC offsets | Three separate EBS directories | Resume the correct positions; retain connector configuration with the release |
| Images and application configuration | ECR + versioned release artifact; secrets referenced separately | Rebuild the host without treating its root disk as the only copy |
| Logs | Bounded local buffers and CloudWatch retention | Do not fill the data volume or treat logs as the business-data backup |

Start sizing at **4 vCPU / 16 GiB RAM and a separate 100 GiB encrypted EBS data volume**, then measure with the integrated stack. These are budgeting assumptions. Mount by the expected volume/filesystem identity and fail startup if the mount is absent. Configure the data volume to survive instance termination; verify this setting rather than relying on the root volume's defaults.

**Take one coherent checkpoint:** block new ingress, stop application writers/background jobs and consumers, stop all CDC publishers, then cleanly stop the broker and PostgreSQL. Flush/unmount the data filesystem as appropriate and request its snapshot. Writes can resume after the snapshot reaches the documented safe point, but the backup is not declared usable until AWS reports successful completion. Record snapshot ID, timestamp, release manifest and configuration references together. [W5]

Take checkpoints **before releases and daily while the environment is active**. Use a small documented retention policy, for example seven daily checkpoints plus the last three release checkpoints, removing duplicates. Verify successful completion and retain only known usable recovery records. A snapshot existing in the console is not a restore rehearsal.

**Rehearse recovery before 4 November:**

1. Isolate the old deployment so only one set of writers/consumers can run. Record the outage and intended recovery point.
2. Create a volume from the selected complete snapshot in the replacement instance's AZ; EBS volumes attach to instances in the same AZ. A snapshot permits restoring a new volume in another AZ if needed. [W9]
3. Attach/mount the restored volume and install the matching release, connector configuration and secret versions. Keep it out of the public target group while validating.
4. Start dependencies and services in the documented order. Check balances/escrow invariants, order state, notification and Chat history, duplicate handling and CDC continuation. Account for timers processing orders that expired during the outage.
5. Register the verified replacement target and reopen ingress. Retain the old environment isolated until the recovery result is accepted.

**Targets to prove:** recovery within **two hours**, and at most **24 hours of lost changes** when a daily checkpoint has succeeded. These describe recovery time (RTO) and recovery point (RPO), respectively; they are not guarantees or a relaxation of the repository's existing NFRs. Record actual rehearsal results. Restoring a checkpoint discards changes after that point, so it is a deliberate recovery decision, not an automatic deployment rollback.

Keep local and cloud demo data independent. Never restore only an old database beside newer RabbitMQ data or CDC offsets.

### 4.8 When something fails: restart, roll back or restore?

```mermaid
flowchart TB
    Alert["Alert or failed smoke test"] --> Triage{"What failed?"}
    Triage -->|"One process; data healthy"| Restart["Inspect logs and restart affected container"]
    Triage -->|"New release; schema compatible"| Rollback["Restore previous image/config manifest"]
    Triage -->|"Host or data failure"| Isolate["Maintenance and isolate old writers"]
    Isolate --> Disk{"Retained volume healthy?"}
    Disk -->|"Yes"| Reattach["Rebuild host and reattach volume"]
    Disk -->|"No"| Restore["Restore coherent checkpoint"]
    Restart --> Verify["Check readiness and critical journeys"]
    Rollback --> Verify
    Reattach --> Verify
    Restore --> Verify
    Verify --> Outcome["Reopen only after checks pass"]
```

An incompatible migration or uncertain data integrity goes to maintenance and investigation. Do not force it into the convenient image-rollback branch. If checks still fail, keep ingress in maintenance and preserve evidence.

| Failure | User-visible behavior | First operational response |
|---|---|---|
| One API container fails | Bounded error/unavailable state for affected action | Inspect logs/readiness; restart only the affected component; check NGINX resolution |
| RabbitMQ or CDC pauses | Event-driven outcomes/alerts can be delayed | Inspect broker/connectors, lag and disk; resume existing outbox path; never fake settlement success |
| Notification/Chat socket disconnects | Live updates stop temporarily | Reconnect and fetch persisted history; confirm authorization again where required |
| Bedrock times out | Draft assistant unavailable | Keep manual errand creation usable; log bounded metadata |
| EC2 host fails | Whole application unavailable | Explicit maintenance response; rebuild with retained data or restore checkpoint |
| Storage is filling | Risk to DB, broker and CDC | Inspect logs, queues and replication-slot/WAL retention; do not delete business data to clear space |

### 4.9 Monitoring that earns its place in the time budget

CloudWatch does not automatically collect guest memory, disk usage or application logs merely because the application runs on EC2. Configure the **CloudWatch Agent** for host memory/disk metrics and bounded log collection. Choose and document one log-delivery path; verify a real application entry reaches its log group. [W13]

| Signal | What it answers | Minimum evidence |
|---|---|---|
| ALB target health, 5xx and latency | Can requests reach the gateway, and are they failing or slowing down? | Induced failure visible in the dashboard/alarm |
| EC2 CPU, memory and data/root disk usage | Can the single host hold the integrated stack? | Measurements during the representative demo/load scenario |
| Container readiness and restart count | Which dependency is unhealthy? | Named failing component and useful log entry |
| Queue backlog, retries/DLQ and oldest relevant event | Are consumers keeping up or repeatedly failing? | Broker/consumer check in runbook; pause/resume evidence |
| CDC status, replication-slot lag and WAL growth | Are committed events progressing without exhausting disk? | Connector and PostgreSQL checks; catch-up after interruption |
| Snapshot completion and restore result | Is there a usable recovery point? | Recovery record plus timed rehearsal |

Outbox `PENDING` counts are **not** a valid delivery-lag metric for this repository's CDC path. Compare known event timestamps/consumer progress and inspect the connector and broker instead. Do not add a new exporter platform merely to automate every runbook check.

Use structured request/event IDs so one failure can be followed across services. Log operation, duration, result and correlation ID; exclude passwords, tokens, private chat text and full model prompts. Retain logs for a bounded period such as **7–14 days**. Start with disk warnings around **80%** and a critical threshold around **90%**, then adjust using observed growth and the time needed to respond. These are proposed alert settings, not performance acceptance criteria.

### 4.10 Build order, evidence and cost boundary

The extra detail above describes the **same cloud work allocation** in Sections 6–7. Use dependency gates to stop an expanding infrastructure task from consuming feature, slide or rehearsal time.

| Order | Smallest finished slice | Evidence / gate |
|---|---|---|
| 23 Oct | AWS/account/model access, domain ownership and budget checked | Resolve blockers before building more infrastructure |
| By 25 Oct | One host, retained storage, SSM access, closed direct ports and working public HTTPS | Login/core path through actual ALB domain; initial cloud gate |
| By 1 Nov | Integrated feature images, controlled promotion, useful errors and basic telemetry | Same release manifest identifies the tested environment |
| By 4 Nov | Restart, failed-release rollback and isolated restore rehearsed | Record actual timings/results; freeze release candidate |
| 5–10 Nov | Maintain the frozen environment and finish evidence/rehearsals | No platform expansion; retain tested local fallback |

Before calling the cloud enhancement complete, show: **HTTPS login and a core journey; blocked direct access; persisted state after replacement; recovered notifications/Chat after reconnect; deployment and rollback by manifest; and a verified restore with telemetry.** Reuse these artifacts in Section 8 instead of inventing another test suite. The two-week cut rules in Section 10 still apply.

Cost **EC2, ALB, EBS/snapshots, public IPv4, ECR, CloudWatch, protected configuration and model usage** in Singapore using the [AWS Pricing Calculator](https://calculator.aws/). No price or free-tier eligibility is assumed. This plan has no RDS, Amazon MQ, NAT gateway or permanent second environment; a temporary restore rehearsal still incurs usage.

Agree the ceiling by 23 October, configure budget alerts, limit log/image/snapshot retention and model usage, and record a cleanup date **after the actual demo slot**. Alerts do not cap spending. Stopping EC2 alone does not remove the ALB, retained volumes or snapshots: inventory and remove resources deliberately after preserving submission evidence.

**Editable illustrations:** [Download PNGs, SVGs and the diagram generator](https://github.com/user-attachments/files/33828572/Friend-on-Campus-AWS-Diagram-Sources.zip). The bundle includes source attribution and rendering instructions. Update these proposal diagrams to match the deployed system before the assessed demonstration.


## 5. Smallest complete version of each nice-to-have

The owners follow the supplied allocation. These estimates concern **remaining work**, assuming existing services and the Chat branch can be reused. They include implementation-specific checks; shared regression and submission preparation have separate capacity below. [P2, R3, R8]

| Owner | D4 feature boundary | Definition of done | Do not add |
|---|---|---|---|
| Jagdeep (`jagdeepsh`) | Finish existing admin/Supplier workflows and backend permission checks | Demonstrate live/past orders and a useful authorized admin operation; denied student access; loading/error/empty states; evidence of own implementation | New reporting service, advanced analytics or a full dispute platform |
| Yong Zhe (`Reallyeasy1`) | Finish Chat PR #148; text conversation for accepted errands | Authorized participants exchange text with username/time; ordered persisted history survives reconnect; terminal-state sends rejected; membership and reassignment behavior tested | Presence, typing, attachments, translation or chat notifications |
| Yan Hwee (`yanhwee`) | Natural-language draft in the existing Order creation flow | Extract identifiable item/pickup details; flag missing/ambiguous fields; allow edits; explicit confirmation; ordinary validation/reservation; model timeout returns usable manual flow | Voice, autonomous order placement, RAG or supplier-catalog ingestion |
| Jiaxi (`huangjiaxi1111`) | Credit estimate in the existing creation flow | Distance, duration, urgency and item-count inputs; editable whole-credit estimate/range; reserve confirmed amount; rules/manual fallbacks; documented calibration/evaluation | Model training, automatic ledger decisions or external route-provider integration |
| Kheng Yang (`ngkhengyang`) | Full-stack AWS delivery plus controlled CI/CD | Deploy tested images; HTTPS login/core journey; closed direct ports; useful monitoring; restart, rollback and restore evidence | Kubernetes, managed-service migrations or zero-downtime claims |

### Natural-language assistant: reuse the existing Order boundary

Implement a small authenticated draft endpoint in Order Service, separate from its state-changing order-creation handler. Invoke one approved Bedrock model with bounded input/output, a timeout and a per-user limit. Return a schema-validated draft; do not create an order or reserve funds from the model response.

Keep manual creation usable without model access. Use predefined supplier/location data and request clarification when a value cannot be mapped. Requested delivery time must not silently become acceptance expiry. Record the model/prompt version and evaluation results without logging full personal descriptions.

Verify model/account/region access on **23 October**. Singapore API access does not imply Singapore-only inference if a cross-region profile is selected. Timebox provider setup to two focused hours, then use an already approved accessible provider if the team has one; do not begin a new provider platform project. If no real model path works, record the feature as blocked. A hardcoded demo response is not a completed F6 enhancement. [R8, W7]

### Credit estimator: no new service or training project

Implement a pure estimation module behind an authenticated, non-mutating Credit endpoint. Use a calibrated feature-based formula with the four required inputs and a versioned campus distance/duration table. A transparent calculation can support an analytics-based assistant; do not describe it as a trained ML model.

Keep the failure chain explicit: **server estimate → separately available configurable rules fallback in the form → manual amount**. The fallback must still work when the estimate endpoint is unavailable. Display which result is being used. Server-side Order/Credit validation remains authoritative even when the browser proposes a value.

By 23 October, settle the item-count versus weight ambiguity and confirm that the proposed calibrated estimator and evaluation meet the team's intended N2H scope. Use a small table of representative errands to explain and check calibration; do not invent historical training data or claim accuracy without a benchmark. If a working estimator already exists off-main, reuse it instead. [R8]

### Chat: finish the existing branch safely

Resolve Chat policy and authorization before adding UI polish. The reviewed branch relies on local conversation membership, retains a previous courier until another acceptance, and can miss unassignment because the current Order event contract does not publish it. Deployment does not fix that gap.

For this bounded release, reuse authoritative Order reads to validate membership/state on open, history and send; fail closed for new access/sends when that check cannot be made. Derive live recipients from the validated assignment, and test removal/reassignment with already-open sockets.

The proposed D4 policy is **one conversation per order**, with history visible to the requester and currently assigned courier, including messages from an earlier assignment. State this explicitly in the UI before participants send: messages remain with the errand and a replacement courier can see earlier messages. Remove an unassigned courier's active access; retain terminal history for the final authorized participants. This is a policy change to review on 23 October, not behavior already guaranteed by PR #148. If the team requires history private to each assignment instead, budget the separate-history schema change at that gate and remove optional notification work; do not introduce it during the final week.

Guard against old acceptance events reopening terminal conversations. Persist before acknowledging messages, bound message size, and either add a stable client-message ID for retry deduplication or explicitly avoid automatic resend of messages with unknown outcome. Keep uncertainty visible to the sender. Admin read access, if retained, needs backend authorization and an access audit; it is not an unrestricted troubleshooting tool.

This synchronous validation adds a temporary Order dependency to Chat. It is a bounded correctness measure for D4; a versioned assignment-event design can replace it later. It does not provide a cross-service atomic transaction: specify and test the concurrent unassign/send boundary rather than claiming instantaneous revocation.

## 6. Capacity and ownership

**Planning assumption:** each person can allocate approximately **30 hours total** over the 20-day window, about 10.5 hours/week. Schedule only **24 hours/person** and reserve **6 hours/person** for integration defects and uncertainty. Team total: **120 planned hours + 30 reserve hours**.

Other-module deadlines and actual availability were not supplied. This is a capacity assumption, not a claim about anyone's calendar. On 23 October, subtract exams, assignments and unavailable days first. If a member has fewer than 24 hours, reduce their planned scope or move explicitly bounded work to another person; do not replace the missing capacity with an assumed last-minute all-nighter.

| Person | Feature/core work | Cross-service verification | Documentation, slides, rehearsal | Planned | Reserve |
|---|---:|---:|---:|---:|---:|
| Kheng Yang | 16 h: deployment, delivery and User release blockers | 3 h: cloud smoke, rollback/restore | 5 h | 24 h | 6 h |
| Yong Zhe | 10 h: Chat; 4 h: notification correctness | 4 h: test coordination, Chat/reconnect | 6 h | 24 h | 6 h |
| Yan Hwee | 12 h: draft assistant; 4 h: Order fixes/contracts | 3 h: Order concurrency/performance | 5 h | 24 h | 6 h |
| Jiaxi | 10 h: estimator; 4 h: Credit correctness/reconciliation | 4 h: Credit performance/recovery | 6 h | 24 h | 6 h |
| Jagdeep | 8 h: admin/Supplier; 4 h: shared frontend and notification fixes | 5 h: Supplier/UI/authorization | 7 h | 24 h | 6 h |
| **Total** | **72 h** | **19 h** | **29 h** | **120 h** | **30 h** |

The optional expiry notification uses up to four hours **inside** the two notification allocations, only after required fixes are finished. It does not create extra capacity. The documentation allocation includes any outstanding D3 evidence and both rehearsals. Reserve is for defects, not more enhancements.

Yong Zhe coordinates the final evidence; he does not write everyone's tests, slides and runbooks. Each service owner supplies their own results and explanation. This allocation intentionally differs from some older inferred GitHub ownership for Order/Credit NFRs; it is a proposed redistribution and has not been written back to issues.

### Work distribution by calendar window

| Person | 22–28 Oct: foundation and first working paths | 29 Oct–4 Nov: integration and verification | 5–10 Nov: final artifacts/rehearsals | Total |
|---|---:|---:|---:|---:|
| Kheng Yang | 10 h | 9 h | 5 h | 24 h |
| Yong Zhe | 10 h | 8 h | 6 h | 24 h |
| Yan Hwee | 10 h | 9 h | 5 h | 24 h |
| Jiaxi | 9 h | 9 h | 6 h | 24 h |
| Jagdeep | 8 h | 9 h | 7 h | 24 h |
| **Total** | **47 h** | **44 h** | **29 h** | **120 h** |

These are part-time effort budgets within calendar windows. They are not full days or requirements to work every evening. Keep reserve unscheduled and avoid simultaneous feature work on shared DTOs, gateway configuration and the errand form.

## 7. Dated execution plan and gates

```mermaid
gantt
    title D4 calendar windows, Singapore time
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Delivery
    Scope and access checks :2026-10-22, 2026-10-24
    Core paths and AWS foundation :2026-10-23, 2026-10-29
    Feature integration :2026-10-29, 2026-11-02
    Regression and recovery :2026-11-02, 2026-11-05
    Release freeze :milestone, 2026-11-04, 0d
    section Submission
    Evidence and slide drafting :2026-10-29, 2026-11-06
    Rehearsal and final packaging :2026-11-05, 2026-11-11
    Internal submission :milestone, 2026-11-10, 0d
    Course deadline :milestone, 2026-11-11, 0d
```

| Date | Work and dependency | Exit evidence / decision |
|---|---|---|
| **22–23 Oct** | Confirm D3/D4 slots, capacity, account budget/domain and model access. Run existing CI/Compose. Check each open issue against actual code/evidence. Resolve Chat and estimator policy. | Agreed scope; named owners; known failing tests; AWS/model access result. Give baseline repair at most one planned session before cutting extras. |
| **24–25 Oct** | Kheng Yang: seed-free cloud config and TLS/SSM foundation. Others: first complete feature paths locally. Jagdeep starts the 15–20-slide skeleton and evidence index. | Login + create/reserve/discover + current notification on AWS by **25 Oct, 6 p.m.**; Chat send/history, one real model draft and one editable estimate locally. |
| **26–28 Oct** | Finish build/publish/deploy path; get all selected features into integrated branches/main through normal review. Agree shared form/DTO changes before merging. | **28 Oct gate:** each feature demonstrable in the browser; one core commit deployed from CI artifacts; risks and remaining tests listed. |
| **29 Oct–1 Nov** | Merge and verify the five N2Hs together. Run representative concurrency/load tests early. Address auth, financial semantics and state/reconnect defects. Draft each owner's evidence/slides. | **1 Nov feature gate:** complete candidate with no missing main path. No new enhancements after this gate. Optional expiry alert is dropped unless already correct and tested. |
| **2–4 Nov** | Full regression; recovery and rollback drill; NFR measurements; responsive/admin checks. Re-run only affected checks after fixes plus required final gate. | **4 Nov freeze:** release manifest, green required suite, evidence index, known limitations and local fallback. New work is limited to release blockers. |
| **5–6 Nov** | Consolidate README/wiki/runbook and slides; collect declaration signatures. Owners check every claim against implementation. | Complete draft submission package; usable local setup on a second teammate's machine. |
| **7 Nov** | First timed rehearsal on the cloud candidate; practise service failure/manual-AI fallback and local switch separately. | Written defect list ranked by demo/correctness impact; freeze extra polish. |
| **8–9 Nov** | Fix blockers using reserve; final affected regression; second rehearsal; finish scans, references and package links. | Final slides and declaration; same identified commit/images on AWS and local fallback. |
| **10 Nov, by 6 p.m.** | Submit final code and deck; additional ZIP if required. A second member verifies uploaded filenames/content and commit. | Submission receipt/checklist captured. Keep 16 hours before the official cutoff for submission problems. |
| **11 Nov, 10 a.m.; demo 11–14 Nov** | Official deadline; present at confirmed slot. | Use the submitted version; change assessed artifacts afterward only if permitted by the course. |

### Critical dependencies

- AWS account, spending permission and domain access precede HTTPS deployment; do not discover their absence in Week 3.
- Seed-free startup, restricted ports and working credentials precede public access.
- Model access precedes F6 integration. The rest of the Order UI must not wait for the model.
- Chat membership/reassignment policy precedes acceptance of its branch.
- Correct order/credit contracts precede new outcome notifications. Defer the new notifications instead of making the core depend on them.
- A real release candidate precedes recovery evidence and the final demo. Slides are drafted earlier but updated to the release actually submitted.

### Working rules

One feature in progress per person. Keep reviews small and request review within one working day. Report a blocker after two focused hours; after four blocked hours, pair or reduce scope. Hold one 15-minute integration check twice a week and use a short shared status update between meetings. Meetings and reviews consume the allocated hours.

Each PR should state acceptance criteria, affected shared interfaces, verification and an evidence link. Do not batch all five features into a final merge. Keep one stable demo tag while ongoing work stays on normal reviewed branches/main.

## 8. Verification: reuse evidence, preserve the actual requirements

Do not replace existing NFRs with easier numbers from the earlier architecture proposal. Start from the issue acceptance criteria, clarify ambiguous measurement boundaries, and run a shared load harness with separate scenarios. A passing 20-user smoke test does not establish a 100-concurrent-request requirement. [R9]

| Area / proposed owner | Required evidence |
|---|---|
| User — Kheng Yang, with Jagdeep reviewing | Auth p95 below 1 second; 1,000-user dataset/capacity check; token/role and session behavior recorded. See #25–26 and #49 |
| Supplier — Jagdeep | 500 supplier/location records; 50 concurrent requests with p95 within 2 seconds and at least 99% valid-request success; increase listing/search concurrency to 100 and measure p95 within 4 seconds. See #29–33 |
| Order — Yan Hwee | Discovery p95 below 1 second at 100 concurrent requests; 10,000-row dataset check; 50 concurrent lifecycle writes with p95 within 500 ms; create/claim concurrency safety. See #36, #41, #74 |
| Credit — Jiaxi | 100-concurrent-request workload: balance p95 within 500 ms, relevant credit operations within 1 second, valid-request error rate below 1%; ledger reconciliation. See #43–46 |
| Joint concurrency — Yan Hwee + Jiaxi; Yong Zhe reviews | 20 couriers race for one errand, exactly one wins; 100 synthetic credit attempts including duplicates, lost responses and interruptions, with no negative balance or duplicated financial effect. See #64 |
| Chat/Notification — Yong Zhe + Jagdeep | Recipient authorization, terminal/reassignment behavior, persisted history, duplicate delivery and reconnect; stale actions cannot execute |
| Assistants — Yan Hwee + Jiaxi | Correct field/amount handling, human confirmation, invalid output, timeout, fallback and ordinary validation |
| Cloud — Kheng Yang + Jagdeep | External HTTPS journey; no direct service-port exposure; restart persistence; failed release rollback; coordinated restore; redacted monitoring |
| End-to-end/UI — Jagdeep, each owner fixes own defects | Core journeys and selected N2Hs; student/admin access boundaries; representative mobile/desktop views; useful errors |

These are verification obligations, **not observed passing results**. Record commit, environment, dataset, concurrency, arrival rate, duration, p50/p95, errors and raw-result location. Distinguish 500 supplier records from 500 simultaneous users. Clarify issue #50's ambiguous “concurrent requests per sec” rather than conflating concurrency with throughput.

For asynchronous operations, report HTTP command acknowledgement, consumer-processing latency and end-to-end committed outcome separately. A fast `202 PENDING` response does not prove that credits were reserved quickly. Credit's internal financial commands are not public HTTP endpoints; measure their actual service/event boundary.

Run meaningful checks early enough to fix a failure. Reuse existing suites and PR work such as #140, #147 and #176 after review; their presence or claimed results are not proof they pass on the release candidate. Do not start a new testing framework or pursue an arbitrary coverage percentage.

**Release blockers:** unauthorized data/action access, incorrect credits, broken core journey, missing required N2H main path, unsafe startup credentials/seeding, lost acknowledged state on ordinary restart, or an unrecoverable release. Cosmetic defects are not reasons to consume the final submission buffer.

If an NFR is missed, record it and make a measured fix. Do not silently mark the issue complete, silently lower the target, or invent evidence. Any agreed change to an assessed commitment must be documented through the team's course process.

## 9. Submission and demonstration preparation

Start a small evidence index on 25 October. One row per requirement/feature should link its implementation, test result and demo step, with status **verified / failed / unverified / deferred**. Do not create a second extensive documentation hierarchy alongside the existing wiki.

Each owner supplies a concise feature note: problem, implemented behavior, interaction with the system, evidence, known limitation and contribution. The team supplies its own validated decision explanations. Jagdeep edits for consistency; Yong Zhe checks completeness.

Suggested 15–20-slide allocation: team/contributions; problem and scope; actual architecture/deployment; database ownership and event flow; core workflow; five concise N2H sections; verification/recovery evidence; limitations; final links; signed declaration last. Combine sections to fit the actual presentation duration; do not add diagrams of infrastructure that was deferred.

### One coherent demo story

1. A requester describes an errand; the assistant fills a draft and the requester corrects/confirms it.
2. The estimator suggests credits; the requester edits the amount. Show the accepted request progressing from pending to genuinely available with the correct reservation.
3. A second student accepts it; show the relevant notification and the private text conversation.
4. Perform pickup/delivery/confirmation; show actual credit settlement in the ledger, with accurate asynchronous wording.
5. Demonstrate an existing useful admin action and a denied unauthorized action.
6. Briefly show the deployed release identifier and monitoring/recovery evidence.

Use two browser profiles and a separate admin identity. Prepare meaningful synthetic suppliers, accounts and balances through an explicit one-time fixture command. Test that command before rehearsing; never depend on restart-time seeding.

Show at most one controlled failure live if time permits. Keep replay, load and restore results as supporting evidence rather than deliberately destabilizing the final environment. Verify the booked presentation length; the plan does not assume an invented course time limit.

### Local fallback and packaging

Before 7 November, cache the exact release images and verify startup on a second teammate's laptop. Include a synthetic fixture reset and environment template. A demo clip can be supplemental evidence if permitted, but is not a substitute for a runnable system.

On 9–10 November, verify slide count/legibility, all links, filenames, final declaration, Git commit and additional ZIP contents. Two members check the uploaded files. Submit early; do not wait for the last optional polish item.

## 10. Cut rules and the two-week version

### If a gate fails

| Trigger | Immediate action | What must remain honest |
|---|---|---|
| AWS/domain access blocked on 23 Oct | Assign access resolution to Kheng Yang; continue local feature work; cap setup investigation and escalate the concrete blocker | Do not describe local Compose as cloud deployment |
| No cloud core journey by 25 Oct | Spend one bounded recovery session on the single-host path; drop all infrastructure extras | By 28 Oct decide whether cloud can safely finish without consuming the submission reserve |
| Cloud still unsafe/unavailable on 28 Oct | Finish the local assessed system and the new release/migration/rollback CI/CD work; seek agreement on changed cloud commitment | #65 remains incomplete; existing CI alone is not new N2H effort |
| One N2H has no real browser path by 28 Oct | Pair its owner with the designated reviewer; remove feature extras and use existing modules/branch work | A feature flag or mock does not satisfy the selected N2H |
| Chat exceeds its 10-hour estimate | Drop optional notification additions first; use bounded reserve for correctness | Do not trade membership/privacy checks for typing indicators or UI polish |
| Model access or F6 implementation cannot finish | Keep manual creation working; resolve the blocked enhancement or agree an equivalent N2H with the mentor | Manual fallback protects the core but does not complete natural-language extraction |
| Required suite/core invariant fails on 1–4 Nov | Stop feature work, reproduce and fix the failure; reduce optional changes | Do not lower assertions merely to get green CI |
| Problem found after 4 Nov | Fix release blockers only; retest affected paths and required final gate | Preserve slides, signature and rehearsal time |
| Planned work would consume all reserve | Stop adding scope; reassign bounded tasks or explicitly revise commitments | More working hours are not assumed automatically |

### If only two weeks of effort are actually available

Use **22 October–4 November** as the complete working window. Budget **20 hours/person**, of which **16 are planned and 4 held in reserve**: 80 planned team hours and 20 reserve hours. Keep 5–10 November largely free for other deliverables and submission contingency.

| Person | Maximum planned two-week work | Scope reduction |
|---|---:|---|
| Kheng Yang | 10 h cloud/release; 2 h verification; 4 h artifacts | Same single-host stack; only essential monitoring and scripts; no Terraform or permanent staging |
| Yong Zhe | 9 h Chat/current-alert correctness; 3 h verification; 4 h artifacts | No new notification types or inbox redesign; reuse existing Chat branch |
| Yan Hwee | 10 h F6/Order fixes; 2 h verification; 4 h artifacts | One model, plain editable draft, no prompt experimentation beyond acceptance needs |
| Jiaxi | 9 h F9/Credit fixes; 3 h verification; 4 h artifacts | Calibrated formula and existing UI controls; no training/provider integration |
| Jagdeep | 8 h admin/shared UI; 4 h verification; 4 h artifacts | Finish existing screens and essential errors; no new analytics or visual overhaul |
| **Total** | **80 h** | **20 additional team hours reserved for defects** |

For this version, require all first working paths by **25 October**, feature completion by **29 October**, regression and the first full slide draft by **1 November**, then rehearsal/package completion by **4 November**. Draft evidence continuously rather than leaving a documentation week.

**This compressed version is credible only if the initial core suite passes, AWS/model access works immediately, and the existing Chat/admin work is reusable.** If those conditions fail, 100 team hours cannot be treated as enough simply because the deadline is close. Use the three-week plan or explicitly renegotiate scope. Do not silently drop a member's N2H, core correctness or the submission artifacts.

## 11. After D4

The next architecture changes should follow measured needs: move PostgreSQL to RDS after a rehearsed CDC migration; separate stateful infrastructure from application hosts; consider managed RabbitMQ; add shared WebSocket fan-out before multiple replicas; then evaluate ECS and higher availability. Resume the full notification redesign as its own coordinated event/schema/UI change.

These are future options, not promised work in the remaining three weeks. The assessed deployment diagram and README must describe what was actually delivered.

## 12. Sources and assumptions

This revision combines the supplied requirements and allocation, current repository/wiki evidence, relevant lecture material and official AWS documentation. Effort budgets, dates before the official deadline and scope choices are planning recommendations, not measured estimates or agreed team commitments.

- **[P1]** Supplied `CS3219-ProjectDocument-FoC (10).pdf` / `(11).pdf`, identical copies: pp. 2–6 for requirements/N2Hs; pp. 12–14 for D4, filenames and declaration; pp. 15–17 for disclosure responsibilities.
- **[P2]** Supplied `image(1).png`: five-member service/N2H allocation.
- **[L1]** Supplied `L4-Architecture.pdf`, slide 21: process/deployment distinction; slide 15: modularity.
- **[L2]** Supplied `L5-CloudNativeParadigm-GuestLectureByDell (2).pdf`, slides 22 and 25: independent service benefits and service/database structure. This plan deliberately does not claim all those operational benefits from one host.
- **[R1]** [Pinned Compose configuration](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/52d791e4eea28ce7d817f025ef096f8d96bda467/docker-compose.yml), [CI](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/52d791e4eea28ce7d817f025ef096f8d96bda467/.github/workflows/ci.yml), and [User Dockerfile](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/52d791e4eea28ce7d817f025ef096f8d96bda467/services/user-service/Dockerfile).
- **[R2]** [Deployment and Configuration wiki](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/wiki/Deployment-and-Configuration), [Architecture](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/wiki/Architecture), and [Roadmap](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/wiki/Roadmap).
- **[R3]** [Chat PR #148](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/148), reviewed [conversation logic](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/services/chat-service/src/conversations/service.ts) and [schema](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7622df52e8b219dbac32c3d3b64154e5d08e91e0/services/chat-service/prisma/schema.prisma).
- **[R4]** [Testing and Evidence wiki](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/wiki/Testing-and-Evidence); open test PRs [#140](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/140), [#147](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/147), [#176](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/176).
- **[R5]** [D4 issue #66](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/66), [D3 issue #63](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/63), [release gates #62](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/62), [cloud rollout #65](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/65).
- **[R6]** Notification proposals [#179](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/179), [#180](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/180), [#181](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/181), [#182](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/182).
- **[R7]** [Gateway restart defect #173](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/173), [outage UX #169](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/169), [credentials #135](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/135), [ports #136](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/136).
- **[R8]** [F6 #53](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/53), [F8 #56](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/56), [F9 #57](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/57), [allocation #138](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/138).
- **[R9]** [User capacity #26](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/26), [Supplier load #29](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/29), [Supplier scaling #33](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/33), [Order writes #36](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/36), [Order volume/concurrency #41](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/41), [discovery #74](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/74), [Credit load #43](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/43), [financial latency #44](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/44), [error rate #45](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/45), [recovery #64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64), [application measurements #50](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/50).
- **[W1]** [ALB target security groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-update-security-groups.html).
- **[W2]** [SSM Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html).
- **[W3]** [ALB target protocols and certificate behavior](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html).
- **[W4]** [ALB idle timeout](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html) and [WebSocket support](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html).
- **[W5]** [Creating EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html).
- **[W6]** [GitHub OIDC with AWS](https://docs.github.com/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services).
- **[W7]** [Bedrock regional availability](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html) and [cross-region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html).
- **[R10]** [Pinned NGINX routes and listener](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/52d791e4eea28ce7d817f025ef096f8d96bda467/gateway/nginx.conf).
- **[W8]** [ALB subnets and Availability Zones](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html).
- **[W9]** [EBS volumes and Availability Zones](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html).
- **[W10]** [Official AWS architecture icons](https://aws.amazon.com/architecture/icons/), July 2026 package; AWS symbols retained in their original design and colours.
- **[W11]** [SSM outbound connectivity](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html).
- **[W12]** [ALB health checks and fail-open behavior](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html).
- **[W13]** [CloudWatch Agent metrics and logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html).
- **[W14]** [ECR image-layer downloads](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_GetDownloadUrlForLayer.html).
- **[W15]** [ACM association with a load balancer](https://repost.aws/knowledge-center/associate-acm-certificate-alb-nlb) and [ALB HTTPS certificates](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/https-listener-certificates.html).
