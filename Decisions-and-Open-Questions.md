<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-22
Scope: Synced Decisions and Open Questions to main @ 7c43af1 (added PRs #159, #162, #164, #165, #167 to the merged PR decisions table; updated courier unassign note and removed resolved seed UUID mismatch row).
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the author's 2026-10-21 sync with the parallel rewrite and refreshed to main @ 1bcd842: statuses re-checked against the code and the GitHub issues (#42 closed by #124, #132 by #157, #133 by #153), the 2026-10-21 PR decisions listed with their authors (CDC for all outboxes #156, docs/ consolidated #154, Debezium placeholder escape #155, key script #158), open items and milestone dates from GitHub, docs-vs-code differences observed on main listed as facts. No rationale or recommendation added.
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153) after consolidating repository docs/ into the Wiki: updated links to Wiki specification pages and marked #42 (POST /api/credits/escrow/reserve removed in Approach B2 reservation saga) as resolved.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Brought up to main @ 7f2d972: links to the removed docs/decisions/ and docs/requirements/conflicts.md now point at their last version (commit 07efa01, removed by #117); each conflict row marked resolved (with the PR) or still open, from the code; current open items listed from the GitHub issues. The authors' verbatim statements are unchanged. No AI-written rationale, option analysis or recommendation.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/decisions/ and docs/requirements/conflicts.md on main @ 43ce6f0. Lists the records and quotes the authors' statements word for word; contains no AI-written rationale, option analysis or recommendation.
Author review: <to be completed by Reallyeasy1>
-->

# Decisions and open questions

Design decisions and their reasons are written by the team, never by an AI tool (course policy, see [[Team Conventions]]). This page lists what is recorded and where; it adds no reasoning of its own.

## Where decisions are recorded today

`docs/decisions/` and `docs/requirements/` were removed from `main` by #117 (merged 2026-10-14), and the remaining `docs/` folder (`architecture.md`, `errand-specification.md`, `security.md`, `ci.md`, `README.md`) was removed by #154 (2026-10-21); `README.md` and this Wiki are the documentation now. The decisions as built are stated on the Wiki pages:

| Topic | Recorded in |
|---|---|
| Database per service, synchronous HTTP vs RabbitMQ events, containers, Debezium CDC for the three outboxes | [[Architecture]] |
| Errand state machine, reservation saga (`PENDING` / `REJECTED`), credit escrow, single-winner accept, expiry sweeper, events, dedupe | [[Order Service]] and [[Credit Service]] |
| Ed25519 tokens, refresh sessions, roles, ownership rules, last-admin guard, DB/RabbitMQ role isolation | [[Authentication and Roles]] |
| D3 consistency trade-offs (the author's) | [[Milestone D3]] §3 |
| Acceptance criteria and decisions taken on an issue | the GitHub issues (for example #108) |
| What a merged change decided, in the author's words | the pull-request descriptions (for example #127, #153, #156) |

## Records 0001–0004 (as last on `main`, commit 07efa01)

| # | Title | Author's statement (verbatim, from the record) |
|---|---|---|
| [0001](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/07efa01/docs/decisions/0001-database-choice.md) | Database choice for the User and Supplier Services | "for database choice, we picked PostgreSQL as it is ACID and can support concurrency, other decisions include MongoDB, MySQL, SQlite." |
| [0002](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/07efa01/docs/decisions/0002-token-verification.md) | How services authenticate and authorize requests | "As for token based auth, we decided to go with a common middleware for every service that they can use to verify whether they are admin or user and then also have the session auth by the api gateway, rather than make a call at the user service every time to reduce single point of failure." |
| [0003](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/07efa01/docs/decisions/0003-roles.md) | Roles defined for the platform | "For two roles, user have courier and requester, and admin is basically in charge of ensuring that the platforms run well, essentially keeping track of the transactions, orders, etc." |
| [0004](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/07efa01/docs/decisions/0004-first-administrator.md) | How the first administrator is created | "As for admin story, well we wanted to have an admin that everyone can log in to and is reproducible across different machines so we try and keep this consistent" |

The reasoning sections of the four records were never written. Two statements differ from the code on `main` and are for the team to reconcile:

| Record | Statement | Code on main @ 7c43af1 |
|---|---|---|
| 0002 | session authentication at the API gateway | nginx only routes (and returns 403 for `/api/credits/escrow`); each service verifies the token itself with `@campus-errand/auth`. PR #97 (gateway subrequest model) was closed without merging. |
| 0003 | a "user" role with courier and requester | one `STUDENT` role is both requester and courier; `ADMIN` can list users and force-cancel, force-complete and unassign errands |

The same records and the D2 answers are on [[D2 Design Decisions]].

## Decisions merged on 2026-10-21 – 2026-10-22 (from the pull requests)

Each row states what the PR author merged; the description in the PR is the author's.

| PR | Author | What was decided, as merged |
|---|---|---|
| #167 | yanhwee | Student app `auth` and `users` API clients handle non-JSON 5xx responses (e.g. nginx 502) without crashing and return a friendly "temporarily unavailable" error. |
| #165 | yanhwee | Courier unassign (`POST /api/orders/:id/unassign`) returns `ACCEPTED` orders to `OPEN`; student app adds inline confirmation and optional `courierContactNote` on accept plus "Drop Errand" on accepted tasks; requester cancel preserves `courierId` so cancelled errands remain in the courier's activity history; `credit-service` seed reserves escrow for the four sample orders when `SEED_SAMPLE_ORDERS=true` (leaving `alice` with 73/27 and `bob` with 62/38). |
| #164 | yanhwee | `CLAUDE.md` simplified and added a `SYMLINK:CLAUDE.md` `AGENTS.md` pointer. |
| #162 | yanhwee | Seeded users (`alice`, `bob`, `admin`) and suppliers (`SUP-001`..`SUP-021`) use deterministic UUIDs matching `order-service`'s sample orders (`ORD-98214`, `ORD-54312`, `ORD-76128`, `ORD-86429`); root `npm run db:deploy` script added. |
| #159 | yanhwee | Admin portal Health page probes live `/health` and `/ready` endpoints of all five services via `/api/health/<service>/(health\|ready)` on the gateway (and Vite proxy); `supplier-service` exposes `GET /ready` (`SELECT 1`); static Audit tab removed. |
| #154 | yanhwee | `docs/` removed; `README.md` and this Wiki are the documentation; `CLAUDE.md` sections 4, 5, 7 and 8 slimmed to agent rules and pointers; `.claude/agents/*.md` pointers updated. |
| #155 | yanhwee | `docker/debezium/application.properties` (Order connector) writes the Outbox Event Router topic as `\\${routedByValue}` so the literal `${routedByValue}` reaches Debezium instead of being resolved to `null` by SmallRye Config. Related to #63 and #130. |
| #156 | huangjiaxi1111 | Every outbox is published by Debezium: `debezium-user` and `debezium-credit` connectors added (`docker/debezium/user.properties`, `credit.properties`, replication slots `debezium_user` / `debezium_credit`, own offset volumes, initial snapshot of `PENDING` rows only), the Order connector renamed `debezium-order`; the User Service's polling publisher, its `@campus-errand/messaging` dependency and its `RABBITMQ_URL` / `EVENTS_EXCHANGE` settings removed; the user and credit connectors route with `route.topic.regex=(.*)` / `replacement=$1`; the connectors do not update `status` on the outbox rows; `scripts/uat/uat-cdc.mjs` added to `npm run test:acceptance`; CI starts a Credit connector for the order-service messaging tests. |
| #157 | yanhwee | Student app gets pickup, deliver, complete and cancel actions and a duration input, with E2E checks; closes #132. |
| #158 | yanhwee | `npm run generate:jwt-keys` prints the two keys to stdout; the `--print` flag and clipboard copying are gone. |

## Conflicts list (`docs/requirements/conflicts.md`, last version 07efa01)

[Last version of the file](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/07efa01/docs/requirements/conflicts.md). Rows are observations; the Resolution column was the team's. Status below is what the code on `main` shows on 2026-10-22.

| Row | Disagreement | Status on main @ 7c43af1 |
|---|---|---|
| 3 | `ACCEPTED → EXPIRED` allowed by Order N3.2 vs F3.5.3; `DISPUTED` undefined; no `DELIVERED` state | `DELIVERED` added (#112). The sweeper expires only `OPEN` errands. `DISPUTED` is in `OrderStatus` with no transition into it. No team resolution recorded. |
| 7 | D2 / D3 appointment dates not confirmed | D2 demonstrated. D3 date still to be confirmed (#63; Sprint 3 ends 2026-10-23). |
| 8 | Session method: D2 plan's opaque cookie and validation endpoint vs Ed25519 access tokens verified locally | code unchanged: Ed25519 access token + opaque refresh cookie; no team resolution recorded |
| 9 | Role names `USER` / `ADMIN` (D2 plan) vs `STUDENT` / `ADMIN` (code) | code unchanged; no resolution recorded |
| 10 | Guests can read the supplier directory; D2 plan's matrix says they cannot | code unchanged (`GET /api/suppliers`, `GET /:id` take no token); no resolution recorded |
| 11 | Supplier edit: plan's `PATCH` with `version` and 409 vs `PUT`, no version | code unchanged; no resolution recorded |
| 13, 14 | Bun vs npm; Spring Boot vs Node/Express | code unchanged (npm workspaces, Express); CLAUDE.md §3 says follow the repo |
| 16 | README marks D2 "Completed" while D2 issues were open | README still says D2 completed; #8 and #32 (milestone "D2 progress check") are open |
| 18 | Role lifecycle: last-admin guard, self-revoke, disabled accounts | **Resolved in part:** last-admin guard on demote and delete (#104); last *enabled* admin cannot be disabled, non-UUID ids give 400, refresh refused for a disabled account (#111); login refused for a disabled account (#107); decision on issued tokens recorded in #108. **Still open:** #109, the demote and delete guard counts `ADMIN` roles, not enabled admins. |
| 19 | `/admin/` through the gateway rendered the student app | **Resolved** by #100 (Vite `base: '/admin/'`), #103 and #105 (proxies via the gateway) |
| 20, 21 | stale test assertions and API reference | **Resolved** by #93 and #92 |
| — | Order, Credit and Notification Services were mocks | **Resolved:** #91 (credit), #111 (notification), #112 (order), #116 (admin order management) |
| — | Escrow reserve was a synchronous, unauthenticated HTTP call from Order to Credit (#42) | **Resolved:** #123 and #127 replaced it with the `order.reservation.requested` / `credit.reservation.*` saga (Approach B2); #124 removed `/api/credits/escrow/*` from the service and returns 403 at the gateway; #153 added the `requesterId` / `courierId` filters |
| — | Student app Post, Feed and Tasks were local previews with no `/api/orders` calls | **Resolved:** #126 wired create (`202 PENDING`, polled to `OPEN` / `REJECTED`) and accept; #157 and #165 added pickup, deliver, courier unassign, complete and cancel (#132 closed 2026-10-21) |

Rows 1, 2, 4, 5, 6 (D1 internal inconsistencies), 15 and 17 (already resolved in the file) are not repeated here.

## Open items on 2026-10-22

| Item | Where | Status |
|---|---|---|
| Last-admin guard on demote and delete counts `ADMIN` roles, not enabled admins | #109 | open |
| Supplier directory: case-insensitive text sort is done in memory after the query; how to sort (in-memory vs database collation) is for the team | #110 | open |
| Password change does not revoke the user's other sessions; no refresh-token reuse detection | #79 | open |
| Credit Service endpoints not all authenticated | #42 | **closed** by #124 (2026-10-20): the synchronous endpoint is gone (403 at the gateway, 404 on the service); reservation runs over RabbitMQ (`order.reservation.requested` → `credit.reservation.succeeded` / `credit.reservation.failed`) |
| Courier unassign (`POST /api/orders/:id/unassign`) and admin unassign (`ACCEPTED → OPEN`) write no outbox event, so neither the courier nor the requester is notified (`unassignOrder` and `adminUnassignOrder` in `order.repository.ts` take no event, unlike cancel) | [[Order Service]] | as built; no issue linked |
| D3 progress-check gaps (milestone "D3 progress check"): database rationale write-up #129; demo script re-verification #130; working Order/Credit calls #131; dead-letter detection and replay #134; development passwords committed in `docker-compose.yml` and `definitions.json` #135; every service, Postgres and RabbitMQ publish a host port #136; N2H write-ups #137, #138; Notification Service tests #139 (PR #140 open) | #129–#139 | open, except #132 (student order actions) closed by #157 and #133 (requester / courier order query) closed by #153 |
| Local `npm test` fails on slow hosts (RabbitMQ probe, D2 E2E readiness); no coverage command | #146 (PR #147 open) | open, Sprint 4 |
| Performance and other NFRs: no measured numbers yet | #41, #74, #50 (milestone Sprint 2, due 2026-10-11, still open); supplier #28–#31, #33; user #24–#26; credit #43–#46; #36; consolidated #49, #51 | open |
| Credit idempotency, release on cancel / expiry, event integration, ledger coverage and paginated history | #15, #20, #21, #22, #69 | open (milestones Sprint 2, 3 and 4) |
| Features not built: F6, F8, F9 | #53, #56 (PR #148 open: Chat Service), #57 | open, Sprint 4 |
| Concurrency test suite | #64 | open, Sprint 4 |
| D3 appointment date | #63 | to be confirmed (milestone has no due date; Sprint 3 ends 2026-10-23) |

## Documents and code on main @ 7c43af1 that differ

Listed for the team to reconcile; no side is taken here.

| Where | Difference |
|---|---|
| `README.md`, "Direct category environment variables" | Lists `USER_TEST_DATABASE_URL` for the user-service integration suite; `test/admin-guard.integration.test.ts`, `.github/workflows/ci.yml` and `scripts/ci/run-all-tests.mjs` use `ADMIN_GUARD_TEST_DATABASE_URL`. |
| `README.md`, "System Documentation & Project Wiki" | Describes the Architecture page as covering "Debezium CDC & polling outbox relays"; after #156 no service runs a polling relay. |
| `scripts/uat/uat-notifications.mjs` header | Still says "Order Service does not publish yet (#72)"; the Order Service has published `order.*` events since #112. The driver still publishes the events itself. |
| `docker/debezium/user.properties` comment | Says "Stop the old polling publisher before starting this connector"; the publisher no longer exists after #156. |

## Questions the D2 check asked

The D2 question guide (`docs/d2-question-guide.md`, removed by #113) asked: why these roles; why PostgreSQL for each service; why local token verification; how the first administrator is controlled and secured; the promotion workflow; what should happen when an administrator revokes their own privileges or the only administrator deletes or demotes themselves. The recorded answers are on [[D2 Part 1 User Service]], [[D2 Part 2 Supplier Service]] and [[D2 Design Decisions]].
