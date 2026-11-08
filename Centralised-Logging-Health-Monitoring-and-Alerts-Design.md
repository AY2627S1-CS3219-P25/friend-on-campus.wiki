<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Source-grounded proposed design for centralised logging, health monitoring, dashboards, alerts, implementation tasks and verification evidence.
Author review: <to be completed by Reallyeasy1>
-->

# Centralised Logging, Health Monitoring and Alerts Design

**Status:** Proposed; no monitoring resources have been deployed or verified by this document.

**Source baseline:** [`main` at `7f10eccb57145e3df42f09aff6801b453d8742ce`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/tree/7f10eccb57145e3df42f09aff6801b453d8742ce), inspected 8 November 2026. Repository configuration is evidence of intended deployment, not evidence of the running AWS account.

**Related work:** [Monitoring issue #65](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/65), [health/monitoring slice #73](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/73), [DLQ alerting #134](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/134), [Failed Asynchronous Message Recovery](Failed-Asynchronous-Message-Recovery-Design), [Automated System Testing and Evidence](Automated-System-Testing-and-Evidence-Design), [Graceful Degradation and Data Durability](Graceful-Degradation-and-Data-Durability-Design).

**Quick navigation:** [Current gaps](#2-what-already-exists-and-what-is-missing) · [Architecture](#3-proposed-monitoring-architecture) · [Logs and metrics](#5-logging-and-metric-contracts) · [Dashboard and alerts](#6-dashboard-and-alerts) · [Runbooks](#8-runbooks) · [Implementation tasks](#9-implementation-tasks-createlink-github-issues-first)

## 1. What this adds

The team should be able to answer four questions without opening a terminal on every EC2 instance:

1. Can a student reach the application, and can each service accept useful work?
2. Are requests slow or failing, and which service is responsible?
3. Are asynchronous operations completing, or are messages and SAGA steps stuck?
4. If something fails while nobody is watching, who receives an alert and how do they recover it?

Keep the existing deployment: **ALB → Traefik on K3s → NGINX gateway → services**, with PostgreSQL, RabbitMQ and Debezium on the existing data node. Add CloudWatch as an operational view around it. This is not an ECS, EKS, RDS or messaging migration.

The design separates **logs** (what happened), **metrics** (how much and how often), **dashboards** (current and historical state), and **alerts** (when someone must act). A green process health check does not prove that an order's credit reservation completed.

## 2. What already exists, and what is missing

| Area | Verified repository behaviour | Consequence for this design |
|---|---|---|
| Deployment | Terraform defaults to one K3s master/data EC2 instance and a worker ASG with desired/minimum 2, maximum 3. Stateful deployments have one replica pinned to the data node. [Infrastructure defaults](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/infra/terraform/variables.tf), [stateful manifests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/infra/k8s/03-stateful-data.yaml) | Monitor both workers and the data node. Monitoring detects the data-node failure; it does not remove this single point of failure. |
| Ingress | ALB targets node port 80, Traefik routes to NGINX, and NGINX `/health` returns a static 200. ALB health checks accept 200, 301, 302 and 404. [ALB](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/infra/terraform/alb.tf), [Ingress](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/infra/k8s/06-ingress.yaml), [gateway](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/gateway/nginx.conf) | ALB target health alone is insufficient. Correct the expected health response and add application-level probes. |
| Service health | Six backends expose `/health` and `/ready`; dependency checks differ by service. Order/Credit readiness includes the consumer and database. Notification/Chat readiness includes consumer state and store connectivity. | Preserve useful dependency checks. Add business-progress signals separately. |
| Kubernetes probe wiring | User/Supplier/Notification/Chat use `/ready` for both probes. Order/Credit use `/health` for both. [Stateless manifests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/infra/k8s/04-stateless-services.yaml) | Fix liveness/readiness wiring before using Ready replica counts as evidence of dependency health. |
| Admin health dashboard | Polls all six services every 15 seconds while the health page is active; also offers manual refresh. Its latency is the elapsed time for health/readiness probes, not application p95. [Health API](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/apps/admin-portal/src/api/health.ts), [polling](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/apps/admin-portal/src/App.tsx) | Retain this quick operational view. Add history and automatic alerts that work with the browser closed. |
| Logs | Mixed console text and JSON. User Service generates a request ID/header, but its HTTP completion log does not include that ID. Shared messaging emits JSON `rabbitmq_consumer_failure` events. [Request logger](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/user-service/src/http/request-logger.ts), [logger](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/user-service/src/utils/logger.ts), [messaging](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/packages/messaging/src/index.ts) | Collect existing output, then standardise the small set of events needed for diagnosis and measurements. |
| RabbitMQ | Uses the management image; HTTP management endpoint is available inside Kubernetes. No Prometheus plugin is established by the inspected configuration. | Use authenticated, read-only management API snapshots for the initial collector. |
| Metrics and permissions | HPA CPU targets exist. No CloudWatch log shipper, collector, dashboard/alert resources or node CloudWatch permissions were found in the inspected manifests/Terraform. [HPA](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/infra/k8s/07-hpa.yaml), [IAM](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/infra/terraform/iam.tf) | All collection agents, credentials, CloudWatch resources and alert delivery below are **proposed prerequisites**, not existing capabilities. HPA metrics are not a historical monitoring system. |

## 3. Proposed monitoring architecture

```mermaid
flowchart TD
    subgraph Cluster["Existing K3s cluster"]
      App["Services and infrastructure"] -->|"CRI stdout and stderr"| Ship["Fluent Bit on every node"]
      Collect["Read-only collector"] -->|"Metric JSON"| Ship
      App -->|"Health, queue and database snapshots"| Collect
    end
    Ship --> Logs["CloudWatch Logs"]
    Logs -->|"Embedded metric extraction"| Metrics["CloudWatch metrics"]
    Native["Native ALB and EC2 metrics"] --> Metrics
    Probe["Scheduled probe outside K3s"] -->|"Reachability and heartbeat"| Metrics
    Probe -->|"Safe HTTP checks"| App
    Metrics --> Dash["Dashboard"]
    Metrics --> Alarm["CloudWatch alarms"]
    Alarm --> Notify["SNS email to named responders"]
```

The diagram shows the monitoring relationships, not a replacement for the application routing diagram. Fluent Bit, the collector, the external probe, IAM changes, dashboard, alarms and SNS subscriptions are new work. CloudWatch remains outside the cluster so existing telemetry is still readable when K3s fails.

### 3.1 Centralised logs

Deploy one pinned Fluent Bit image as a DaemonSet, with placement covering **every worker and the master/data node**. K3s uses containerd: tail `/var/log/containers/*.log`, mount the referenced `/var/log/pods` read-only, and use CRI-aware parsing. Do not copy a Docker-only parser configuration. AWS documents the DaemonSet pattern; its EKS examples must be adapted to this self-managed K3s installation. [AWS Fluent Bit setup](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-setup-logs-FluentBit.html), [Fluent Bit container parsing](https://docs.fluentbit.io/manual/pipeline/inputs/tail).

Start with two Terraform-managed **Standard** log groups: `/foc/<environment>/application` and `/foc/<environment>/infrastructure`. Use service/pod/container identifiers in log streams or log fields. Collect backends, gateway, PostgreSQL, RabbitMQ, Debezium, and the monitoring agents; add narrowly selected K3s host journal logs only if needed for node diagnosis. Avoid shipping the same file twice.

Set **30-day retention** explicitly and retain selected, redacted assessment evidence separately. This is a proposed retention period, not a claim about an existing policy. Pre-create groups so the runtime does not need unrestricted group creation/deletion permissions.

Keep tail offsets and a bounded filesystem buffer on the node root disk, separate from `/var/foc-data`. Initial limits to validate: 100 MiB memory and 200 MiB buffered output per node, plus explicit CPU/memory requests and limits. Test the pinned Fluent Bit version's actual behaviour at the buffer limit: observable dropped records are preferable to filling the database disk. Track retries/dropped records, cap individual log-event size and configure Kubernetes log rotation. A pod restart should resume from the checkpoint; node loss or prolonged output failure can still lose unshipped logs. This is not an audit-grade exactly-once transport. [Fluent Bit buffering](https://docs.fluentbit.io/manual/administration/buffering-and-storage).

### 3.2 Small internal collector

Add one small Deployment that samples every 60 seconds. It must have request deadlines, bounded concurrency, a database statement timeout, and no overlapping sampling cycles. It reads:

- Kubernetes deployment desired/ready replica counts for the known service allowlist.
- RabbitMQ management snapshots for the known main queues and DLQs: ready/unacknowledged messages and consumer counts. Include retries according to the actual recovery topology; do not invent retry queues absent from that topology.
- PostgreSQL aggregate data: number and oldest age of orders still in `PENDING`, and the known Debezium logical slots' state/retained WAL.

Emit CloudWatch Embedded Metric Format (EMF) JSON to stdout; Fluent Bit forwards it. The collector therefore needs Kubernetes/RabbitMQ/database read credentials, **not AWS write credentials**. Validate that Fluent Bit preserves `_aws` and metric fields at the JSON root; a nested or escaped JSON string is a log, not a successfully extracted metric. [EMF specification](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format_Specification.html).

Emit `CollectorHeartbeat=1` for each completed cycle, plus `SourceScrapeSuccess=0/1` for every expected source. On a failed read, omit that source's measurements; never publish fabricated zero backlog, zero latency or zero pending orders. Heartbeat via this path also detects complete collector/log-pipeline failure when it stops arriving. Keep source failures distinct so a healthy Kubernetes read does not hide failed RabbitMQ collection.

Use a RabbitMQ monitoring-only account with no configure, publish or consume permission. The management API can provide basic snapshots; long-term storage and alerts come from CloudWatch here. Read only metadata for the required queues; deny message retrieval/consumption, including management API message-get operations. Do not collect message bodies or application authentication tokens. [RabbitMQ monitoring permissions](https://www.rabbitmq.com/docs/management#monitoring-only-read-only-access), [HTTP API](https://www.rabbitmq.com/docs/http-api-reference).

Use a dedicated PostgreSQL read role and narrowly granted aggregate views/functions. Do not use application administrator or replication credentials. Query plans and timeout behaviour must be checked on representative data; adding an index is a separate reviewed change if the existing `status` index is insufficient.

### 3.3 Independent external probe

Propose a scheduled Lambda, triggered once per minute by EventBridge, **outside K3s**. It checks the configured public gateway `/health` for the expected 200/body and the six existing `/api/health/<service>/ready` routes for the expected status/body. Use parallel bounded requests, no user credentials and no writes. A working NGINX page is not sufficient if Order readiness fails.

The probe emits separate gateway/per-service success and latency metrics directly to CloudWatch and a heartbeat even when HTTP checks fail. Configure Lambda timeout, Errors/Throttles visibility and an alarm on a missing probe heartbeat. No VPC attachment is required to reach a public ALB. AWS execution permissions and deployment wiring are prerequisites.

The existing public readiness routes can reveal dependency status. Before rollout, review their response bodies and expose only a minimal ready/not-ready result externally; keep diagnostic details private. If endpoints are restricted, provide a minimal authenticated probe endpoint or appropriate private access; do not expose richer diagnostics publicly to make monitoring easier. The current HTTP/optional-HTTPS configuration needs its own HTTPS completion task. Monitoring an HTTP URL confirms reachability only; it does not make tokens or traffic secure. After HTTPS is configured, validate the certificate and redirect policy rather than silently disabling certificate validation.

### 3.4 Host capacity

Use native ALB metrics and EC2 CPU/status-check metrics first. EC2 basic CPU monitoring is normally five-minute; choose alarm periods matching the actual configured interval. Do not claim one-minute CPU data unless detailed monitoring is enabled. Memory and filesystem fullness require an agent; they are not supplied by ordinary EC2 CPU/network metrics. [EC2 metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html), [CloudWatch agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html).

For the single data node, add a narrowly configured host CloudWatch agent for root and `/var/foc-data` filesystem usage and memory. Monitor the filesystem actually mounted at `/var/foc-data`; a mount failure must not silently report the empty root-directory substitute as healthy data storage. This agent/configuration is additional work. Worker memory/filesystem coverage can follow if time permits. Display native host identifiers where AWS requires them; custom application dimensions remain bounded as described below.

## 4. Health has three different meanings

| Signal | Meaning | Required behaviour |
|---|---|---|
| Liveness: `/health` | The service process can respond. | Use for Kubernetes liveness. Dependency failure must not cause endless process restarts through this probe. |
| Readiness: `/ready` | This replica can currently serve its required work. | Use for Kubernetes readiness. Database/consumer checks should remove an unavailable replica from routing where already required by its implementation. |
| Business progress | Accepted work reaches its expected outcome. | Observe pending SAGA age, queue delivery, DLQs and controlled end-to-end checks. Do not equate HTTP 201/202 with downstream completion. |

Correct the current manifest mismatch to **liveness `/health`, readiness `/ready`** for the six backends. Test startup and dependency outages before rolling out. Readiness failures remove traffic; they do not directly restart the container. Existing consumer failure/shutdown behaviour is separate and must be described accurately rather than attributed to the probe.

Tighten the ALB target-group matcher to the deliberately supported gateway health result after confirming the target route in the deployed environment. A 404 should not pass a check intended to confirm that NGINX `/health` is reached. Keep this gateway check lightweight: making it fail for every downstream dependency could remove all targets during a partial outage.

```mermaid
flowchart TD
    Signal["Failed check or alarm"] --> Scope{"What failed?"}
    Scope -->|"Public reachability"| Edge["ALB, node, Traefik, gateway"]
    Scope -->|"Service readiness"| Dependency["Database or consumer connection"]
    Scope -->|"Business progress"| Delivery["Outbox, CDC, queue, SAGA"]
    Edge --> Verify["Restore and verify user outcome"]
    Dependency --> Verify
    Delivery --> Verify
    Verify --> Evidence["Record recovery and close incident"]
```

## 5. Logging and metric contracts

### 5.1 Safe diagnostic logs

Use one JSON event per line, retaining existing useful messaging fields. The minimum shared fields are timestamp, level, environment, service, event and request ID when available. HTTP completion adds method, a route template, status code and duration in milliseconds. Error events add a bounded error code/category and sanitized diagnostic message. SAGA/consumer events add existing `eventId`, `orderId`, queue, attempt/delivery count and outcome where known.

At the public gateway generate a canonical request ID and forward it internally; services reuse a validated trusted ID and generate one when called without it. Include it in response/error/completion logs. Do not accept unbounded client strings as trusted identifiers. For asynchronous events, use the existing event/order identifiers first; any cross-service metadata/schema change belongs in a separate reviewed contract task.

Never log Authorization, cookies, passwords, connection strings, JWTs, refresh tokens, request/response bodies, chat text, contact notes, exact locations or email addresses. Do not log raw request URLs/query strings. Audit NGINX access logs as well as application logs: redacting Express logs alone leaves query-string leakage possible upstream. IDs are diagnostic pseudonymous data, still access-controlled and retention-limited. Redact before upload; CloudWatch encryption does not undo disclosure to log readers.

### 5.2 Metrics and aggregation

Use custom namespace **`FriendOnCampus`**. The application metric dimension sets are `Environment, Service`, and for queue metrics `Environment, Service, Queue`. Values come from an allowlist of deployed services and queues. Request IDs, event IDs, order IDs, user IDs, URLs, pod names and exception strings belong in logs, not these metric dimensions. Native AWS metrics retain AWS-defined dimensions.

| Metric | Source and meaning | Correct aggregation |
|---|---|---|
| `HttpRequests`, `Http5xx` | One non-health completed HTTP request and a 0/1 server-error value. Start with gateway coverage, then service completion instrumentation. | Sum over the window; error percentage = `100 × errors / requests`, with minimum traffic guard. Label gateway and backend separately; do not sum both as unique student requests. |
| `HttpDurationMs` | Individual non-negative completed request duration. | p95 over the individual observations for the selected service/window; publish raw values or supported value/count batches. Never average pod p95s or publish one minute-average and call its p95 request latency. |
| `DesiredReplicas`, `ReadyReplicas` | One whole-service snapshot each minute. | Latest display; minimum ready replicas for outage windows. Do not sum gauge snapshots across time. |
| `QueueReady`, `QueueUnacked`, `QueueConsumers` | Management API snapshot per known main queue/DLQ. | Latest/maximum backlog and minimum consumers. Expected consumers for a DLQ are zero; do not alert on that. |
| `OldestPendingOrderAgeSeconds`, `PendingOrders` | Read-only aggregate of `orders.status='PENDING'`, using `created_at`; emit age 0 only after a successful query finds none. | Maximum age and latest count. This covers initial reservation progress, not every possible compensation or notification delay. |
| `CdcSlotActive`, `CdcRetainedWalBytes` | Known slot `active` state and `pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)`. Map each known connector to a fixed Service label. | Latest state/maximum bytes. Handle missing/uninitialised/lost slots explicitly as collection/slot errors. |
| `CollectorHeartbeat`, `SourceScrapeSuccess` | End-to-end metric-pipeline heartbeat and per-source collection result. | Minimum success, plus missing-data alarms. |
| `ExternalProbeSuccess`, `ExternalProbeDurationMs`, `ExternalProbeHeartbeat` | Independent HTTP probe and execution heartbeat. | Minimum success, maximum duration; these are synthetic checks, not real-user latency. |

CloudWatch percentile calculation requires suitable raw observations, not an arbitrary min/max/sum/count aggregate. Preserve exact samples for the short evidence run; if production request logging is later sampled, report the sampled nature of percentiles and preserve complete counters independently. [CloudWatch statistics requirements](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Statistics-definitions.html).

Do **not** call `outbox_events.status='PENDING'` the CDC backlog: Debezium streams WAL and does not mark that row `SENT`. Do not infer an exact oldest-message age from queue depth or consume a message merely to inspect it. Retained WAL measures storage pressure, not user-visible event latency; `confirmed_flush_lsn` advancement is a connector signal, not proof that a downstream consumer committed. Use these alongside business age and delivery tests. [Outbox schema](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/services/order-service/prisma/schema.prisma), [Debezium configuration](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/7f10eccb57145e3df42f09aff6801b453d8742ce/docker/debezium/application.properties), [PostgreSQL slot definitions](https://www.postgresql.org/docs/16/view-pg-replication-slots.html).

## 6. Dashboard and alerts

Create one dashboard per environment with four sections. Show UTC timestamps, the environment, metric period and a last-successful-observation indicator. A missing series is **unknown**, not green.

| Dashboard section | Contents |
|---|---|
| Student impact | External success by service, ready/desired replicas, gateway request rate, 5xx percentage, request p95 and request sample count. |
| Asynchronous progress | Pending order count/oldest age, main queue ready/unacked/consumer counts, DLQ depth, CDC slot state/retained WAL. |
| Capacity and infrastructure | ALB target health, EC2 status/CPU/CPU credits where relevant, data filesystem usage, memory when agent-enabled, pod restart/availability observations. |
| Diagnosis and telemetry health | Collector/source/probe heartbeat, log-delivery errors, time-bounded Logs Insights links for request/order/event IDs, current alarm state and runbook links. |

Keep the existing Admin Portal health page. Link to the operational dashboard for authorized AWS users rather than putting AWS credentials or a public dashboard into the application. A dashboard screenshot alone is not evidence of automated alert delivery.

### 6.1 Initial alarm settings

These are **proposed starting thresholds**, to be calibrated with the test baseline. They are not existing acceptance criteria or measured service-level guarantees. Unless noted, use 60-second periods. “2/3” means two breaching samples out of three evaluation periods, not a guaranteed delivery deadline.

| Alarm | Proposed threshold/window | Missing data | First action |
|---|---|---|---|
| Public/service probe failure | `ExternalProbeSuccess < 1`, 2/3 | `breaching` | Check independent probe execution, then ingress/service readiness. |
| Probe heartbeat absent | No expected heartbeat, 3/3 | `breaching` | Check schedule, Lambda errors/throttles, execution role and metric permissions. |
| Collector/log pipeline absent | Heartbeat absent, 3/3 | `breaching` | Check collector pod, Fluent Bit, node IAM and CloudWatch ingestion. |
| Source collection failed | `SourceScrapeSuccess < 1`, 2/3 per source | `breaching` | Restore observation; do not report that source's workload as healthy. |
| Service unavailable | `ReadyReplicas < 1`, 2/3 | `missing`; heartbeat/source alarms cover absent telemetry | Check events, readiness response and dependency availability. |
| DLQ requires attention | `QueueReady + QueueUnacked > 0`, 2/3 per DLQ | `missing`; source alarm covers failure | Inspect failure metadata; follow recovery runbook. No automatic purge or blanket replay. |
| Consumer missing with work waiting | Main queue `QueueReady > 0` and `QueueConsumers < 1`, 3/3 | `missing`; source alarm covers failure | Restore the owning consumer, then check backlog reduction. |
| Initial SAGA progress stalled | Oldest pending order >120 seconds, 3/3 | `missing`; source alarm covers failure | Trace order → outbox/CDC → credit queue → reservation reply. |
| CDC disconnected | Expected slot inactive/missing/lost, 3/3 | `missing`; source alarm covers failure | Check connector logs and storage. Do not drop slots to silence an alert. |
| HTTP server errors | >5% 5xx with ≥20 requests in each five-minute window, 2/3 windows | `notBreaching` for zero-traffic request metrics; probe/heartbeat remain active | Inspect error categories, readiness and recent deployments. |
| Slow requests | p95 >2 seconds with ≥20 requests per five-minute window, 2/3 | `notBreaching` for no traffic; probe/heartbeat remain active | Compare service timings and resource saturation. |
| Data disk pressure | Used >85% warning, >90% critical, 3/3 | `missing`; a separate host-agent heartbeat/freshness alarm must detect agent loss | Check log growth, retained WAL and volume availability. Do not delete PostgreSQL WAL files. |
| EC2 status failure | `StatusCheckFailed > 0`, 2/3 native periods | `missing` | Inspect node status and affected workloads. No destructive automatic recovery in this scope. |

CPU saturation and retained WAL should initially be dashboard warning indicators; set paging thresholds only after recording a normal/load baseline and considering available memory/disk headroom. A changing ASG must not leave permanent alarms attached to terminated workers. Use current ASG views and stable master-node alarms, and explicitly reconcile alarms when infrastructure changes.

AWS distinguishes `breaching`, `notBreaching`, `ignore` and `missing`; choose deliberately. Metric ingestion delays and CloudWatch evaluation behaviour mean the table expresses evaluation settings, not a precise maximum detection time. Measure actual detection/delivery latency in evidence. [Missing-data semantics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html).

### 6.2 Delivery, ownership and maintenance

Route actionable ALARM and recovery/OK transitions to one SNS topic with a named primary and backup responder. The team must supply the addresses and recipients must confirm subscriptions before a delivery test. This document does not subscribe anyone or send email. Messages should include environment, signal, observed value, dashboard and runbook link, without payloads or personal data. [SNS email confirmation](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html).

Initial ownership: infrastructure responder for ingress/nodes/telemetry; owning service developer for readiness/errors; Order/Credit owner for SAGA progress; messaging owner for DLQ/CDC. Assign actual people in the GitHub tasks. Deduplicate incident handling when several alarms share a failed database or node. Do not mute missing-telemetry alarms globally.

For planned shutdowns or failure demonstrations, record environment, owner, start/end time and affected alarms; temporarily suppress only their notifications, with an explicit restoration step. Keep metrics/logs and alarm history collecting. After maintenance, verify actions are enabled and send one controlled alert/clear sequence. A disabled alarm is not a passing health check.

## 7. Security and deployment prerequisites

| Prerequisite | Required constraint |
|---|---|
| Terraform/CD permissions | Add only the planned log groups, dashboard, alarms, SNS, probe schedule/function and narrowly scoped IAM changes. Existing deployment permissions must be checked; do not assume they already permit these resources. |
| Fluent Bit AWS access | Scope log-stream creation/writes to the configured log groups. Terraform owns retention/group lifecycle. K3s does not automatically have EKS IRSA or EKS Pod Identity. |
| Node-role credential design | If the initial shipper uses the EC2 role, enforce IMDSv2 and validate node/host-agent access while blocking application-pod access to metadata credentials. Document any required host networking. A hop-limit change by itself is not an isolation design. If isolation cannot be demonstrated, stop rollout and resolve credential delivery; do not put long-lived access keys in manifests. |
| Collector Kubernetes access | Dedicated service account with read-only access to the named namespace's pods/deployments; no `exec`, Secret listing, mutation or cluster-admin. Mount only its required secret references. |
| Database and RabbitMQ access | Read-only aggregate PostgreSQL grants and RabbitMQ monitoring-only access. No message body retrieval, replay, acknowledgement, purge or write operations. Credentials are separate from application owners and never appear in telemetry. |
| Network and viewer access | Keep broker management, database and collector endpoints private. AWS viewers use scoped IAM access. Do not publish CloudWatch or RabbitMQ dashboards anonymously. |
| Host agent | Pin configuration and limit collected host metrics. Validate filesystem mapping and agent credential access without widening application access. |

Failure of telemetry must not make student requests fail: no synchronous CloudWatch calls in HTTP handlers, no unbounded telemetry buffers, and no application readiness dependency on CloudWatch. The external probe gets its own minimal role to emit the fixed namespace and write its own execution logs.

## 8. Runbooks

| Symptom | Diagnose | Recover and verify |
|---|---|---|
| Public probe fails but nodes appear healthy | Check DNS/TLS/ALB target response, then Traefik, NGINX and service readiness. Confirm exact body/status, not just a TCP connection. | Restore the failing layer; verify both public readiness and a safe user journey. |
| Queue grows or consumer count falls | Check owning service readiness/restarts, broker connectivity and `rabbitmq_consumer_failure` category. Distinguish unavailable infrastructure from invalid business events. | Restore dependency/consumer, then verify acknowledgements, queue reduction and the order's authoritative state. |
| DLQ has messages | Record queue, message/event identifiers and redacted failure reason. Determine whether deployment, schema or business state needs correction. | Follow the [recovery design](Failed-Asynchronous-Message-Recovery-Design); use bounded, audited replay only after the cause is fixed. Verify idempotency and outcome. |
| Old pending SAGA despite healthy HTTP | Follow one order/event through transaction/outbox, the expected CDC connector, main queue and reservation-result handling. Check slot progress and business state together. | Restore delivery or apply the approved recovery procedure. Do not manufacture success or blindly edit credit balances. |
| Missing metrics or logs | Compare external heartbeat, collector heartbeat, source success and Fluent Bit errors. Inspect IAM denial, buffer exhaustion, parse failure and node/collector restart. | Restore observation, identify the time gap and rerun the failing probe. Do not mark the unseen interval healthy. |
| Data disk fills | Verify mount, disk growth and retained WAL. Check connector failure before increasing capacity. | Follow a reviewed storage/recovery procedure, preserve database/broker data and verify SAGA progress after recovery. Monitoring does not replace backup/restore. |

## 9. Implementation tasks: create/link GitHub issues first

Before implementation, Claude Code should read this document, the linked recovery/testing designs and repository instructions; inspect existing issues #65, #73 and #134; then **create or update the corresponding GitHub tasks first**, avoiding duplicates. Each task must name its owner, dependency, acceptance evidence and proposed files. Do not close parent issues merely because a dashboard exists. No issues are created by this design-writing action.

| Task | Concrete scope and dependencies | Acceptance evidence |
|---|---|---|
| MON-1: Probe correctness | Fix six backend probe paths; verify expected gateway health route before tightening ALB matcher. | Dependency-outage test: readiness fails, liveness remains responsive, no probe-induced restart storm. |
| MON-2: Log shipping and credentials | Proposed `infra/k8s/observability/` manifests and Terraform observability resources; CRI parsing, node coverage, buffer/retention, least-privilege IAM and metadata isolation. | Same request/error searchable across pod restart; no application-pod AWS credential access; redaction checks pass. |
| MON-3: Request telemetry | Shared safe completion logs and request-ID propagation; gateway/service counts and raw latency EMF extraction. Depends on MON-2. | Known request/error counts match metrics; cross-replica p95 calculated from samples; no secrets/query/body leakage. |
| MON-4: Health and message collector | Ready replicas, source heartbeat, RabbitMQ queue/DLQ metrics, initial SAGA age and CDC slot snapshots. Depends on read-only credentials and MON-2. | Empty workload emits real zero; failed source emits failure, not zero; stopped consumer/connector becomes visible. |
| MON-5: External probe and alert delivery | Scheduled probe, dashboard, core alarms, SNS responders/confirmation, runbook links. Can begin alongside MON-2. | Alert and recovery reach a confirmed responder with the Admin Portal closed; cluster/collector outage is detected. |
| MON-6: Storage visibility and evidence | Data-node filesystem/memory agent, capacity view, controlled fault demonstrations and redacted evidence bundle. | Volume identity verified; documented alert timings and restoration; all pending measurements labelled honestly. |

For the remaining D4 window, make one complete vertical slice work first: **Order/Credit logs → pending/queue metrics → dashboard → alert → runbook → evidence**, together with external reachability and telemetry-heartbeat alarms. Then cover the remaining services using the same contract. Request telemetry and redaction apply to any newly shipped gateway/service logs; do not ship sensitive logs first and defer the fix.

If time runs out, report incomplete coverage explicitly rather than adding unverified screenshots or declaring #65 complete. The [D4 coordination issue #1](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/1) records **11 November 2026, 10:00 SGT** for the code/evidence cutoff. Do not treat the later demonstration as extra implementation time or assume a full additional sprint.

## 10. Verification and evidence plan

**None of these scenarios has been executed for this document.** Use an isolated test deployment or an explicitly agreed demonstration window. Record commit/image versions, environment, configured thresholds, test IDs, UTC timeline, expected/actual result and restoration checks. Link reports from the [testing design](Automated-System-Testing-and-Evidence-Design).

| Scenario | Required observable evidence | Current status |
|---|---|---|
| Request fails with a known test error | Redacted completion/error logs share request ID; request/5xx metrics match the generated workload; no body/token/query is captured. | Not executed |
| Service pod restarts | Earlier logs remain searchable; new pod logs arrive; ready replica history records the transition. | Not executed |
| Database dependency unavailable | `/ready` fails and routing adjusts; `/health` still answers where process is alive; alarm/recovery history matches timestamps. | Not executed |
| Consumer stopped with queued work | Queue/consumer metrics change; alert arrives; restoration drains work and preserves business invariants. | Not executed |
| Invalid event reaches DLQ | DLQ depth, error classification, notification and controlled recovery are linked by event ID; no unsafe blanket replay. | Not executed |
| CDC connector stops | Slot/pending-progress signals identify the interruption; restored connector progresses and the SAGA completes. | Not executed |
| Collector/log shipper stops | Heartbeat-missing alarm triggers while external checks remain independent; the graph marks the interval unknown. | Not executed |
| Public path fails | Independent scheduled check detects failure with all browser tabs closed; confirmed recipient records alert and recovery receipt. | Not executed |
| Multi-replica latency workload | Exported request samples agree with the displayed percentile for the same time window; include sample count and metric ingestion delay. | Not executed |

Evidence must include the fault trigger, dashboard/metric export, alarm history, redacted notification receipt and recovery outcome. Distinguish notification publish success from a human actually receiving and acknowledging email. Record measured time to detection and recovery; do not claim an upper bound from one test.

## 11. Rollout, rollback and cost controls

1. Review the task definitions, IAM/RBAC and retention; validate manifests/Terraform without applying changes in this documentation task.
2. Deploy to a test environment, verify one node/service, then expand log collection to all nodes. Ensure the agent fits on the existing small workers without displacing application pods.
3. Confirm raw logs, EMF extraction and missing-source behaviour before enabling alarms. Confirm recipients, test ALARM/OK delivery, then enable the production action set in an agreed window.
4. Keep all configuration in version control. Roll back agent/collector/dashboard changes independently of application releases. Remove or suppress superseded alarms deliberately; retain historical log groups/evidence during rollback.

Use standard-resolution metrics, one collector, one dashboard per environment and a fixed queue/service allowlist. Exclude routine probe/access noise, debug logs and unneeded Kubernetes labels. Cap log sizes, agent buffers and test duration; apply a short default query time window. Count custom metric series before rollout, because EMF incurs both log and custom-metric usage. Measure bytes per request and requests per day using a short representative run; project daily ingestion before enabling full completion events for all services. Emit each completion once rather than duplicating a plain log and a separate metric log. Do not sample away correctness counters or silently change the meaning of latency measurements to meet the budget. [CloudWatch billing guidance](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_billing.html).

Estimate actual Singapore-region log ingestion/storage, custom metrics, alarms, queries, Lambda/schedules, SNS and optional detailed EC2 monitoring against the **remaining** project budget. The team's total AWS allocation is not an unused observability budget. Record daily usage during the first rollout and set a budget notification. No price, current balance or live spend was verified here.

Deleting the monitoring stack must not delete databases, RabbitMQ volumes, retained logs or assessment evidence. Stopping collectors also requires disabling their expected-heartbeat alarms through the documented maintenance procedure.

## Appendix: work outside the initial D4 slice

- OpenTelemetry distributed traces across HTTP and AMQP after correlation/redaction are reliable.
- Prometheus/Grafana/Loki or a managed metrics stack if long-term PromQL dashboards and larger-scale monitoring justify the extra operations. They are not mandatory additions to this K3s project.
- Browser-based scheduled synthetic journeys with isolated test accounts; the initial external probe remains read-only and credential-free.
- Broader compensation/finalisation SAGA age metrics once durable state markers are defined and implemented; the initial pending-order metric must not be described as covering every asynchronous failure.
- Sophisticated alert grouping/on-call escalation, SLO burn-rate alerts, and long-term evidence retention policies.
- Multi-node/availability-zone stateful recovery and tested backup/restore. Observability provides detection and diagnosis, not high availability.

**Document verification:** repository sources and official reference documentation were inspected. No live AWS/Kubernetes resources, credentials, delivery channels or failure demonstrations were exercised; all new infrastructure and test outcomes remain proposed/pending.
