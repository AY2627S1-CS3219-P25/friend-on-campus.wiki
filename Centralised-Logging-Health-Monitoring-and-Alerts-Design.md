<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Compare the actual implementation, CloudWatch-first, Prometheus/Grafana hybrid and full observability stack; refresh the source baseline and define the D4 recommendation, adoption gates and OpenTelemetry scope.
Author review: <to be completed by Reallyeasy1>

Tool: Codex (model: GPT-6), date: 2026-11-08
Scope: Source-grounded proposed design for centralised logging, health monitoring, dashboards, alerts, implementation tasks and verification evidence.
Author review: <to be completed by Reallyeasy1>
-->

# Centralised Logging, Health Monitoring and Alerts Design

**Status:** Revised design proposal after comparing alternatives. **CloudWatch-first remains the D4 default; Grafana is an optional viewer, and Prometheus/OpenTelemetry adoption is gated.** No monitoring resources have been deployed or verified by this document.

**Source baseline:** [`main` at `d49e8832d1dd1b96f36c599867e645500aa3c06d`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/tree/d49e8832d1dd1b96f36c599867e645500aa3c06d), inspected 8 November 2026. Repository configuration is evidence of intended deployment, not evidence of the running AWS account.

**Related work:** [Monitoring issue #65](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/65), [health/monitoring slice #73](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/73), [DLQ alerting #134](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/134), [Failed Asynchronous Message Recovery](Failed-Asynchronous-Message-Recovery-Design), [Automated System Testing and Evidence](Automated-System-Testing-and-Evidence-Design), [Graceful Degradation and Data Durability](Graceful-Degradation-and-Data-Durability-Design).

**Quick navigation:** [Recommendation](#1-recommendation-and-scope) · [Current constraints](#21-capacity-and-storage-constraints-that-affect-the-choice) · [Comparison](#3-options-and-trade-offs) · [D4 architecture](#4-d4-architecture-and-optional-grafana-viewer) · [Alerts](#7-dashboard-and-alerts) · [Tasks](#10-implementation-tasks-createlink-github-issues-first) · [Prometheus alternative](#appendix-a-conditional-prometheus-and-grafana-implementation) · [OpenTelemetry](#appendix-b-opentelemetry-pilot-and-saga-tracing)

## 1. Recommendation and scope

The team should be able to answer four questions without opening a terminal on every EC2 instance:

1. Can a student reach the application, and can each service accept useful work?
2. Are requests slow or failing, and which service is responsible?
3. Are asynchronous operations completing, or are messages and SAGA steps stuck?
4. If something fails while nobody is watching, who receives an alert and how do they recover it?

Keep the existing deployment: **ALB → Traefik on K3s → NGINX gateway → services**, with PostgreSQL, RabbitMQ and Debezium on the existing data node. Add redacted central logs, historical metrics and unattended alert delivery around it. This is not an ECS, EKS, RDS or messaging migration.

**Recommended D4 scope:** Fluent Bit → CloudWatch Logs; a narrow read-only collector and request instrumentation → CloudWatch metrics; one operational dashboard; CloudWatch alarms → SNS; and an independent external probe. Grafana may read those same CloudWatch data sources once the required evidence works. Keep alarm evaluation outside Grafana in that configuration.

**Why this recommendation is more cautious than a tool-only comparison:** Prometheus/Grafana fits Kubernetes well and reduces bespoke infrastructure collection, but this repository does not yet establish durable monitoring storage or spare capacity. With the recorded **11 November 2026, 10:00 SGT** cutoff, introducing another stateful subsystem is additional delivery work. This is a project-specific recommendation, not a claim that CloudWatch is always cheaper or better. The comparison and promotion gates below make the alternative concrete.

Distinguish three statuses throughout: the existing application is implemented; the earlier CloudWatch design was a proposal; the Prometheus/Grafana/OpenTelemetry alternatives are also proposals. Publishing documentation did not install either stack. A live preflight must identify any manually deployed resources before implementation.

The design separates **logs** (what happened), **metrics** (how much and how often), **dashboards** (current and historical state), and **alerts** (when someone must act). A green process health check does not prove that an order's credit reservation completed.

## 2. What already exists, and what is missing

| Area | Verified repository behaviour | Consequence for this design |
|---|---|---|
| Deployment | Terraform defaults to one K3s master/data EC2 instance and a worker ASG with desired/minimum 2, maximum 3. Stateful deployments have one replica pinned to the data node. [Infrastructure defaults](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/terraform/variables.tf), [stateful manifests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/k8s/03-stateful-data.yaml) | Monitor both workers and the data node. Monitoring detects the data-node failure; it does not remove this single point of failure. |
| Ingress | ALB targets node port 80, Traefik routes to NGINX, and NGINX `/health` returns a static 200. ALB health checks accept 200, 301, 302 and 404. [ALB](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/terraform/alb.tf), [Ingress](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/k8s/06-ingress.yaml), [gateway](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/gateway/nginx.conf) | ALB target health alone is insufficient. Correct the expected health response and add application-level probes. |
| Service health | Six backends expose `/health` and `/ready`; dependency checks differ by service. Order/Credit readiness includes the consumer and database. Notification/Chat readiness includes consumer state and store connectivity. | Preserve useful dependency checks. Add business-progress signals separately. |
| Kubernetes probe wiring | User/Supplier/Notification/Chat use `/ready` for both probes. Order/Credit use `/health` for both. [Stateless manifests](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/k8s/04-stateless-services.yaml) | Fix liveness/readiness wiring before using Ready replica counts as evidence of dependency health. |
| Admin health dashboard | Polls all six services every 15 seconds while the health page is active; also offers manual refresh. Its latency is the elapsed time for health/readiness probes, not application p95. [Health API](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/apps/admin-portal/src/api/health.ts), [polling](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/apps/admin-portal/src/App.tsx) | Retain this quick operational view. Add history and automatic alerts that work with the browser closed. |
| Logs | Mixed console text and JSON. User Service generates a request ID/header, but its HTTP completion log does not include that ID. Shared messaging emits JSON `rabbitmq_consumer_failure` events. [Request logger](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/services/user-service/src/http/request-logger.ts), [logger](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/services/user-service/src/utils/logger.ts), [messaging](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/packages/messaging/src/index.ts) | Collect existing output, then standardise the small set of events needed for diagnosis and measurements. |
| RabbitMQ | Uses the management image; HTTP management endpoint is available inside Kubernetes. No Prometheus plugin is established by the inspected configuration. | CloudWatch default: bounded read-only management snapshots. Prometheus alternative: explicitly enable the official plugin and private per-queue scraping. |
| Metrics and permissions | HPA CPU targets exist. No CloudWatch log shipper, collector, dashboard/alert resources, Prometheus/Grafana/OpenTelemetry deployment or node CloudWatch telemetry permissions were found in the inspected manifests/Terraform. [HPA](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/k8s/07-hpa.yaml), [IAM](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/terraform/iam.tf) | All collection agents, credentials, CloudWatch resources and alert delivery below are **proposed prerequisites**, not existing capabilities. HPA metrics are not a historical monitoring system. |

### 2.1 Capacity and storage constraints that affect the choice

The fresh `main` baseline changes student UI/UAT code, but the infrastructure, backend, gateway and Admin Portal files used in this assessment are unchanged from the earlier inspection.

| Current source fact | Effect on the decision |
|---|---|
| One `t3.medium` control/data node; two baseline `t3.small` workers, ASG maximum three | Monitoring shares a small resource pool with the application. More desired replicas do not prove memory headroom. |
| Worker root disks are 20 GiB and deleted on instance termination | A Prometheus data directory on a worker root disk can disappear during ASG replacement. A StatefulSet or PVC name does not fix its underlying storage lifecycle. |
| One explicit 25 Gi `hostPath` PV, pinned to the data node and shared by PostgreSQL, RabbitMQ and CDC subdirectories | Do not silently add the Prometheus TSDB to the application's data volume. It would compete for disk and share its failure domain. |
| No EBS CSI or dedicated monitoring PV configuration was found | Portable/durable monitoring storage is unproven. Even if K3s local-path provisioning is available, node-local data is not automatically moved to another EC2 instance. |
| Worker ASG uses average CPU targeting, with scale-in enabled | Additional monitoring memory pressure does not itself trigger this CPU scaling policy. |

Sources: [EC2/ASG lifecycle](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/terraform/ec2.tf), [storage](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/k8s/02-storage.yaml), [stateful workloads](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/k8s/03-stateful-data.yaml), and [K3s local storage](https://docs.k3s.io/add-ons/storage).

Calculated application resource declarations at the baseline are:

| Placement | CPU requests / limits | Memory requests / limits |
|---|---|---|
| Data-node applications | 750m / 3,300m | 1,536 Mi / 4,096 Mi |
| All baseline worker applications combined | 1,550m / 7,600m | 1,984 Mi / 6,016 Mi |

These totals exclude K3s, the OS and other system workloads. `t3.medium` has 2 vCPU/4 GiB; each `t3.small` has 2 vCPU/2 GiB. Declared limits overcommit the baseline workers' combined physical RAM; that is **not a measurement of actual usage**. Record allocatable capacity, requests, observed peaks and HPA headroom before adding agents or a monitoring backend. Sources: [backend declarations](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/k8s/04-stateless-services.yaml), [frontend/gateway declarations](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/infra/k8s/05-frontends-gateway.yaml), [AWS T3 specifications](https://aws.amazon.com/ec2/instance-types/t3/).

## 3. Options and trade-offs

### 3.1 Separate the roles before comparing products

| Component | Responsibility | What it does not establish by itself |
|---|---|---|
| OpenTelemetry SDK/instrumentation | Generate telemetry from application operations; propagate supported trace context | Durable telemetry storage, dashboards or a fully connected CDC/SAGA trace |
| OpenTelemetry Collector | Receive, process and export telemetry | A historical query/storage backend |
| Prometheus | Scrape, store and query metrics; evaluate alert rules | Central log storage or trace storage |
| Grafana | Query data sources and render dashboards; optionally evaluate its own alert rules | Storage for the application's underlying logs, metrics and traces |
| Alertmanager | Group, silence and route Prometheus alerts | Detection when its own entire monitoring system is unavailable |
| CloudWatch Logs / Loki | Log storage and queries | Financial reconciliation or end-to-end tracing |
| Tempo / another trace backend | Trace storage and queries | Correct application behaviour or automatic propagation through every boundary |

OpenTelemetry is compatible with either an AWS-focused or a Prometheus/Grafana design; it does not force one backend. [OpenTelemetry responsibilities](https://opentelemetry.io/docs/what-is-opentelemetry/), [Collector](https://opentelemetry.io/docs/collector/), [Prometheus overview](https://prometheus.io/docs/introduction/overview/), [Grafana overview](https://grafana.com/docs/grafana/latest/introduction/).

### 3.2 Comparison against the actual starting point

In this table **hybrid** means Prometheus + Grafana + Alertmanager for application metrics, with CloudWatch logs and independent AWS/external checks retained. **Full stack** adds OpenTelemetry collection, Loki and a trace backend such as Tempo; it still needs independent outage detection.

| Criterion | Existing implementation only | CloudWatch-first | Prometheus/Grafana hybrid | Full log/metric/trace stack |
|---|---|---|---|---|
| Requested deliverable | Incomplete: browser health view and local logs | Can meet central logs, history and alerts | Can meet the same requirements | Can meet them, plus deeper trace analysis |
| New backend operations | None | AWS manages telemetry storage | Team operates a metrics database, UI and alert router | Team operates additional log/trace storage too |
| Custom collection | Current gaps remain | Small queue/business collector and request instrumentation | Standard Kubernetes/RabbitMQ exporters; business metrics still custom | Exporters plus trace/log integration and context propagation |
| Cluster outage | Browser/local diagnostics may disappear | Ingested data and external alarms remain outside K3s | In-cluster metric queries/alerts can fail; retained AWS path remains | Same risk unless backends run independently |
| Resources | Existing cost only, but insufficient coverage | Log agents, small collector and host metrics agent | Adds Prometheus, exporters, Grafana and Alertmanager | Largest component and storage footprint |
| Portability | Application-specific diagnostics | CloudWatch metric/query/alarm definitions are AWS-specific | Prometheus metrics, PromQL and dashboards are reusable | Portable instrumentation and more reusable tooling |
| Cost drivers | Operational blind spots | Logs, metric series, queries, alarms and probe execution | Retained AWS costs plus compute/disk and maintenance | Additional log/trace ingestion, storage and maintenance |
| D4 disposition | Not sufficient alone | **Default execution path** | **Conditional alternative after gates** | **Outside the required D4 scope** |

CloudWatch's advantage here is avoiding a new local time-series database before the deadline. Its disadvantage is real: IAM setup, collector code and CloudWatch-specific configuration are still work, and verbose logs/custom metrics can become expensive. The recommendation does not assume those prerequisites already exist.

Prometheus/Grafana has a strong tooling advantage: RabbitMQ 3.13 ships a Prometheus plugin and maintained dashboards, while Kubernetes exporters avoid custom polling for many infrastructure signals. It becomes more attractive when the team has operational familiarity, measured headroom and a tested storage plan. Its local database is not replicated automatically; Prometheus explicitly does not support NFS/EFS for the TSDB. A Helm chart does not remove that responsibility. [RabbitMQ monitoring](https://www.rabbitmq.com/docs/3.13/prometheus), [Prometheus storage](https://prometheus.io/docs/prometheus/latest/storage/).

### 3.3 Decision rule and promotion gates

Proceed with the CloudWatch-first slice unless the implementation owner demonstrates **all** of the following before switching the required work to the hybrid:

1. A named owner, working platform permissions and enough implementation/review/evidence time before the D4 cutoff. Team familiarity must be demonstrated by a working slice, not assumed from the availability of a chart.
2. Measured CPU/memory/disk headroom under the intended test workload, including exporter/series overhead and room for application scaling.
3. A reviewed monitoring placement and storage lifecycle, with history retained through the claimed restart/node-replacement scenario, explicit retention and restore/evidence-export procedures. Avoid the ASG root disk and the shared application data volume as implicit defaults.
4. Private scrape endpoints, scoped RBAC/IAM and configuration reproduced from version control. Scrape each application replica independently.
5. A known failure triggers a real notification and a resolved notification; missing telemetry is distinguished from healthy zero values.
6. Independent checks detect application reachability failure **and** monitoring-path failure. A Prometheus Watchdog message sent to SNS is not a dead-man monitor: SNS does not automatically alert when expected messages stop.

The implementation task records the selected option and evidence for its gates. A proposed timebox is one short integration session before wider instrumentation; stop exploring a second stack if its prerequisites threaten the required delivery. Do not build two incomplete alerting platforms. If AWS permissions are also unavailable, record that blocker and select a demonstrably accessible alternative; do not label either untested option complete.

Grafana over CloudWatch is a smaller optional step: it changes the viewing interface without requiring Prometheus storage or moving alarm ownership. It is still extra deployment/authentication work. An isolated Prometheus demo with disposable history is acceptable when labelled as such, but it is not durable operational monitoring.

```mermaid
flowchart TD
    Start["D4 monitoring decision"] --> Gates{"Hybrid gates demonstrated?"}
    Gates -->|"No"| CW["CloudWatch-first slice"]
    Gates -->|"Yes, within delivery window"| Hybrid["Prometheus and Grafana hybrid"]
    CW -.-> Viewer["Optional Grafana viewer"]
    CW --> Evidence["Failure, alert, recovery evidence"]
    Hybrid --> Evidence
    Viewer --> Evidence
    Evidence --> Later["Optional tracing after core evidence"]
    classDef primary fill:#eaf2ff,stroke:#3266a8,color:#152a43
    classDef gate fill:#fff2e4,stroke:#b77624,color:#51330d
    classDef done fill:#eef8f2,stroke:#38835a,color:#193b29
    class CW,Hybrid primary
    class Gates,Viewer,Later gate
    class Evidence done
```

## 4. D4 architecture and optional Grafana viewer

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
    Metrics --> Dash["CloudWatch dashboard"]
    Metrics -.-> Grafana["Optional Grafana viewer"]
    Logs -.-> Grafana
    Metrics --> Alarm["CloudWatch alarms"]
    Alarm --> Notify["SNS email to named responders"]
```

Solid arrows show the D4 default. Dashed arrows show optional Grafana queries; Grafana is not required for alert delivery. The diagram shows monitoring relationships, not a replacement for application routing. Fluent Bit, the collector, the external probe, IAM changes, dashboard, alarms and SNS subscriptions are new work. CloudWatch remains outside the cluster so existing telemetry is still readable when K3s fails.

### 4.1 Centralised logs

Deploy one pinned Fluent Bit image as a DaemonSet, with placement covering **every worker and the master/data node**. K3s uses containerd: tail `/var/log/containers/*.log`, mount the referenced `/var/log/pods` read-only, and use CRI-aware parsing. Do not copy a Docker-only parser configuration. AWS documents the DaemonSet pattern; its EKS examples must be adapted to this self-managed K3s installation. [AWS Fluent Bit setup](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-setup-logs-FluentBit.html), [Fluent Bit container parsing](https://docs.fluentbit.io/manual/pipeline/inputs/tail).

Start with two Terraform-managed **Standard** log groups: `/foc/<environment>/application` and `/foc/<environment>/infrastructure`. Use service/pod/container identifiers in log streams or log fields. Collect backends, gateway, PostgreSQL, RabbitMQ, Debezium, and the monitoring agents; add narrowly selected K3s host journal logs only if needed for node diagnosis. Avoid shipping the same file twice.

Set **30-day retention** explicitly and retain selected, redacted assessment evidence separately. This is a proposed retention period, not a claim about an existing policy. Pre-create groups so the runtime does not need unrestricted group creation/deletion permissions.

Keep tail offsets and a bounded filesystem buffer on the node root disk, separate from `/var/foc-data`. Initial limits to validate: 100 MiB memory and 200 MiB buffered output per node, plus explicit CPU/memory requests and limits. Test the pinned Fluent Bit version's actual behaviour at the buffer limit: observable dropped records are preferable to filling the database disk. Track retries/dropped records, cap individual log-event size and configure Kubernetes log rotation. A pod restart should resume from the checkpoint; node loss or prolonged output failure can still lose unshipped logs. This is not an audit-grade exactly-once transport. [Fluent Bit buffering](https://docs.fluentbit.io/manual/administration/buffering-and-storage).

### 4.2 Small internal collector

Add one small Deployment that samples every 60 seconds. It must have request deadlines, bounded concurrency, a database statement timeout, and no overlapping sampling cycles. It reads:

- Kubernetes deployment desired/ready replica counts for the known service allowlist.
- RabbitMQ management snapshots for the known main queues and DLQs: ready/unacknowledged messages and consumer counts. Include retries according to the actual recovery topology; do not invent retry queues absent from that topology.
- PostgreSQL aggregate data: number and oldest age of orders still in `PENDING`, and the known Debezium logical slots' state/retained WAL.

Emit CloudWatch Embedded Metric Format (EMF) JSON to stdout; Fluent Bit forwards it. The collector therefore needs Kubernetes/RabbitMQ/database read credentials, **not AWS write credentials**. Validate that Fluent Bit preserves `_aws` and metric fields at the JSON root; a nested or escaped JSON string is a log, not a successfully extracted metric. [EMF specification](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format_Specification.html).

Emit `CollectorHeartbeat=1` for each completed cycle, plus `SourceScrapeSuccess=0/1` for every expected source. On a failed read, omit that source's measurements; never publish fabricated zero backlog, zero latency or zero pending orders. Heartbeat via this path detects failure of the collector or its own node's shipping path. It does not prove that every Fluent Bit DaemonSet instance is delivering logs. Keep source failures distinct so a healthy Kubernetes read does not hide failed RabbitMQ collection.

MON-2 must verify a periodic canary log from each current node. To claim automated cluster-wide shipping coverage, add a freshness check against the current node inventory and reconcile node replacements; keep node identifiers in log records and publish only bounded aggregate missing-node signals. Until that check exists, explicitly label other-node log-delivery monitoring as a gap rather than treating one collector heartbeat as complete coverage.

Use a RabbitMQ monitoring-only account with no configure, publish or consume permission. The management API can provide basic snapshots; long-term storage and alerts come from CloudWatch here. Read only metadata for the required queues; deny message retrieval/consumption, including management API message-get operations. Do not collect message bodies or application authentication tokens. [RabbitMQ monitoring permissions](https://www.rabbitmq.com/docs/management#monitoring-only-read-only-access), [HTTP API](https://www.rabbitmq.com/docs/http-api-reference).

Use a dedicated PostgreSQL read role and narrowly granted aggregate views/functions. Do not use application administrator or replication credentials. Query plans and timeout behaviour must be checked on representative data; adding an index is a separate reviewed change if the existing `status` index is insufficient.

### 4.3 Independent external probe

Propose a scheduled Lambda, triggered once per minute by EventBridge, **outside K3s**. It checks the configured public gateway `/health` for the expected 200/body and the six existing `/api/health/<service>/ready` routes for the expected status/body. Use parallel bounded requests, no user credentials and no writes. A working NGINX page is not sufficient if Order readiness fails.

The probe emits separate gateway/per-service success and latency metrics directly to CloudWatch and a heartbeat even when HTTP checks fail. Configure Lambda timeout, Errors/Throttles visibility and an alarm on a missing probe heartbeat. No VPC attachment is required to reach a public ALB. AWS execution permissions and deployment wiring are prerequisites.

The existing public readiness routes can reveal dependency status. Before rollout, review their response bodies and expose only a minimal ready/not-ready result externally; keep diagnostic details private. If endpoints are restricted, provide a minimal authenticated probe endpoint or appropriate private access; do not expose richer diagnostics publicly to make monitoring easier. The current HTTP/optional-HTTPS configuration needs its own HTTPS completion task. Monitoring an HTTP URL confirms reachability only; it does not make tokens or traffic secure. After HTTPS is configured, validate the certificate and redirect policy rather than silently disabling certificate validation.

### 4.4 Host capacity

Use native ALB metrics and EC2 CPU/status-check metrics first. EC2 basic CPU monitoring is normally five-minute; choose alarm periods matching the actual configured interval. Do not claim one-minute CPU data unless detailed monitoring is enabled. Memory and filesystem fullness require an agent; they are not supplied by ordinary EC2 CPU/network metrics. [EC2 metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html), [CloudWatch agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html).

For the single data node, add a narrowly configured host CloudWatch agent for root and `/var/foc-data` filesystem usage and memory. Monitor the filesystem actually mounted at `/var/foc-data`; a mount failure must not silently report the empty root-directory substitute as healthy data storage. This agent/configuration is additional work. Worker memory/filesystem coverage can follow if time permits. Display native host identifiers where AWS requires them; custom application dimensions remain bounded as described below.

### 4.5 Optional Grafana without replacing CloudWatch

Grafana's built-in CloudWatch data source can query both metrics and logs. Configure one restricted viewer instance only after the core collection and alert evidence works. Keep CloudWatch dashboards as a fallback and CloudWatch as the sole D4 alarm evaluator. [Supported data source capabilities](https://grafana.com/docs/grafana/latest/datasources/aws-cloudwatch/).

Provision dashboards and data-source definitions from version-controlled configuration, with credentials held separately. Do not call Grafana entirely stateless: its users, preferences and other database state need persistence or an explicit reconstruction procedure. For a small provisioned viewer, document exactly which state survives recreation and which is disposable. No important alert rule or silence should depend on that disposable state. [Grafana provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/).

Keep access private or behind authenticated HTTPS; no anonymous dashboard containing student/system data. Give its AWS identity only the required read/query permissions. Grafana OSS viewers can generally query accessible data sources beyond the panels displayed to them, so a restricted dashboard is not a substitute for restricting the underlying IAM scope and audience. Avoid a broad node role becoming available to every application pod. [CloudWatch permissions](https://grafana.com/docs/grafana/latest/datasources/aws-cloudwatch/configure/), [Grafana data-source access](https://grafana.com/docs/grafana/latest/administration/data-source-management/).

## 5. Health has three different meanings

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

## 6. Logging and metric contracts

### 6.1 Safe diagnostic logs

Use one JSON event per line, retaining existing useful messaging fields. The minimum shared fields are timestamp, level, environment, service, event and request ID when available. HTTP completion adds method, a route template, status code and duration in milliseconds. Error events add a bounded error code/category and sanitized diagnostic message. SAGA/consumer events add existing `eventId`, `orderId`, queue, attempt/delivery count and outcome where known.

At the public gateway generate a canonical request ID and forward it internally; services reuse a validated trusted ID and generate one when called without it. Include it in response/error/completion logs. Do not accept unbounded client strings as trusted identifiers. For asynchronous events, use the existing event/order identifiers first; any cross-service metadata/schema change belongs in a separate reviewed contract task.

Never log Authorization, cookies, passwords, connection strings, JWTs, refresh tokens, request/response bodies, chat text, contact notes, exact locations or email addresses. Do not log raw request URLs/query strings. Audit NGINX access logs as well as application logs: redacting Express logs alone leaves query-string leakage possible upstream. IDs are diagnostic pseudonymous data, still access-controlled and retention-limited. Redact before upload; CloudWatch encryption does not undo disclosure to log readers.

### 6.2 Metrics and aggregation

For the selected CloudWatch-first path, use custom namespace **`FriendOnCampus`**. These names remain compatible with the companion recovery/testing designs. If the hybrid is later selected, use the semantic mapping in Appendix A and update the affected contracts in the same change; do not emit both backends by default. The application metric dimension sets are `Environment, Service`, and for queue metrics `Environment, Service, Queue`. Values come from an allowlist of deployed services and queues. Request IDs, event IDs, order IDs, user IDs, URLs, pod names and exception strings belong in logs, not these metric dimensions. Native AWS metrics retain AWS-defined dimensions.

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

Do **not** call `outbox_events.status='PENDING'` the CDC backlog: Debezium streams WAL and does not mark that row `SENT`. Do not infer an exact oldest-message age from queue depth or consume a message merely to inspect it. Retained WAL measures storage pressure, not user-visible event latency; `confirmed_flush_lsn` advancement is a connector signal, not proof that a downstream consumer committed. Use these alongside business age and delivery tests. [Outbox schema](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/services/order-service/prisma/schema.prisma), [Debezium configuration](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/docker/debezium/application.properties), [PostgreSQL slot definitions](https://www.postgresql.org/docs/16/view-pg-replication-slots.html).

## 7. Dashboard and alerts

Create one dashboard per environment with four sections. Show UTC timestamps, the environment, metric period and a last-successful-observation indicator. A missing series is **unknown**, not green.

| Dashboard section | Contents |
|---|---|
| Student impact | External success by service, ready/desired replicas, gateway request rate, 5xx percentage, request p95 and request sample count. |
| Asynchronous progress | Pending order count/oldest age, main queue ready/unacked/consumer counts, DLQ depth, CDC slot state/retained WAL. |
| Capacity and infrastructure | ALB target health, EC2 status/CPU/CPU credits where relevant, data filesystem usage, memory when agent-enabled, pod restart/availability observations. |
| Diagnosis and telemetry health | Collector/source/probe heartbeat, log-delivery errors, time-bounded Logs Insights links for request/order/event IDs, current alarm state and runbook links. |

Keep the existing Admin Portal health page. Link to the operational dashboard for authorized AWS users rather than putting AWS credentials or a public dashboard into the application. A dashboard screenshot alone is not evidence of automated alert delivery.

### 7.1 Initial alarm settings

These are **proposed starting thresholds**, to be calibrated with the test baseline. They are not existing acceptance criteria or measured service-level guarantees. Unless noted, use 60-second periods. “2/3” means two breaching samples out of three evaluation periods, not a guaranteed delivery deadline.

| Alarm | Proposed threshold/window | Missing data | First action |
|---|---|---|---|
| Public/service probe failure | `ExternalProbeSuccess < 1`, 2/3 | `breaching` | Check independent probe execution, then ingress/service readiness. |
| Probe heartbeat absent | No expected heartbeat, 3/3 | `breaching` | Check schedule, Lambda errors/throttles, execution role and metric permissions. |
| Collector shipping path absent | Heartbeat absent, 3/3 | `breaching` | Check collector pod, Fluent Bit, node IAM and CloudWatch ingestion. |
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

### 7.2 Delivery, ownership and maintenance

For the D4 default, CloudWatch alone owns these alarm rules. Do not duplicate them in Grafana Alerting. Route actionable ALARM and recovery/OK transitions to one SNS topic with a named primary and backup responder. The team must supply the addresses and recipients must confirm subscriptions before a delivery test. This document does not subscribe anyone or send email. Messages should include environment, signal, observed value, dashboard and runbook link, without payloads or personal data. [SNS email confirmation](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html).

Initial ownership: infrastructure responder for ingress/nodes/telemetry; owning service developer for readiness/errors; Order/Credit owner for SAGA progress; messaging owner for DLQ/CDC. Assign actual people in the GitHub tasks. Deduplicate incident handling when several alarms share a failed database or node. Do not mute missing-telemetry alarms globally.

For planned shutdowns or failure demonstrations, record environment, owner, start/end time and affected alarms; temporarily suppress only their notifications, with an explicit restoration step. Keep metrics/logs and alarm history collecting. After maintenance, verify actions are enabled and send one controlled alert/clear sequence. A disabled alarm is not a passing health check.

## 8. Security and deployment prerequisites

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

## 9. Runbooks

| Symptom | Diagnose | Recover and verify |
|---|---|---|
| Public probe fails but nodes appear healthy | Check DNS/TLS/ALB target response, then Traefik, NGINX and service readiness. Confirm exact body/status, not just a TCP connection. | Restore the failing layer; verify both public readiness and a safe user journey. |
| Queue grows or consumer count falls | Check owning service readiness/restarts, broker connectivity and `rabbitmq_consumer_failure` category. Distinguish unavailable infrastructure from invalid business events. | Restore dependency/consumer, then verify acknowledgements, queue reduction and the order's authoritative state. |
| DLQ has messages | Record queue, message/event identifiers and redacted failure reason. Determine whether deployment, schema or business state needs correction. | Follow the [recovery design](Failed-Asynchronous-Message-Recovery-Design); use bounded, audited replay only after the cause is fixed. Verify idempotency and outcome. |
| Old pending SAGA despite healthy HTTP | Follow one order/event through transaction/outbox, the expected CDC connector, main queue and reservation-result handling. Check slot progress and business state together. | Restore delivery or apply the approved recovery procedure. Do not manufacture success or blindly edit credit balances. |
| Missing metrics or logs | Compare external heartbeat, collector heartbeat, source success and Fluent Bit errors. Inspect IAM denial, buffer exhaustion, parse failure and node/collector restart. | Restore observation, identify the time gap and rerun the failing probe. Do not mark the unseen interval healthy. |
| Data disk fills | Verify mount, disk growth and retained WAL. Check connector failure before increasing capacity. | Follow a reviewed storage/recovery procedure, preserve database/broker data and verify SAGA progress after recovery. Monitoring does not replace backup/restore. |

## 10. Implementation tasks: create/link GitHub issues first

Before implementation, Claude Code should read this document, the linked recovery/testing designs and repository instructions; inspect existing issues #65, #73 and #134; then **create or update the corresponding GitHub tasks first**, avoiding duplicates. Each task must name its owner, dependency, acceptance evidence and proposed files. Do not close parent issues merely because a dashboard exists. No issues are created by this design-writing action.

| Task | Concrete scope and dependencies | Acceptance evidence |
|---|---|---|
| MON-0: Select and prove the delivery path | Compare the actual deployment/IAM/headroom with section 3; record the chosen option and owner before adding dependencies. CloudWatch-first is the default, not a claim of deployed capability. | Working prerequisites and one bounded collection/notification slice; hybrid requires all promotion gates. |
| MON-1: Probe correctness | Fix six backend probe paths; verify expected gateway health route before tightening ALB matcher. | Dependency-outage test: readiness fails, liveness remains responsive, no probe-induced restart storm. |
| MON-2: Log shipping and credentials | Proposed `infra/k8s/observability/` manifests and Terraform observability resources; CRI parsing, node coverage, buffer/retention, least-privilege IAM and metadata isolation. | Same request/error searchable across pod restart; canaries arrive from every current node; freshness coverage is explicit; no application-pod AWS credential access; redaction checks pass. |
| MON-3: Request telemetry | Shared safe completion logs and request-ID propagation; gateway/service counts and raw latency EMF extraction. Depends on MON-2. | Known request/error counts match metrics; cross-replica p95 calculated from samples; no secrets/query/body leakage. |
| MON-4: Health and message collector | Ready replicas, source heartbeat, RabbitMQ queue/DLQ metrics, initial SAGA age and CDC slot snapshots. Depends on read-only credentials and MON-2. | Empty workload emits real zero; failed source emits failure, not zero; stopped consumer/connector becomes visible. |
| MON-5: External probe and alert delivery | Scheduled probe, dashboard, core alarms, SNS responders/confirmation, runbook links. Can begin alongside MON-2. | Alert and recovery reach a confirmed responder with the Admin Portal closed; cluster/collector outage is detected. |
| MON-6: Storage visibility and evidence | Data-node filesystem/memory agent, capacity view, controlled fault demonstrations and redacted evidence bundle. | Volume identity verified; documented alert timings and restoration; all pending measurements labelled honestly. |

Optional task **MON-7** may add the provisioned Grafana viewer after MON-2–6 evidence is complete. Track Prometheus storage/exporters/Alertmanager adoption and OpenTelemetry tracing as separate follow-up issues using the appendix gates. They are not hidden dependencies of MON-1–6, and those issues must not be closed solely because a Helm install succeeds.

For the remaining D4 window, make one complete vertical slice work first: **Order/Credit logs → pending/queue metrics → dashboard → alert → runbook → evidence**, together with external reachability and telemetry-heartbeat alarms. Then cover the remaining services using the same contract. Request telemetry and redaction apply to any newly shipped gateway/service logs; do not ship sensitive logs first and defer the fix.

If time runs out, report incomplete coverage explicitly rather than adding unverified screenshots or declaring #65 complete. The [D4 coordination issue #1](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/1) records **11 November 2026, 10:00 SGT** for the code/evidence cutoff. Do not treat the later demonstration as extra implementation time or assume a full additional sprint.

## 11. Verification and evidence plan

**None of these scenarios has been executed for this document.** Use an isolated test deployment or an explicitly agreed demonstration window. Record commit/image versions, environment, configured thresholds, test IDs, UTC timeline, expected/actual result and restoration checks. Link reports from the [testing design](Automated-System-Testing-and-Evidence-Design).

| Scenario | Required observable evidence | Current status |
|---|---|---|
| Request fails with a known test error | Redacted completion/error logs share request ID; request/5xx metrics match the generated workload; no body/token/query is captured. | Not executed |
| Service pod restarts | Earlier logs remain searchable; new pod logs arrive; ready replica history records the transition. | Not executed |
| Database dependency unavailable | `/ready` fails and routing adjusts; `/health` still answers where process is alive; alarm/recovery history matches timestamps. | Not executed |
| Consumer stopped with queued work | Queue/consumer metrics change; alert arrives; restoration drains work and preserves business invariants. | Not executed |
| Invalid event reaches DLQ | DLQ depth, error classification, notification and controlled recovery are linked by event ID; no unsafe blanket replay. | Not executed |
| CDC connector stops | Slot/pending-progress signals identify the interruption; restored connector progresses and the SAGA completes. | Not executed |
| Collector or a node log shipper stops | Collector-path failure triggers its heartbeat alarm. Test another worker separately: only a verified per-node freshness check can claim detection there. External checks remain independent; missing intervals are unknown. | Not executed |
| Public path fails | Independent scheduled check detects failure with all browser tabs closed; confirmed recipient records alert and recovery receipt. | Not executed |
| Optional Grafana is recreated or stopped | Provisioned views can be reconstructed as documented; CloudWatch collection and alert delivery continue independently. | Not executed / optional |
| Hybrid restart or node replacement, if selected | Claimed metric retention survives the tested storage lifecycle; each pod is scraped; independent monitoring-failure detection works. | Not executed / gated |
| Optional OTel trace pilot | A known HTTP/database operation has correct parentage and timings; redaction/sampling are recorded; uninstrumented CDC boundaries are labelled. | Not executed / optional |
| Multi-replica latency workload | Exported request samples agree with the displayed percentile for the same time window; include sample count and metric ingestion delay. | Not executed |

Evidence must include the fault trigger, dashboard/metric export, alarm history, redacted notification receipt and recovery outcome. Distinguish notification publish success from a human actually receiving and acknowledging email. Record measured time to detection and recovery; do not claim an upper bound from one test.

## 12. Rollout, rollback and cost controls

1. Review the task definitions, IAM/RBAC and retention; validate manifests/Terraform without applying changes in this documentation task.
2. Deploy to a test environment, verify one node/service, then expand log collection to all nodes. Ensure the agent fits on the existing small workers without displacing application pods.
3. Confirm raw logs, EMF extraction and missing-source behaviour before enabling alarms. Confirm recipients, test ALARM/OK delivery, then enable the production action set in an agreed window.
4. Keep all configuration in version control. Roll back agent/collector/dashboard changes independently of application releases. Remove or suppress superseded alarms deliberately; retain historical log groups/evidence during rollback.

Use standard-resolution metrics, one collector, one dashboard per environment and a fixed queue/service allowlist. Exclude routine probe/access noise, debug logs and unneeded Kubernetes labels. Cap log sizes, agent buffers and test duration; apply a short default query time window. Count custom metric series before rollout, because EMF incurs both log and custom-metric usage. Measure bytes per request and requests per day using a short representative run; project daily ingestion before enabling full completion events for all services. Emit each completion once rather than duplicating a plain log and a separate metric log. Do not sample away correctness counters or silently change the meaning of latency measurements to meet the budget. [CloudWatch billing guidance](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_billing.html).

Estimate actual Singapore-region log ingestion/storage, custom metrics, alarms, queries, Lambda/schedules, SNS and optional detailed EC2 monitoring against the **remaining** project budget. The team's total AWS allocation is not an unused observability budget. Record daily usage during the first rollout and set a budget notification. No price, current balance or live spend was verified here.

Deleting the monitoring stack must not delete databases, RabbitMQ volumes, retained logs or assessment evidence. Stopping collectors also requires disabling their expected-heartbeat alarms through the documented maintenance procedure.

### 12.1 Compare total cost using measured quantities

Do not equate open-source licensing with zero cost, or assume CloudWatch is cheaper without a workload estimate. Compare the same retention, coverage and traffic for each option:

| Option | Quantities to estimate before choosing |
|---|---|
| CloudWatch-first | Daily ingested log bytes, stored GB-days, custom metric series, query volume, alarms, scheduled probe execution and notifications |
| Prometheus/Grafana hybrid | Retained AWS usage plus incremental compute/resize hours, TSDB volume/backup storage, active series, scrape frequency and operational ownership |
| Full stack | Hybrid quantities plus log/trace backend ingestion, storage, sampling and additional failure/upgrade work |

Do not charge the full existing EC2 fleet twice when comparing incremental cost. Existing spare resources still have an opportunity cost if monitoring displaces services or prevents their scaling. Record implementation/maintenance effort separately from the AWS bill, and use current Singapore-region prices only at the time an implementation estimate is produced. No current prices, balance or live resource usage were verified for this design.

## Appendix A. Conditional Prometheus and Grafana implementation

This is a concrete alternative, **not additional mandatory D4 scope**. Adopt it only after section 3's gates pass. Keep CloudWatch log storage and independent external/AWS checks initially; do not introduce Loki merely to make the products match.

```mermaid
flowchart TD
    Targets["Service pods and infrastructure exporters"] -->|"Per-target scrape"| Prom["Prometheus with tested storage"]
    Prom --> Grafana["Grafana dashboards"]
    Logs["CloudWatch logs and AWS metrics"] --> Grafana
    Prom --> AM["Alertmanager"]
    AM --> SNS["SNS notification topic"]
    Outside["Independent probes and telemetry watchdog"] --> CW["CloudWatch alarms"]
    CW --> SNS
    SNS --> Team["Confirmed responders"]
    classDef collect fill:#eaf2ff,stroke:#3266a8,color:#152a43
    classDef external fill:#eef8f2,stroke:#38835a,color:#193b29
    class Prom,Grafana,AM collect
    class Logs,Outside,CW,SNS,Team external
```

### A.1 Components and storage

- Evaluate a pinned, K3s-compatible `kube-prometheus-stack` release for Prometheus, Grafana, Alertmanager, kube-state-metrics and node-exporter. Configure it for the actual installed K3s version; the existing unpinned installer is not proof that every chart version/default target works. Disable unavailable control-plane/etcd scrape targets deliberately rather than hiding all failed targets. The chart does not automatically solve storage or install a blackbox exporter. [Chart scope](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/README.md).
- Record the selected storage backend, node/AZ placement, attachment/recovery procedure, disk headroom and backups. An EC2-attached block volume plus a reviewed lifecycle is one option; a managed metrics backend is another separate cost/IAM decision. Do not assume either already exists. Local Prometheus storage is not replicated, and EFS/NFS is not a supported TSDB shortcut.
- Set retention time and size below the actual volume capacity, leaving WAL/compaction headroom; test pod restart and the specific node-replacement claim. Export assessment evidence independently of dashboard retention. Keep monitoring disk pressure separate from PostgreSQL/RabbitMQ storage.
- Give all components measured resource requests/limits. Do not put the only Prometheus/Alertmanager on the data node and then claim reliable alerting when that node fails.

### A.2 Collection and business signals

Use Kubernetes pod or EndpointSlice discovery, or the equivalent correctly configured PodMonitor/ServiceMonitor, to scrape each replica. A single load-balanced ClusterIP target can alternate between pods; it is not a substitute for per-pod discovery. Restrict discovery and network access to the required namespace/ports. [Prometheus discovery](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config).

Enable RabbitMQ's `rabbitmq_prometheus` plugin explicitly. Its default aggregated metrics do not establish per-DLQ coverage. On RabbitMQ 3.13, the detailed endpoint can select the `campus` vhost and the `queue_coarse_metrics` and `queue_consumer_count` families; those filters are by family/vhost, not by a made-up queue query parameter. Apply the known queue allowlist in scrape/relabel configuration and verify each expected main queue and DLQ appears. Keep the listener private. [Version-specific RabbitMQ documentation](https://www.rabbitmq.com/docs/3.13/prometheus).

Use node-exporter and kube-state-metrics for their supported host/Kubernetes signals. Keep narrowly granted, read-only business/CDC collection for pending order age and slot/WAL observations; infrastructure exporters cannot infer that an errand's financial outcome is correct.

| Semantic signal | Existing CloudWatch proposal | Proposed Prometheus equivalent |
|---|---|---|
| Request count/errors | `HttpRequests`, `Http5xx` | `foc_http_requests_total` counter with bounded status/route labels; derive errors from status classes |
| Request latency | `HttpDurationMs` raw observations | `foc_http_request_duration_seconds` histogram with identical buckets across replicas |
| Initial reservation progress | `PendingOrders`, `OldestPendingOrderAgeSeconds` | `foc_pending_orders`, `foc_oldest_pending_order_age_seconds` aggregate gauges |
| Queue depth/consumers | `QueueReady`, `QueueUnacked`, `QueueConsumers` | RabbitMQ detailed queue ready/unacked/consumer metrics; preserve queue/vhost identity |
| Observation freshness | `CollectorHeartbeat`, `SourceScrapeSuccess` | `up` plus expected-target checks and business-collector success/last-success metrics |

These `foc_*` names are proposals, not existing endpoints. Standard exporter names must be verified against the pinned version. Use consistent units, environment/service labels, and aggregate counters/histogram buckets across instances before calculating rates/percentiles. Do not average per-pod p95s. Keep request/order/event IDs out of metric labels. A missing expected queue/target is unknown or failed observation, not a healthy zero. The old CloudWatch names remain controlling until the chosen implementation explicitly changes the companion contracts.

### A.3 One rule owner and a working external watchdog

Prometheus rules and Alertmanager would own application/queue alerts; CloudWatch retains native infrastructure, external probe and telemetry-watchdog alarms. Grafana is the dashboard, not a second copy of the same rule set. Translate CloudWatch `M of N` evaluations into an explicitly tested Prometheus policy: `for: 2m` means sustained truth and is not automatically equivalent to 2 of 3 samples.

Alertmanager supports SNS directly. Use a scoped `sns:Publish` role, validated credential isolation on self-managed K3s and confirmed recipients; no extra SMTP server is needed. Send and verify resolved notifications. Persist or explicitly reconstruct Alertmanager silences/state as part of its lifecycle plan. [SNS receiver configuration](https://prometheus.io/docs/alerting/latest/configuration/#sns_config).

The independent application probe and a telemetry watchdog solve different problems. An HTTP probe may stay green while Prometheus or notification delivery is broken. Before claiming independent monitoring, define and test an outside-K3s receiver with freshness state, or retain a separately observed CloudWatch heartbeat through the actual monitoring path. Do not treat a recurring Watchdog alert or SNS publish success as proof that missing deliveries will be detected. A complete monitoring outage must have a demonstrated external detection path.

## Appendix B. OpenTelemetry pilot and SAGA tracing

OpenTelemetry can be introduced with either backend choice. Begin with one bounded Node/Express HTTP/database flow, initialise instrumentation before application imports, select a compatible SDK/instrumentation version and **one** trace backend/export path. Define sampling, retention, resource limits and a redaction policy before collecting data. Do not add an OTel Collector to the critical path solely to pass existing stdout logs to CloudWatch when Fluent Bit already does that job.

Full SAGA tracing is a separate change. The inspected shared messaging package uses `rabbitmq-client`, while Chat uses `amqplib`; one AMQP instrumentation library is not evidence of coverage for both. More importantly, the normal producer path persists an outbox and Debezium publishes it later. HTTP auto-instrumentation does not make that persisted boundary retain trace context. Sources: [shared package](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/packages/messaging/package.json), [Chat package](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/services/chat-service/package.json), [Order CDC](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d49e8832d1dd1b96f36c599867e645500aa3c06d/docker/debezium/application.properties), [OTel propagation](https://opentelemetry.io/docs/languages/js/propagation/).

Before claiming one connected business trace, prove that safe context is persisted with the outbox, survives the configured CDC transform/sink, is carried in the message metadata and is extracted into appropriate consumer spans/links. Repeated delivery should remain separate attempts of the same business event, not new economic operations. Any metadata/schema change requires its own reviewed contract/migration task. Preserve `eventId`/`orderId` for durable investigation regardless of trace sampling; trace IDs do not replace idempotency keys.

Pilot evidence must show useful timings, correct parentage/links, secret-free attributes and behaviour when the collector/backend is unavailable. Telemetry failure must not block student operations. Label uninstrumented boundaries honestly. Tempo/Loki deployment, end-to-end SAGA tracing and broad browser instrumentation remain optional follow-up scope.

## Appendix C. Other extensions outside the required D4 slice

- Managed Prometheus/Grafana or a separate observability host, after checking platform permissions, current regional pricing, network paths and ownership; neither is assumed to fit the remaining budget automatically.
- Loki for log storage if its query/portability benefit justifies another retained backend; replace a log path deliberately rather than ship everything twice indefinitely.
- Scheduled browser journeys with isolated accounts; the initial external probe remains read-only and credential-free.
- Broader compensation/finalisation SAGA age metrics once durable markers are implemented; initial pending-order age does not cover every asynchronous failure.
- SLO burn-rate alerts, richer on-call escalation and longer evidence retention.
- Multi-node stateful recovery and tested backup/restore. Monitoring detects problems; it does not itself provide application high availability.

**Document verification:** current repository sources, existing wiki contracts and primary documentation were inspected. Source links and diagram syntax were checked. No live AWS/Kubernetes resources, credentials, alert recipients, test workloads or recovery demonstrations were exercised. All new infrastructure and execution evidence remain proposed/pending.
