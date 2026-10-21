<!--
AI Assistance Disclosure:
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

The full rules are in [`CLAUDE.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/CLAUDE.md); they apply to every AI tool used in the repo. This page is the short version.

## AI usage (CLAUDE.md §1, course rules)

| AI tools may | AI tools may not |
|---|---|
| discover, interpret and format requirements | outsource requirements elicitation, prioritise requirements, consolidate the backlog, plan sprints |
| write implementation code and unit tests once the human author has finalised requirements and architecture | propose or change the architecture or component boundaries, select design patterns, decide data schemas, define interfaces |
| generate boilerplate (config, scaffolding, glue code) | make performance or security trade-offs |
| help debug, refactor, write documentation, explain concepts | draft trade-off analyses, risk statements or justifications |

When a prompt crosses the line, the tool says so, does not answer the forbidden part, and offers the allowed alternative (explain the concepts, list the facts, implement a design the author has already decided).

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
| `dev` | removed (CLAUDE.md §6 "no longer exists") |
| `milestone-d2` | listed in CLAUDE.md §6 as the D2 demo baseline; no such branch or tag is on `origin` as of 2026-10-18 |

Merge commits are the repo's style (`gh pr merge --merge`). Always pass `-R AY2627S1-CS3219-P25/friend-on-campus` to `gh issue` / `gh pr`; some clones also have an `upstream` remote that `gh` may pick by default.

## Pull requests

| Rule | Detail |
|---|---|
| Template | [`.github/pull_request_template.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/.github/pull_request_template.md): Summary, Linked issues, Changes (quote the acceptance-criterion IDs, e.g. `F3.2.1`, `N3`), How to test, Checklist |
| Linked issues | The PR body has one closing-keyword line per issue it resolves: `Closes #n` (`Fixes` / `Resolves` also work). Partial work says `Part of #n`. Any "closes #n" or "fixes #n" in the body closes the issue on merge, even in a sentence like "does not close #n". |
| Claude PR review | `.github/workflows/claude-pr-review.yml` reviews every non-draft PR from this repository on open, push, reopen and ready-for-review: findings, plus a **Linked issues** section that compares the linked issues' acceptance criteria with the diff, lists related open issues the PR does not link, and gives `Closes #n` lines to paste. It does not block the merge or edit the PR. |
| CI | `.github/workflows/ci.yml` runs on every PR; the **Test gate** job fails unless lint, build, typecheck, the matrix check and every test category passed (see [[Testing and Evidence]]). |
| Before saying it works | `npm run typecheck` and the relevant test categories; the full `npm test` when Docker and Chromium are available. Report the real output and any infrastructure that was not available. |
| Test-matrix maintenance | Adding, renaming, moving or removing a test suite or its `package.json` script updates the matching static matrix entry or system-test command in `ci.yml` in the same change, then `npm run ci:validate-tests` (CLAUDE.md §5). |
| Dependencies | Stay inside the tech stack (CLAUDE.md §3). A new dependency is asked for first; if approved it goes in the workspace `package.json`, the root lockfile, and the Dockerfile / Compose files if the build needs it. |

## Where things are recorded

| What | Where |
|---|---|
| System topology, service boundaries, communication, containers | [[Architecture]] |
| Errand state machine, credit and escrow rules, concurrency, events | [[Order Service]], [[Credit Service]], [[Architecture]] |
| Tokens, sessions, roles, last-admin guard | [[Authentication and Roles]], [`packages/auth/README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/auth/README.md) |
| CI and test categories | [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) and [[Testing and Evidence]] |
| DTOs, event payloads (the inter-service contract) | [`packages/common-dtos/src/index.ts`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/packages/common-dtos/src/index.ts); changing it is an interface change the author decides |
| Index of the above | [[Home]] and [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) |
| Decisions and open questions | the Wiki pages above, the GitHub issues, and [[Decisions and Open Questions]]. The numbered records in `docs/decisions/` and `docs/requirements/conflicts.md` were removed by #117 (2026-10-14); the D2 statements from those records are kept on [[D2 Design Decisions]]. |
| Acceptance criteria | GitHub issues, with IDs like `[F3.2]` or `[Order Service] [N3]` |
| Repo map and commands | [`README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/README.md) |
| Demo evidence | `test-results/` (git-ignored, kept locally) and the wiki's [[D2 Evidence]] and [[Milestone D3]] pages |

Where the documents, the issues and the code disagree, the conflict is pointed out and the author decides (CLAUDE.md §7).
