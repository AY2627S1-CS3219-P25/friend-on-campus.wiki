<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Architecture, as built

Database-per-service microservices in an npm-workspaces monorepo: Node + Express + TypeScript services with Prisma on PostgreSQL 16, React + Vite + Tailwind apps, nginx as the single ingress, RabbitMQ provisioned for later events.

```mermaid
flowchart LR
  subgraph Clients
    SA["student-app :5173"]
    AP["admin-portal :5174"]
  end
  GW["api-gateway nginx :80<br/>routes only, no auth"]
  subgraph Real["Real services"]
    US["user-service :8001<br/>signs tokens (Ed25519)"]
    SS["supplier-service :8002<br/>verifies tokens (public key)"]
  end
  subgraph Mock["In-memory mocks"]
    OS["order-service :8003"]:::mock
    CS["credit-service :8004"]:::mock
    NS["notification-service :8005"]:::mock
  end
  subgraph PG["PostgreSQL 16"]
    UDB[("user_db")]
    SDB[("supplier_db")]
  end
  SA --> GW
  AP -->|Vite proxy| US
  AP -->|Vite proxy| SS
  GW --> US
  GW --> SS
  GW --> OS
  GW --> CS
  GW -->|/ws/| NS
  US --> UDB
  SS --> SDB
  classDef mock stroke-dasharray: 5 5;
```

Solid arrows are requests; dashed boxes are mocks from the starter template. The full diagram with data-flow colouring and a legend is [`docs/diagrams/component.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/diagrams/component.md) (PlantUML: `component.puml`).

## What is real and what is not

| Component | Status | Notes |
|---|---|---|
| user-service | Real | Registration, login, refresh sessions, profile, admin list / status / role / delete. `user_db`: `users`, `sessions`. |
| supplier-service | Real | Directory reads for everyone, admin writes, 21 seeded suppliers. `supplier_db`: `suppliers`. |
| order-service, credit-service | Mock | In-memory arrays from the starter template; their databases exist but are empty. |
| notification-service | Mock | `ws` server that re-broadcasts every message to every client; not connected to RabbitMQ. |
| student-app | Real against user and supplier APIs | Feed, post, spots directory, profile. Wallet and escrow figures are still mock data. |
| admin-portal | Real | Supplier CRUD with search, filter, sort, pagination, details; Users page. Desktop table, mobile cards. |
| api-gateway | Real | nginx routing only; it does not check tokens. Starts after every service's healthcheck passes. |
| RabbitMQ | Running, unused | No publisher or consumer yet. |

## Cross-service rules

- Every service owns its tables through its own Prisma migrations; there are no cross-database foreign keys.
- `packages/common-dtos` is the contract between services and apps; `packages/auth` is the shared token-verification middleware.
- The Supplier Service never calls the User Service. It verifies access tokens locally with the public key.

Intended architecture, with sources, and the full directory tree: [`docs/architecture/overview.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/architecture/overview.md). Open disagreements between the documents and the code: [`docs/requirements/conflicts.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/requirements/conflicts.md).
