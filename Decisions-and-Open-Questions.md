<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/decisions/ and docs/requirements/conflicts.md on main @ 43ce6f0. Lists the records and quotes the authors' statements word for word; contains no AI-written rationale, option analysis or recommendation.
Author review: <to be completed by Reallyeasy1>
-->

# Decisions and open questions

Design decisions and their reasons are written by the team, never by an AI tool (course policy, see [[Team Conventions]]). Each one is a numbered record in [`docs/decisions/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/tree/main/docs/decisions) following the template: Context, Options considered, Decision, Rationale, Consequences.

## Records

| # | Title | Status | Author's statement (verbatim, from the record) |
|---|---|---|---|
| [0001](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/decisions/0001-database-choice.md) | Database choice for the User and Supplier Services | to be set | "for database choice, we picked PostgreSQL as it is ACID and can support concurrency, other decisions include MongoDB, MySQL, SQlite." |
| [0002](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/decisions/0002-token-verification.md) | How services authenticate and authorize requests | to be set | "As for token based auth, we decided to go with a common middleware for every service that they can use to verify whether they are admin or user and then also have the session auth by the api gateway, rather than make a call at the user service every time to reduce single point of failure." |
| [0003](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/decisions/0003-roles.md) | Roles defined for the platform | to be set | "For two roles, user have courier and requester, and admin is basically in charge of ensuring that the platforms run well, essentially keeping track of the transactions, orders, etc." |
| [0004](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/decisions/0004-first-administrator.md) | How the first administrator is created | to be set | "As for admin story, well we wanted to have an admin that everyone can log in to and is reproducible across different machines so we try and keep this consistent" |

The reasoning sections of all four records are still to be written by the team. Two statements differ from the code on `main` and are for the team to reconcile: 0002 places session authentication at the gateway (today each service verifies the token itself; PR #97 proposes the gateway model), and 0003 describes a "user" role with courier and requester (today one `STUDENT` role covers both, and orders are not built).

## Open conflicts between the documents and the code

[`docs/requirements/conflicts.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/requirements/conflicts.md) lists every place where D1, the D2 plan, the issues and the code disagree. Rows are observations; the Resolution column is filled by the team and should link to a decision record. The ones most likely to come up:

| Row | Disagreement |
|---|---|
| 3 | Whether `ACCEPTED → EXPIRED` is allowed, and what `DISPUTED` means (affects the order state machine) |
| 8 | Session method: the D2 plan sketched an opaque cookie plus a validation endpoint; the code issues Ed25519 access tokens verified locally |
| 9 | Role names: D2 plan `USER` / `ADMIN`; code `STUDENT` / `ADMIN` |
| 10 | Guests can read the supplier directory; the D2 plan's permission matrix says they cannot |
| 11 | Supplier edit contract: plan proposes `PATCH` with a `version` field and 409 on stale edits; code has `PUT` and no version |
| 13, 14 | Bun vs npm; an earlier Spring Boot preference vs Node/Express |
| 16 | README marks D2 "Completed" while D2 issues are open |
| 18 | Role lifecycle: last-admin guard and self-revoke behaviour asked for by D1 and the D2 instructions; not built (promotion itself is, since #93) |
| 19 | `/admin/` through the gateway renders the student app |
| 20, 21 | Stale test assertions and API reference; both resolved by #93 and #92 |

## Questions the D2 check asks that need a team answer

From [`docs/d2-question-guide.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/d2-question-guide.md): why these roles; why PostgreSQL for each service; why local token verification; how the first administrator is controlled and secured; the promotion workflow; what should happen when an administrator revokes their own privileges or the only administrator deletes or demotes themselves.
