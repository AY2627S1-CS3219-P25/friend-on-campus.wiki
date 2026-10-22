<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced Roadmap and Status to main @ 7c43af1 (added PRs #159, #162, #164, #165, #167 to the merged PRs table and updated fixed items summary).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-21
Scope: Brought up to main @ 1bcd842 (2026-10-21): milestones table, the pull requests merged since 2026-10-17 and the three open ones, the D3 progress-check and Sprint 4 issue groups, known gaps re-checked against the open issues. Facts only; no prioritisation.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-10-17
Scope: Milestones table and known-gaps list brought up to main @ a5e732b: Order, Credit and Notification Services are built (PRs #91, #111, #112, #116), CI exists (#115), D3 points to the new Milestone D3 page; open-PR table replaced by the merged-PR note. Facts only.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from README.md, CLAUDE.md, the GitHub issues and the open pull requests on main @ 43ce6f0. Facts only; no prioritisation.
Author review: <to be completed by Reallyeasy1>
-->

# Roadmap and status

## Milestones

| Milestone | Scope | Status |
|---|---|---|
| D1 | System design, product backlog, wireframes, contracts | Done |
| D2 (Week 7) | User Service and Supplier Service: PostgreSQL via Prisma, registration and login, Ed25519 tokens and RBAC middleware, cross-service authorisation, admin portal CRUD, student app directory, end-to-end suite | Demonstrated; [[Milestone D2]] |
| D3 (Week 10) | Integrated order and credit lifecycle over RabbitMQ: Order Service state machine with the Approach B2 reservation saga (`202 PENDING`), transactional outboxes tailed by Debezium CDC for user, order and credit (#127, #144, #156), Credit Service escrow and ledger (#91), Notification Service consumer, store and WebSocket push (#111), student app with the full lifecycle in its Tasks tab (#126, #157, #165), admin order management and live health monitoring (#116, #159), CI with isolated test orchestration (#115) | Built on `main` @ 7c43af1; every acceptance driver passed on it on 2026-10-21 ([[Testing and Evidence]]); demo prepared in [[Milestone D3]]. Appointment to be confirmed (issue #63) |
| D4 | Final delivery: performance NFRs, final regression and benchmarks (#66), cloud rollout (#65), N2H features (#53, #56, #57) | Upcoming |

Sprint 3 ends 2026-10-23. The D3 mentor appointment in Week 10 was not confirmed at the time of writing.

## Pull requests

Open on 2026-10-22 (main @ 7c43af1):

| PR | Branch | What it does | State |
|---|---|---|---|
| #140 | `test/notification-service-untested-paths` | Notification Service tests for hub liveness, the retry path and ledger paging (issue #139) | Re-merged with `main` @ 1bcd842 on 2026-10-21 after PRs #154–#158 made it conflict; awaiting the author's merge |
| #147 | `test/host-sensitive-timeouts-coverage` | Loosens two host-sensitive timeouts in the local `npm test` run and adds `npm run coverage` (issue #146) | Open |
| #148 | `feature/chat-service` | Chat Service and the student chat panel for accepted errands (F8, issue #56, Sprint 4) | Open |

Merged since the previous refresh of this page (2026-10-17), newest first:

| PR | Merged | Title |
|---|---|---|
| #167 | 2026-10-22 | Handle non-JSON 5xx responses gracefully in student app `auth` and `users` API clients |
| #165 | 2026-10-22 | Courier unassign (`POST /api/orders/:id/unassign`), contact note on accept, preserved `courierId` on requester cancel, sample order escrow seed alignment |
| #164 | 2026-10-22 | Simplify `CLAUDE.md` and add `AGENTS.md` symlink pointer |
| #162 | 2026-10-21 | Align seeded user and supplier UUIDs with sample orders and add root `db:deploy` script |
| #159 | 2026-10-21 | Live health & readiness checks in Admin Portal, `supplier-service` `GET /ready`, remove static Audit tab |
| #158 | 2026-10-21 | `generate-jwt-keys.mjs` prints the key pair to stdout |
| #157 | 2026-10-21 | Complete student order lifecycle UI, acceptance-duration input, admin Dispute Cancel, browser checks UO1–UO6 (issue #132) |
| #156 | 2026-10-21 | Outbox publishing standardised on Debezium CDC for user, order and credit; polling publishers removed |
| #155 | 2026-10-21 | Debezium Server start failure fixed: `\${routedByValue}` escape in the outbox topic replacement |
| #154 | 2026-10-21 | `docs/` folder consolidated into README.md and this wiki; CLAUDE.md slimmed |
| #153 | 2026-10-21 | Order query filters `requesterId` / `courierId`; D3 docs synced |
| #152 | 2026-10-21 | Redundant grants removed from `01-init-databases.sql` |
| #151 | 2026-10-21 | package.json scripts streamlined; `scripts/dev.mjs` and `scripts/prisma-migrate.mjs` |
| #150 | 2026-10-21 | UAT screenshots and JSON reports standardised under `test-results/` |
| #145 | 2026-10-21 | Consumers and publishers migrated to `rabbitmq-client` (quorum queues, native redelivery) |
| #144 | 2026-10-21 | Debezium CDC made the default for the order outbox; polling relay removed |
| #143 | 2026-10-20 | package.json manifests cleaned, unused dependencies removed |
| #142 | 2026-10-20 | Generated Prisma client path and database client facade standardised |
| #128 | 2026-10-20 | Student app and admin portal modularised into `api/`, `hooks/`, `components/`, `pages/` |
| #127 | 2026-10-20 | Order Reservation Saga refactored to Approach B2; Debezium outbox CDC added |
| #126 | 2026-10-19 | Student UI improvements, more seeded orders, reservation message viewer |
| #125 | 2026-10-20 | Monorepo `.env` loading, Prisma schema paths and supplier-service layers standardised |
| #124 | 2026-10-20 | Least-privilege database roles; unauthenticated escrow route removed (issue #42); supplier images served |
| #123 | 2026-10-19 | Reserve-credit gap fixed |
| #122 | 2026-10-19 | README, docs/ and CLAUDE.md repo map refreshed |
| #121 | 2026-10-17 | Courier named in the acceptance notification (F5.1.1) |

## Work tracked in issues

Acceptance criteria live in the GitHub issues, with IDs from D1 (`[F3.2]`) and the service requirements (`[Order Service] [N3]`). Related groups (open issues on 2026-10-21):

| Area | Issues |
|---|---|
| User Service F1 and N1–N3 | #24–#26, #49, #79 |
| Supplier Service F2 and N1–N4 | #8, #28–#33, #110 |
| Order Service F3 and N2–N4 | #36, #41, #50, #74 |
| Credit Service F4 and N2–N3 | #15, #20–#22, #43–#46, #69 |
| Notification F5, chat F8, N2H F6 and F9 | #56, #53, #57 |
| Infrastructure, CI, deployment | #62, #65, #73 |
| Responsive UI verification | #47, #71 |
| Resilience and recovery | #51, #64 |
| D3 progress check | #63 (readiness), #129 (database rationale), #130 (demo script re-verification), #131 (Postman or curl for order and credit routes), #134 (dead-letter detection), #135 (development passwords in Compose), #136 (host ports beside the gateway), #137, #138 (N2H write-ups and allocation), #139 (notification tests, PR #140) |
| Local test run | #146 (PR #147) |
| D4 | #66 |

## Known gaps on `main` (2026-10-22)

- The last-admin guard on demote and delete counts roles, not enabled admins (#109).
- A password change does not revoke other sessions, and refresh-token reuse is not detected (#79).
- Dead-lettered messages are not detected, alerted on or replayed (#134).
- Development passwords are committed in `docker-compose.yml` and the RabbitMQ `definitions.json` (#135); every service, PostgreSQL and RabbitMQ publish a host port beside the gateway (#136).
- Courier unassign and admin unassign of a courier write no outbox event, so the requester is not notified.
- Performance NFRs are not measured (#36, #41, #43–#45, #50, #74).
- `npm test` can fail on slow hosts on the RabbitMQ probe and the D2 end-to-end readiness timeouts (#146; PR #147 open).

Fixed since 2026-10-17: the unauthenticated escrow reserve route (#42, PR #124); Debezium Server crash-looping on start so that no order event was published (PR #155); the student app's missing pickup, deliver, complete and cancel actions (issue #132, PR #157); user and credit outboxes moved from polling publishers to Debezium CDC (PR #156); the `docs/` folder, which had drifted from the code, consolidated into README.md and this wiki (PR #154); live health & readiness monitoring in the admin portal and `supplier-service` `/ready` probe (PR #159); deterministic seed UUIDs, sample order escrow alignment, and courier unassign (PRs #162, #165); friendly 5xx error handling in student app auth/profile flows (PR #167).
