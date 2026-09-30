<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from the repository docs on main @ 6dc22a6 (CLAUDE.md, docs/, README.md). Facts as built; the repo docs are the source of truth and this page links to them. No rationale or design content.
Author review: <to be completed by Reallyeasy1>
-->

# Team conventions

The full rules are in [`CLAUDE.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/CLAUDE.md); they apply to every AI tool used in the repo. This page is the short version.

## AI usage (course rules)

AI tools may: interpret and format requirements, write implementation code for a design the human author has decided, generate boilerplate, help debug, refactor, write documentation, explain concepts.

AI tools may not: propose or change the architecture, component boundaries, data schemas or interfaces; make performance or security trade-offs; draft decision rationales, trade-off analyses or risk statements. Those are written by humans, in [`docs/decisions/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/decisions).

Every AI-assisted change carries:

1. an entry in [`ai/usage-log.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/ai/usage-log.md) (tool, model, author, branch, prompt, what was left to the author, files);
2. an *AI Assistance Disclosure* header at the top of each edited file, with an *Author review* line the human fills in;
3. `// AI-generated (edited by <name>)` on AI-written code blocks.

AI tools never commit, push, merge or open issues and PRs on their own; the author asks for each of those explicitly.

## Git and pull requests

- Repository: `AY2627S1-CS3219-P25/friend-on-campus`. Branches: `main` (releases), `dev` (integration), `milestone-d2` (demo baseline), feature branches.
- Every PR body links the issue(s) it closes with `Closes #n`. Partial work says `Part of #n`. Be careful: the words "closes #n" or "fixes #n" anywhere in the body close the issue on merge, even inside a sentence like "does not close #n".
- The *Claude PR review* workflow comments on every push: findings by severity, and a *Linked issues* section comparing the diff with the issues' acceptance criteria. It does not block merging.
- Before saying a change works: `npm run typecheck`, and `npm run test:d2` if user-service, supplier-service or either app changed.
- Merge commits are the repo's style (`gh pr merge --merge`).

## Where things are recorded

| What | Where |
|---|---|
| Service facts (routes, env vars, data, behaviour as built) | `docs/services/<name>.md`, updated in the same PR as the code |
| Disagreements between D1, the D2 plan, issues and code | `docs/requirements/conflicts.md` |
| Design decisions and their reasons | `docs/decisions/NNNN-*.md` (human-written) |
| Acceptance criteria | GitHub issues, with IDs like `[F3.2]` or `[Supplier Service] [N1]` |
| D2 demo evidence | `docs/evidence/d2/` (kept local by the team's choice) |
