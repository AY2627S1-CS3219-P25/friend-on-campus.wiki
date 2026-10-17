<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Replaced the description of the in-memory mocks with a note that they were replaced (PRs #91, #111, #112) and links to the new service pages. The page is kept because other pages link to it.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/services/order-service.md, credit-service.md and notification-service.md on main @ 43ce6f0. Facts as built; no rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Order, Credit and Notification Services (historical)

The in-memory mocks from the starter template that this page used to describe no longer exist. On main @ 7f2d972 all three services are real, each with Prisma on its own PostgreSQL database and a RabbitMQ connection:

| Service | Replaced by | Page |
|---|---|---|
| Credit Service | PR #91: wallets, ledger, escrow, RabbitMQ consumer, welcome grant | [[Credit Service]] |
| Notification Service | PR #111: event consumer, notification store, authenticated WebSocket, REST | [[Notification Service]] |
| Order Service | PR #112: Prisma persistence, transactional outbox, optimistic locking, REST; admin lifecycle routes in PR #116 | [[Order Service]] |

The mock-era description (unauthenticated `x-user-id` identity, re-broadcasting WebSocket, settle and refund over HTTP) is in this page's wiki history (revision of 2026-09-30). Current routes: [[Services]]. Current topology: [[Architecture]].
