<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Sonnet 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Marked as the historical D2 record; corrected forward-looking statements and removed links to deleted repo paths.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Lists the four decision records with the authors' statements quoted word for word and the nine D2 'why' questions with their placeholders. The AI wrote no rationale.
Author review: <to be completed by Reallyeasy1>
-->

[[Milestone D2]] › Design decisions

# D2 Design decisions

*Historical record of the D2 progress check (Week 7), as built on `main` @ 43ce6f0 on 2026-09-30. The current system is described on [[Architecture]] and [[Milestone D3]].*

The D2 check probes the reasoning behind the design. The reasons are written by the team only, in the decision records under `docs/decisions/`, since removed from the repo in #113 and #117 (the records' statements are listed below). This page lists what exists and what is still missing.

## Records

| # | Title | Author's statement (verbatim) | Reasoning sections |
|---|---|---|---|
| 0001 | Database choice for the User and Supplier Services | "for database choice, we picked PostgreSQL as it is ACID and can support concurrency, other decisions include MongoDB, MySQL, SQlite." | statement recorded; Context, Options, Rationale, Consequences not yet written |
| 0002 | How services authenticate and authorize requests | "As for token based auth, we decided to go with a common middleware for every service that they can use to verify whether they are admin or user and then also have the session auth by the api gateway, rather than make a call at the user service every time to reduce single point of failure." | statement recorded; Context, Options, Rationale, Consequences not yet written |
| 0003 | Roles defined for the platform | "For two roles, user have courier and requester, and admin is basically in charge of ensuring that the platforms run well, essentially keeping track of the transactions, orders, etc." | statement recorded; Context, Options, Rationale, Consequences not yet written |
| 0004 | How the first administrator is created | "As for admin story, well we wanted to have an admin that everyone can log in to and is reproducible across different machines so we try and keep this consistent" | statement recorded; Context, Options, Rationale, Consequences not yet written |

## Statements that differ from the code on `main`

| Record | Statement | Code |
|---|---|---|
| 0002 | session authentication at the API gateway | nginx only routes; each service verifies the token itself with the public key. PR #97 proposes the gateway model and is open |
| 0003 | a "user" role with courier and requester; admin tracks transactions and orders | one `STUDENT` role covers both; the Order and Credit Services are mocks, so there is nothing to track yet |

The team settles these in the records; the demo should describe whichever is being shown.

## The "why" answers

Reallyeasy1 confirmed on 2026-09-30 that the recorded statements are the team's answers. They now appear, quoted verbatim, in the answer slots of [[D2 Part 1 User Service]] and [[D2 Part 2 Supplier Service]].

| Question | Answer |
|---|---|
| Why these roles (1b) | statement 0003 |
| Why PostgreSQL, both services (Part 1 §2a, Part 2 §1a) | statement 0001 |
| Why this authentication approach (3b) | statement 0002 |
| First administrator: how controlled and secured (6a) | statement 0004 |
| How credentials are stored securely (2c) | no statement yet; the facts are on the page |
| How profile fields are protected (5b) | no statement yet; the facts are on the page |
| Promotion workflow (6b) | no statement yet; `toggle-role` from the Users page is what is built |
| Self-revoke and last-admin edge cases (6c) | no statement yet; today both are allowed |

Still for the team: the four missing statements above, and the reasoning sections of the four records (Context, Options considered, Rationale, Consequences) if the records are to be complete.

See [[Decisions and Open Questions]] for the wider list of conflicts between the documents and the code.
