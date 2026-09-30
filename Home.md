<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6; 2026-09-30 later: page index extended (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Friend of Campus (FoC)

CS3219 Software Design and Architecture, AY26/27 S1, Group 25. A peer-to-peer campus errand platform: NUS students post small errands (coffee from COM3, printing, parcel pickup) and nearby peers take them, paid in a closed credit economy, with a directory of verified campus suppliers.

Team: Reallyeasy1, ngkhengyang, jagdeepsh, yanhwee, huangjiaxi1111.

## Pages

| Page | What it answers |
|---|---|
| [[Getting Started]] | How to run the stack locally, seed accounts, ports, common pitfalls |
| [[Architecture]] | The components as built, what is real and what is still a mock |
| [[Services]] | Every route of every service in one place |
| [[User Service]] | Configuration, full API with examples, data, security details, behaviour |
| [[Supplier Service]] | Configuration, query parameters, duplicate rule, data, seed |
| [[Mock Services]] | Order, Credit and Notification as they are today |
| [[Data Model]] | Both schemas with indexes and migrations |
| [[Authentication and Roles]] | How login works, what each role can do, admin lifecycle |
| [[Frontend Apps]] | Student app and admin portal, screen by screen |
| [[Deployment and Configuration]] | Containers, healthchecks, gateway routes, environment variables |
| [[Testing and Evidence]] | The three suites, how to run them, where results are recorded |
| [[Milestone D2]] | Root of the D2 deliverables: demo script, the questions for both services, diagrams, evidence, decisions |
| [[Decisions and Open Questions]] | Decision records, conflicts between documents and code |
| [[Roadmap]] | Milestones, open pull requests, issue map, known gaps |
| [[Team Conventions]] | AI usage policy, branches, pull-request rules, where decisions are recorded |

## Where the detail lives

The wiki is a map. The repository's `docs/` folder is the source of truth and is updated in the same change as the code:

- [`docs/README.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/README.md) — index of everything below
- [`docs/architecture/overview.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/architecture/overview.md) — intended vs built, per service
- [`docs/services/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/services) — one page per service
- [`docs/diagrams/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/diagrams) — component, schema and sequence diagrams (Mermaid and PlantUML)
- [`docs/api/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/api) — OpenAPI 3.0 for the User and Supplier Services
- [`docs/decisions/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/decisions) — architecture decision records (written by the team only)
- [`docs/d2-question-guide.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/d2-question-guide.md) — the D2 instructions question by question

Source documents: [D1](https://docs.google.com/document/d/1pGy36fN4PxwMNIlgRTL3MW0ZTM3tERtG15KpUSY3c3M) (requirements, NFRs, sprint plan) and the [D2 / Sprint 2 plan](https://docs.google.com/document/d/1I8sma-xUGapxvc6mSDyOLj8kihsAhL5erxinlP82pv8).
