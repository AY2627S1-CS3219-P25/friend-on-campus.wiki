<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1 subagent, Claude Fable 5.1 session), date: 2026-10-21
Scope: Merged the author's 2026-10-21 sync with the parallel rewrite and refreshed to main @ 1bcd842: branch list re-checked on origin against the slimmed CLAUDE.md (#154), GitHub milestone dates, single root .env, Prisma client rule and messaging package in the tables, test-results/ as the local evidence folder, the test:e2e:api port note.
Author review: <to be completed by Reallyeasy1>

Tool: Antigravity (model: Claude Opus 4.6), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153) after consolidating repository docs/ into the Wiki and README.md: updated "Where things are recorded" table to link to Wiki specification pages and README.md.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Refreshed for main @ 7f2d972 from CLAUDE.md sections 1, 2, 5, 6 and 8, .github/pull_request_template.md and the two workflows: branches (dev removed), PR template and Claude PR review, CI gate, test-matrix maintenance rule, where decisions and facts are recorded now that docs/decisions, docs/services and docs/requirements are gone. The AI-usage rules are restated from CLAUDE.md, not reworded policy.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Team conventions

The full rules are in [`CLAUDE.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/CLAUDE.md); they apply to every AI tool used in the repo. This page is the short version. Since #154 (2026-10-21) the repository has no `docs/` folder: [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) holds setup, seed and test commands, this wiki holds the system documentation, and `CLAUDE.md` holds the agent rules and points to both.

## AI usage (CLAUDE.md §1, course rules)

| AI tools may | AI tools may not |
|---|---|
| discover, interpret and format requirements | outsource requirements elicitation, prioritise requirements, consolidate the backlog, plan sprints |
| write implementation code and unit tests once the human author has finalised requirements and architecture | propose or change the architecture or component boundaries, select design patterns, decide data schemas, define interfaces |
| generate boilerplate (config, scaffolding, glue code) | make performance or security trade-offs |
| help debug, refactor, write documentation, explain concepts | draft trade-off analyses, risk statements or justifications |

When a prompt crosses the line, the tool says so, does not answer the forbidden part, and offers the allowed alternative (explain the concepts, list the facts, implement a design the author has already decided). Architecture, requirements-analysis and sprint-planning agents or skills are not used in this repo.

**No commits by AI.** AI tools do not commit, push, merge, force-push, or open or close issues and PRs, unless the human user explicitly approves or requests it (CLAUDE.md §1, §6). Changes stay in the working tree for the author to review.

## Bookkeeping on every AI-assisted prompt (CLAUDE.md §2)

| # | What | Where |
|---|---|---|
| 1 | Usage-log entry: date and time (SGT), tool and model, author's GitHub login, branch, prompt summary, usage scenario and what was left to the author, files changed | appended to the bottom of [`ai/usage-log.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/ai/usage-log.md) |
| 2 | Exactly one *AI Assistance Disclosure* block per file, at the top, in the file's comment syntax. New `Tool / Scope / Author review` records are added to the existing block; earlier records are kept. The *Author review* line is filled in by the human, never by the tool. Files that cannot hold comments (JSON, lockfiles, generated files) are listed in the usage-log entry instead | each edited file |
| 3 | `// AI-generated (edited by <name>)` on AI-written code blocks | inline |

## Branches

| Branch | Use |
|---|---|
| `main` | the only long-lived branch; every PR targets it |
| feature branches | one per change, merged by PR |
| `dev` | deleted (CLAUDE.md dropped its references on 2026-10-11); not on `origin`, not mentioned in CLAUDE.md §6 |
| `milestone-d2` | listed in CLAUDE.md §6 as the D2 demo baseline; no such branch or tag is on `origin` as of 2026-10-21 |

Merge commits are the repo's style (`gh pr merge --merge`). Always pass `-R AY2627S1-CS3219-P25/friend-on-campus` to `gh issue` / `gh pr`; some clones also have an `upstream` remote (the course template) that `gh` may pick by default.

GitHub milestones (due dates from the repository): Sprint 1 ended 2026-09-27, Sprint 2 ended 2026-10-11, Sprint 3 ends 2026-10-23, D4 submission 2026-11-11, Sprint 4 ends 2026-11-13; "D2 progress check" and "D3 progress check" have no date.

## Pull requests

| Rule | Detail |
|---|---|
| Template | [`.github/pull_request_template.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/.github/pull_request_template.md): Summary, Linked issues, Changes (quote the acceptance-criterion IDs, e.g. `F3.2.1`, `N3`), How to test, Checklist |
| Linked issues | The PR body has one closing-keyword line per issue it resolves: `Closes #n` (`Fixes` / `Resolves` also work). Partial work says `Part of #n`. Any "closes #n" or "fixes #n" in the body closes the issue on merge, even in a sentence like "does not close #n". |
| Claude PR review | `.github/workflows/claude-pr-review.yml` reviews every non-draft PR from this repository on open, push, reopen and ready-for-review (a new push cancels the review still running): findings, plus a **Linked issues** section that compares the linked issues' acceptance criteria with the diff, lists related open issues the PR does not link, and gives `Closes #n` lines to paste. It does not block the merge or edit the PR. |
| CI | `.github/workflows/ci.yml` runs on every PR; the **Test gate** job fails unless lint, build, typecheck, the matrix check and every test category passed (see [[Testing and Evidence]] and the "CI & Test-Suite Conventions" section of `README.md`). |
| Before saying it works | `npm run typecheck` (all 10 workspaces, `src/**` and `test/**`) and the relevant test categories (`test:unit`, `test:integration`, `test:messaging`, `test:e2e:api`); the full isolated `npm test` when Docker and Chromium are available. `test:e2e:api` spawns user-service and supplier-service on 8001/8002 itself, so those ports must be free. Report the real output and any infrastructure that was not available (CLAUDE.md §5). |
| Test-matrix maintenance | Adding, renaming, moving or removing a test suite or its `package.json` script updates the matching static matrix entry or system-test command in `ci.yml` in the same change, then `npm run ci:validate-tests` (CLAUDE.md §5). |
| Dependencies | Stay inside the tech stack (CLAUDE.md §3). A new dependency is asked for first; if approved it goes in the workspace `package.json`, the root lockfile, and the Dockerfile / Compose files if the build needs it. |
| Environment | One root `.env` (from `.env.example`); the per-service `.env.example` files were removed by #125. Every new variable goes into `.env.example` with a safe placeholder. Never read, print or commit `.env` (CLAUDE.md §4). |
| Schemas | Each service's `prisma/schema.prisma` and `prisma/migrations/` own its schema; `docker/postgres-init/*.sql` only creates the empty databases and roles. The client is generated into `src/generated/prisma` and imported through `src/database/client.ts`, never from `src/generated/prisma` directly or a root `@prisma/client` (CLAUDE.md §4). |
| Containers | `init: true` on the backend services and `su-exec rabbitmq` in the RabbitMQ healthcheck stay in `docker-compose.yml`; every application image runs as its non-root user (CLAUDE.md §4). |

## Where things are recorded

| What | Where |
|---|---|
| System topology, service boundaries, communication, containers | [[Architecture]]; `docker-compose.yml`, `gateway/nginx.conf`, `docker/` |
| Errand state machine, credit and escrow rules, concurrency, events | [[Order Service]], [[Credit Service]], [[Architecture]] |
| Tokens, sessions, roles, last-admin guard | [[Authentication and Roles]], [`packages/auth/README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/auth/README.md) |
| Broker consumer and publisher behaviour (quorum queues, dead-lettering) and the Debezium connectors | [`packages/messaging/src/index.ts`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/messaging/src/index.ts) (#145), [`docker/debezium/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/tree/main/docker/debezium) (#127, #156) |
| CI and test categories | [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) ("Testing & Verification") and [[Testing and Evidence]] |
| DTOs, event payloads (the inter-service contract) | [`packages/common-dtos/src/index.ts`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/common-dtos/src/index.ts); changing it is an interface change the author decides |
| Index of the above | [[Home]] and [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) ("System Documentation & Project Wiki") |
| Decisions and open questions | the Wiki pages above, the GitHub issues, and [[Decisions and Open Questions]]. The numbered records in `docs/decisions/` and `docs/requirements/conflicts.md` were removed by #117 (2026-10-14); the D2 statements from those records are kept on [[D2 Design Decisions]]. |
| Acceptance criteria | GitHub issues, with IDs like `[F3.2]` or `[Order Service] [N3]` |
| Repo map and commands | CLAUDE.md §4 (map) and [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) (commands) |
| Demo evidence | root `test-results/` (git-ignored, written by the UAT drivers since #150 and uploaded as CI artifacts) and the wiki's [[D2 Evidence]], [[Milestone D3]] and [[Testing and Evidence]] pages |

Where the documents, the issues and the code disagree, the conflict is pointed out and the author decides (CLAUDE.md §7).
