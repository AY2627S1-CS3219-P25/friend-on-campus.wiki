<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Simplify the existing design into one D4 implementation path, one diagram, delivery checks and a short technical appendix; clarify OpenTelemetry compatibility.
Author review: <to be completed by Reallyeasy1>

Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Compare the actual implementation, CloudWatch-first, Prometheus/Grafana hybrid and full observability stack; refresh the source baseline and define the D4 recommendation, adoption gates and OpenTelemetry scope.
Author review: <to be completed by Reallyeasy1>

Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Source-grounded proposed design for centralised logging, health monitoring, dashboards, alerts, implementation tasks and verification evidence.
Author review: <to be completed by Reallyeasy1>
-->

# Centralised Logging, Health Monitoring and Alerts

**Plan for D4:** Use **CloudWatch** for logs, metrics, dashboards and alarms, and **SNS** to email the team. Keep the existing application deployment.

**Status:** Proposed work, not a deployed monitoring system. The repository was inspected on 8 November 2026; the live AWS setup still needs checking.

[Architecture](#1-how-it-works) · [Implementation](#3-what-to-build) · [Alerts](#4-dashboard-and-alerts) · [Tasks](#5-implementation-checklist) · [Evidence](#6-how-we-prove-it-works) · [Appendix](#appendix-implementation-notes-and-optional-tools)

## 1. How it works

We need to answer three questions: **What failed? Are students affected? Who is notified?**

| Part | Plain-English purpose |
|---|---|
| Logs | Records of individual events, such as a request failing or a message being rejected. |
| Metrics | Numbers over time, such as error rate, queue size and how long orders remain pending. |
| Dashboard | One screen showing those numbers and links to relevant logs. |
| Alerts | Notifications when a problem needs somebody's attention. |

```mermaid
flowchart TD
    subgraph Cluster["Existing K3s cluster"]
        App["Services and infrastructure"] -->|"Application logs"| Ship["Fluent Bit on every node"]
        App -->|"Read-only status checks"| Collector["Metric collector"]
        Collector -->|"Metric log records"| Ship
    end
    Ship --> Logs["CloudWatch Logs"]
    Logs -->|"Extract metric records"| Metrics["CloudWatch metrics"]
    AWS["ALB and EC2 measurements"] --> Metrics
    Probe["External HTTP checker"] -->|"Results and heartbeat"| Metrics
    Probe -.->|"Check public endpoints"| App
    Metrics --> Dashboard["CloudWatch dashboard"]
    Metrics --> Alarms["CloudWatch alarms"]
    Alarms --> SNS["SNS emails the team"]
    classDef collect fill:#eaf2ff,stroke:#3266a8,color:#152a43
    classDef managed fill:#eef8f2,stroke:#38835a,color:#193b29
    classDef notify fill:#fff2e4,stroke:#b77624,color:#51330d
    class App,Ship,Collector collect
    class Logs,Metrics,Dashboard,AWS,Probe managed
    class Alarms,SNS notify
```

**Fluent Bit** forwards container logs. The **collector** reads service, queue and database status once a minute. The **external checker** runs outside K3s, so it can detect when the cluster becomes unreachable. CloudWatch stores the results and evaluates alarms; SNS delivers the emails.

CloudWatch avoids operating another monitoring database on our small cluster. It still requires collection, permissions and alarm configuration. It is not automatically cheaper than every alternative.

## 2. What stays, and what changes

Keep **ALB → Traefik → NGINX → services**, and the current PostgreSQL, RabbitMQ and Debezium deployment. Keep the Admin Portal health page too.

| Already in the repository | This plan adds |
|---|---|
| Container logs on individual nodes | Searchable logs in one place, with retention. |
| Health endpoints and an Admin Portal health view | Historical metrics and checks that run without an open browser. |
| Queue, SAGA and infrastructure state | A dashboard plus automatic failure and recovery notifications. |

A healthy process does not prove an order completed. Monitor all three levels:

- **Liveness:** `/health` — is the process responding?
- **Readiness:** `/ready` — can this replica handle its required work?
- **Business progress:** are orders and asynchronous messages reaching their expected outcome?

The current probe wiring is inconsistent. Set liveness to `/health` and readiness to `/ready` for all six backends, then test startup and dependency failures. A readiness failure should remove a replica from traffic, rather than itself trigger a restart.

Also verify the ALB health route and tighten its success matcher: a 404 must not count as successful gateway health. These are implementation tasks, not changes already made by this document.

## 3. What to build

### A. Collect safe logs

Run Fluent Bit on **every worker and the control/data node**. Send backend, gateway, database, RabbitMQ, Debezium and monitoring-agent logs to two CloudWatch log groups:

- `/foc/<environment>/application`
- `/foc/<environment>/infrastructure`

Start with **30-day retention**. Use structured JSON logs with timestamp, service, level, event, request ID and existing order/event IDs when relevant. Keep IDs in logs so the team can follow one failure across services.

Never upload tokens, cookies, passwords, connection strings, message bodies, chat text or personal details. Check NGINX logs for URL/query-string leakage as well as application logs. Redact before uploading.

Set resource limits and bounded buffering so a logging failure cannot fill the application data disk. Unshipped logs may be lost when a node fails; this is diagnostic logging, not a guaranteed audit trail.

### B. Collect useful measurements

Use existing AWS measurements for ALB target health and EC2 CPU/status. Add a host agent for **data-node memory and filesystem usage**, which ordinary EC2 CPU metrics do not provide.

Add a collector that runs every **60 seconds** and reads:

- Ready versus desired service replicas.
- Messages waiting, unacknowledged messages, consumer counts and dead-letter queue contents **as counts only**.
- Number of pending orders and the age of the oldest pending order.
- Debezium database-slot status and retained transaction-log bytes, to spot delivery or disk-pressure problems.

Use read-only credentials, timeouts and bounded queries. The collector must not consume, replay, purge or change messages or business data.

Record request counts, server errors and request durations as well. Start at the gateway, then add service detail. Keep gateway and backend measurements separate so one student request is not counted repeatedly.

**If a read fails, report collection failure—not a fake zero.** A missing metric means “unknown”, not “healthy”.

### C. Check the application from outside

Run a scheduled Lambda every minute through EventBridge. Check the gateway `/health` and the existing `/api/health/<service>/ready` routes for the expected response. Use read-only requests with no student credentials.

Publish both check results and a heartbeat. A failed application check means the app may be unavailable; a missing heartbeat means the checker itself may be broken. Alarm on both.

Expose only minimal health responses. Keep detailed diagnostics private. Validate HTTPS certificates once HTTPS is configured; checking an HTTP URL does not secure it.

### D. Show problems and notify a responder

Build one dashboard per environment. Use **CloudWatch as the single owner of alarm rules** and one SNS topic for notifications. Name a primary and backup responder; recipients must confirm their subscriptions.

Send both **ALARM** and **OK/recovered** notifications. Include the environment, problem, observed value, dashboard link and first troubleshooting action. Do not put sensitive payloads in emails.

## 4. Dashboard and alerts

The dashboard should have four sections:

| Section | Show |
|---|---|
| Student experience | Public/service availability, request volume, error rate and p95 latency—the time within which 95% of measured requests finish. |
| Orders and messages | Pending-order count/age, queue backlog, consumers and dead-letter queue size. |
| Infrastructure | Healthy ALB targets, EC2 status/CPU, data-node memory/disk and CDC status. |
| Monitoring health | Last successful collection, failed sources, external-check heartbeat and links to logs. |

Show timestamps and missing data clearly. Keep dashboards restricted to authorised viewers; link from the Admin Portal rather than exposing AWS credentials.

These are **starting thresholds to validate**, not measured guarantees. “2 of 3” means two failing one-minute samples out of three; actual email delay must be measured.

| Problem | Initial alarm | First action |
|---|---|---|
| Public endpoint/service unavailable | Failed external check, 2 of 3 samples; or zero ready replicas, 2 of 3 | Check the checker, then ALB/gateway, readiness and dependencies. |
| Messages need intervention | Dead-letter queue ready + unacknowledged count > 0, 2 of 3 | Investigate the failure and follow the recovery design. Do not blindly replay. |
| Work waits with no consumer | Main queue has waiting messages and zero consumers, 3 consecutive samples | Restore the owning consumer; verify the backlog decreases. |
| Order appears stuck | Oldest pending order > 120 seconds, 3 consecutive samples | Follow the order through outbox, CDC, queue and credit reservation reply. |
| Requests fail or slow down | > 5% server errors or p95 > 2 seconds, in 2 of 3 five-minute windows with at least 20 requests each | Check logs, dependencies and recent deployments. |
| Data disk fills | > 85% warning or > 90% critical, 3 consecutive samples | Inspect logs and retained transaction logs. Never delete PostgreSQL WAL files manually. |
| CDC or EC2 fails | Expected CDC slot inactive/missing for 3 samples; or EC2 status-check failure for 2 of 3 native periods | Check the connector/node and affected services. |
| Monitoring stops reporting | Collector/probe heartbeat absent for 3 samples; source read fails for 2 of 3 | Restore collection; do not report the affected service as healthy. |

For external availability and heartbeat alarms, missing data must trigger investigation. For business gauges, use separate source/heartbeat alarms to cover missing data. No-traffic request metrics should not trigger latency/error alarms. Data-disk monitoring also needs an agent-freshness check.

One collector heartbeat only proves its own log-delivery path. Verify log arrival from **every current node**; add per-node freshness checking before claiming automated detection of every broken log shipper.

## 5. Implementation checklist

**Create or link GitHub issues before coding.** Reuse [#65](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/65), [#73](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/73) and [#134](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/134) where appropriate. Each task needs an owner and acceptance evidence.

| Task | Done when |
|---|---|
| MON-0: Check prerequisites | AWS permissions, existing resources, cluster capacity, cost estimate and responders are confirmed. |
| MON-1: Correct health checks | Liveness/readiness and ALB checks behave correctly during startup and dependency failure. |
| MON-2: Centralise logs | Safe logs arrive from every node; retention, buffering, IAM and restart behaviour are verified. |
| MON-3: Measure requests | Known request/error counts and latency match the dashboard; IDs link safe logs. |
| MON-4: Collect service/message status | Replicas, queues, pending orders, CDC and failed collections appear correctly. |
| MON-5: External checks, dashboard and alerts | External checks detect application/checker failures; responders receive failure and recovery emails. |
| MON-6: Host metrics and evidence | Data-node memory/disk measurements are correct; tests have timings, screenshots and linked commits/issues. |

Deliver one complete path first: **service logs → measurement → dashboard → real alert → recovery notification**. Then extend it to the remaining signals. With the recorded D4 cutoff of **11 November 2026, 10:00 SGT**, optional tools must not delay this evidence.

Keep configuration in version control. Restrict AWS, Kubernetes, database and RabbitMQ permissions to the required reads/writes; keep management endpoints private. K3s does not automatically provide EKS pod identities. If agents use an EC2 role, demonstrate that application pods cannot obtain those credentials; never put long-lived AWS keys in manifests.

Monitoring failures must not block student requests. Avoid synchronous CloudWatch calls in request handlers or making application readiness depend on CloudWatch.

## 6. How we prove it works

Use an isolated test environment or an agreed maintenance window. Restore each change after testing.

| Demonstration | Evidence to keep |
|---|---|
| Generate a known request/error | Matching safe logs, correct counts and latency on the dashboard. |
| Stop one service | Readiness/availability change, alarm email, restored service and recovery email. |
| Trigger one known message failure | Dead-letter queue count and alert; successful recovery using the approved procedure. |
| Delay initial order processing | Pending-order age increases and alerts; restored processing completes without duplicate business effects. |
| Stop collection or a log shipper | Missing data is visible and the claimed freshness alarm fires; verify per-node coverage explicitly. |
| Make the test app unreachable | The external checker still reports failure even though in-cluster monitoring is unavailable. |

Record the commit, environment, workload, failure time, alarm time, email-arrival time and recovery time. Save redacted screenshots and test output. A screenshot of a green dashboard alone does not demonstrate automated alerting.

Use the [message recovery design](Failed-Asynchronous-Message-Recovery-Design) and [system testing design](Automated-System-Testing-and-Evidence-Design) for detailed failure/recovery procedures. **These demonstrations have not been run by this document.**

## Appendix: Implementation notes and optional tools

### Small technical contract

Keep custom metrics in namespace **`FriendOnCampus`**. Use bounded `Environment` and `Service` dimensions, plus `Queue` for queue metrics. Keep request, order, user and event IDs out of metric dimensions.

| Group | Metric names |
|---|---|
| Requests | `HttpRequests`, `Http5xx`, `HttpDurationMs` |
| Replicas | `DesiredReplicas`, `ReadyReplicas` |
| Messages | `QueueReady`, `QueueUnacked`, `QueueConsumers` |
| Orders | `PendingOrders`, `OldestPendingOrderAgeSeconds` |
| CDC | `CdcSlotActive`, `CdcRetainedWalBytes` |
| Collection | `CollectorHeartbeat`, `SourceScrapeSuccess` |
| External checks | `ExternalProbeSuccess`, `ExternalProbeDurationMs`, `ExternalProbeHeartbeat` |

Implementation details that prevent misleading results:

- The collector emits CloudWatch Embedded Metric Format (EMF) JSON to stdout. Fluent Bit must preserve its top-level `_aws` and metric fields so CloudWatch extracts them correctly.
- K3s uses containerd: configure Fluent Bit for CRI container logs and read-only log mounts. Do not assume a Docker-specific parser will work.
- Sum request/error counts. Calculate p95 from request observations, not averages of pod p95s. Treat queue sizes, ages and replica counts as snapshots, not counters to sum over time.
- Pending-order age covers the initial reservation stage, not every SAGA failure. Outbox rows remaining `PENDING` are not a reliable CDC backlog because Debezium does not mark them sent.
- Verify the actual data-volume mount, agent freshness and native EC2 metric intervals. Check log/metric volume and query costs; 30-day retention is a limit, not a cost guarantee.
- Keep monitoring buffers away from the application data volume. During planned tests, suppress only agreed notifications and explicitly restore them afterwards.

### Where the other tools fit

| Tool | Decision for this plan |
|---|---|
| **OpenTelemetry** | Compatible with CloudWatch. Use it where it simplifies application instrumentation; it does not require Prometheus or Grafana. Full tracing across outbox → Debezium → RabbitMQ needs explicit context propagation and is follow-up work. |
| **Grafana** | Optional dashboard interface over CloudWatch once the required evidence works. Keep alarm ownership in CloudWatch; add authenticated access and a reproducible configuration. |
| **Prometheus** | Reconsider when its Kubernetes/exporter tooling justifies operating metrics storage, or a managed alternative is approved. First prove capacity, storage recovery and independent outage detection. |
| **Loki / Tempo** | Optional log/trace backends. Not required for this D4 plan. |

The current repository does not establish durable monitoring storage or measured spare capacity. Worker root disks are deleted on instance termination. Adding a Helm chart alone does not solve those issues.

### Sources and related designs

Source baseline: [`main` at `d49e8832d1dd1b96f36c599867e645500aa3c06d`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/tree/d49e8832d1dd1b96f36c599867e645500aa3c06d). Repository configuration describes intended deployment; it does not prove what is running in AWS.

- Repository: [backend probes](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/k8s/04-stateless-services.yaml), [gateway routes](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/gateway/nginx.conf), [stateful deployment](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/k8s/03-stateful-data.yaml), [Order schema](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/services/order-service/prisma/schema.prisma).
- AWS: [Fluent Bit setup](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-setup-logs-FluentBit.html), [EMF format](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format_Specification.html), [alarm missing-data behaviour](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html), [OpenTelemetry with CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OpenTelemetry-Sections.html).
- Related: [Graceful Degradation and Data Durability](Graceful-Degradation-and-Data-Durability-Design).
