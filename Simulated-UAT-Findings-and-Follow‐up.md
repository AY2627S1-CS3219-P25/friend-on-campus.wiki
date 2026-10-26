<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-10-26
Scope: Published source-based candidate findings and review-only recommendations; reconciled merged PR #196 without claiming live validation or author approval.
Author review: <to be completed by Reallyeasy1>
-->

**Read with:** [Claude handoff](Simulated-UAT-Plan-and-Claude-Code-Handoff) · [Scenarios](Simulated-UAT-Test-Scenarios) · [Environment and evidence](Simulated-UAT-Environment-and-Evidence).

**Publication reconciliation:** source was compared from `f046d97` to [`d2f750b`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/d2f750baa18bce4baaffe38179e56817625182d4). PRs #194/#196 are merged. The ten candidate findings remain applicable at source level; none is promoted to an observed UAT failure by this publication. FIND-03 now sits alongside implemented offline detection/history reconciliation, which must be tested separately from delivery certainty. Feed polling does not remove FIND-10's 100-record bound.

The original source links remain pinned to the inspected baseline. Current changed code: [Chat hook](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts), [Chat panel](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/ChatPanel.tsx), [Feed refresh](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/App.tsx), [browser driver](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/uat/uat-d2-ui.mjs). The recommendations below are review inputs, not authorization for Claude to implement fixes or create GitHub tasks.

**Baseline:** main `f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96`, inspected 26 October 2026 (SGT). **These are source-inspection findings and testable hypotheses, not observed failures from a live UAT session.** ENV-01 prevents running the integrated application here; see [environment](Simulated-UAT-Environment-and-Evidence) and [execution results](Simulated-UAT-Environment-and-Evidence#historical-execution-record). Source evidence can establish a code path or missing control; it cannot establish real-world frequency, completion time or satisfaction.

The register uses `STATIC` for inspected implementation, `HISTORICAL` for someone else's report or a dated document, and reserves `OBSERVED_UAT` for a recorded live test. No finding below currently has `OBSERVED_UAT` evidence. The [scenario catalogue](Simulated-UAT-Test-Scenarios) supplies the broader journeys; [simulated feedback](Simulated-UAT-Plan-and-Claude-Code-Handoff#appendix-later-human-validation-and-implementation) must remain explicitly hypothetical. Proposed severity follows the supplied P0–P3 rubric. **Likelihood is UNKNOWN for every finding.** Effort bands estimate focused developer effort, not elapsed delivery commitments: XS ≤ half a day, S about one day, M two–three days; verification can increase them.

## Candidate summary

| ID | Candidate finding | Category | Evidence | Proposed severity | Effort | Runtime validation |
|---|---|---|---|---|---|---|
| FIND-01 | Admin labels imply completed credit settlement without Credit evidence | Functional feedback | STATIC | P1 | S | Blocked: ENV-01 |
| FIND-02 | Supplier outage substitutes demo records labelled as cached data | Functional/data-trust | STATIC | P1 | S | Blocked: ENV-01 |
| FIND-03 | Chat disconnect says a pending message was not sent despite uncertain commit | Recovery/feedback | STATIC | P1 | S for honest recovery copy; retry protocol separate | Blocked: ENV-01 |
| FIND-04 | Login/signup and some posting inputs lack associated labels | Accessibility | STATIC | P2 | S | Blocked: ENV-01 |
| FIND-05 | Registration success followed by failed automatic login hides explanation | Functional feedback | STATIC | P2 | XS–S | Blocked: ENV-01 |
| FIND-06 | Profile refresh/deep link does not load profile data | Functional navigation | STATIC | P2 | XS–S | Blocked: ENV-01 |
| FIND-07 | Notification read/read-all failures have no direct user feedback | Recovery/feedback | STATIC | P2 | S | Blocked: ENV-01 |
| FIND-08 | Admin Status sorting ignores boolean values | Functional | STATIC | P2 | XS | Blocked: ENV-01 |
| FIND-09 | Admin health overview omits Chat service | Operational feedback | STATIC | P2 | S | Blocked: ENV-01 |
| FIND-10 | Feed/admin order search is bounded by the first 100 fetched orders | High-volume workflow | STATIC; boundary requires fixture verification | P2 when >100 active records matters | M | Blocked: ENV-01 |
| HYP-01 | Internal system/course vocabulary may confuse first-time students | Usability hypothesis | STATIC text; comprehension unverified | P2 | S after copy review | Requires real participant validation |

No P0 incident is asserted from these sources. A future live test may change severity. An issue not listed as a match is **not** proof that none exists; recheck GitHub before creating any follow-up.

## FIND-01 — Financial status must distinguish order completion from credit completion

- **Trigger/personas:** administrator investigates a completed or cancelled errand while Credit processing is delayed; cautious requester/courier asks whether credits moved.
- **Evidence:** [admin order labels][admin-orders] map `COMPLETED` to “Settled” and `CANCELLED`/`EXPIRED` to “Refunded” using only `order.status` (around line 303). [Admin order reads][admin-order-api] query Order. [Credit service][credit-service] commits the actual wallet/ledger effect asynchronously; the existing student copy already distinguishes that boundary.
- **Reproduction:** in an isolated environment create an eligible fixture, pause Credit consumption, complete or cancel through the supported UI, then inspect the admin row and actual wallet/ledger before recovery. Keep broker/Order behavior controlled and record the failure point.
- **Expected versus predicted:** the UI should report only the financial outcome it can establish. Source predicts “Settled”/“Refunded” before the corresponding Credit commit. No missing-money incident has been observed here.
- **Impact/recommendation:** misleading status can cause incorrect operational advice. Use truthful pending/conditional text with the current contract; adding a cross-service financial projection would require a separate design decision. **Acceptance:** while Credit is paused, no UI claims funds already moved; after recovery, compare actual ledger, wallet and financial receipt; normal completion and refund journeys remain intact. **Overlap:** the earlier student wording correction is merged; this candidate concerns the still-current admin component. P1/S, likelihood UNKNOWN.

## FIND-02 — Supplier outage must not present invented records as cached live data

- **Trigger/persona:** administrator opens Supplier management while the Supplier API is unavailable, or a later fetch fails after real data was loaded.
- **Evidence:** [admin App][admin-app] catch path around lines 223–225 displays “Showing cached records” and sets `FALLBACK_SUPPLIERS`. [Supplier API client][admin-supplier-api] defines static `s1`–`s4` demo entries, not a cache of previously fetched responses. Ordinary edit/status/delete controls are rendered by [SuppliersPage][admin-suppliers].
- **Reproduction:** fail the local supplier-list request, inspect visible warning and record identities, then open an edit dialog. Do not perform destructive operations against shared data. Repeat after a successful fetch containing a distinctive fixture.
- **Expected versus predicted:** show an honest unavailable state, or explicitly identified last-known real data. Source predicts static demo rows replacing the actual list under a cache label, with mutation controls still offered. There is no claim that mutations on those IDs succeed.
- **Impact/recommendation:** administrators may mistake invented locations for stored records. Remove the silent substitution in normal operation; retain any deliberate demo mode only if visibly distinguished and non-mutating. **Acceptance:** outage never fabricates real-record claims, unavailable state has recovery action, actual data returns after recovery, and demo IDs are not sent as normal mutations. **Overlap:** this fallback is already described in historical documentation drift; that documentation is not evidence it was fixed. P1/S, likelihood UNKNOWN.

## FIND-03 — Uncertain chat delivery must not be described as certain failure

- **Trigger/personas:** requester/courier sends, server commits, then connection closes before the sender receives its echo.
- **Evidence:** [useChat][chat-hook] waits for echoed `clientId`, creates a fresh client ID for each send, and resolves pending requests on close with “your message was not sent” (around lines 133–144 and 196–200). [Chat hub][chat-hub] uses `clientId` for response correlation; [conversation service][chat-service] does not persist it as a retry-deduplication identity. Current documentation already records this limit.
- **Reproduction:** use a controlled isolated commit-before-echo fault; verify persistence before closing the socket, reconnect and inspect history. A generic disconnect before send does not test this ambiguity.
- **Expected versus predicted:** feedback should state that delivery is unconfirmed until reconciliation establishes it. Source predicts a definite not-sent statement even though the first message may exist; a second send can append another message. This possibility is not an observed duplicate in this session.
- **Impact/recommendation:** the two participants may receive repeated instructions or think a delivery update was lost. First make feedback honest and provide a clear reconciliation path within the existing behavior. Exactly-once retry semantics are a separate design/implementation scope. **Acceptance:** committed-before-disconnect message appears after recovery; unknown outcome is never labelled definitely unsent; confirmed pre-send disconnection remains distinguishable; no test claims retry deduplication unless implemented. **Overlap:** issue #195 / PR #196 also concern offline detection/reconciliation; inspect their final scope before adding parallel work. PR #196 is now merged into d2f750b. Its offline/reconciliation paths are source-present, but the uncertain-send wording and lack of persisted retry deduplication remain. Its reported runs are not this UAT's results. P1; S for copy/recovery guidance, protocol effort unestimated; likelihood UNKNOWN.

## FIND-04 — Form labels need programmatic association

- **Trigger/personas:** first-time student or administrator using a screen reader, voice input or label-based field navigation.
- **Evidence:** [student AuthGatePage][auth-page] login inputs around 73–91 and signup inputs around 145–192 have separate visual labels but no matching `htmlFor`/`id`, wrapping label or `aria-label`. [Admin login][admin-login] has the same pattern. [PostErrandPage][post-page] description/dropoff/notes at 103–142 also lack those associations. Other controls with explicit accessible labels should not be grouped into this finding.
- **Reproduction:** inspect the rendered accessibility tree and attempt label-based focus for each named field, then complete the form with keyboard/assistive technology. Do not infer actual screen-reader speech from source alone.
- **Expected versus predicted:** each field should expose the same meaningful name as its visible label; source indicates missing associations. **Impact/recommendation:** field purpose may be harder to identify without sight or pointer use. Associate existing labels with inputs; avoid changing business validation. **Acceptance:** all affected fields expose unambiguous names, label activation focuses the field, keyboard order remains logical, validation is discoverable. **Overlap:** check existing accessibility issues before filing. P2/S, likelihood UNKNOWN.

## FIND-05 — Account-created recovery message disappears when login fails

- **Trigger/persona:** first-time student successfully registers but the immediate login request returns an error.
- **Evidence:** [useAuthSession][auth-hook] lines 167–175 writes `signupError` then switches to login. [AuthGatePage][auth-page] renders `loginError` on the login view and `signupError` only on the signup view.
- **Reproduction:** allow a disposable registration to commit, fail the following login response, and inspect the newly visible login page. Then attempt normal login with the same credentials after service recovery.
- **Expected versus predicted:** the page should confirm account creation and explain how to log in; source predicts that explanation is stored in a hidden view. **Impact/recommendation:** user may unnecessarily register again or believe the account was lost. Preserve a visible success-with-login-failure message across the view transition. **Acceptance:** failed automatic login does not hide successful registration; no duplicate register retry is encouraged; later login succeeds; normal signup remains unchanged. **Overlap:** no exact duplicate verified in this review. P2/XS–S, likelihood UNKNOWN.

## FIND-06 — Profile route restoration skips its data fetch

- **Trigger/personas:** any signed-in student refreshes Profile or opens `/?tab=profile` directly.
- **Evidence:** [App][student-app] initializes the active tab from URL and profile as `null`; `fetchProfile` is called only by `openProfileTab` around lines 631–634. [ProfileWalletPage][profile-page] renders profile fields only when profile exists, while logout/delete actions remain rendered.
- **Reproduction:** login → Profile → refresh; after session restoration, compare fields and network requests with clicking Profile again. Also test direct link and browser history return.
- **Expected versus predicted:** restoring the profile route should load its content; source predicts heading/actions without profile data or a loading attempt. **Impact/recommendation:** a valid navigation path appears incomplete. Load on entering/restoring the route, retaining existing error handling. **Acceptance:** refresh and direct-link profile load data without an extra navigation click; unauthorized/failed fetches show honest state; previous-user data is not retained. **Overlap:** PR #190 fixed errand-detail history origin, not this profile fetch path. P2/XS–S, likelihood UNKNOWN.

## FIND-07 — Failed notification read operations need direct feedback

- **Trigger/personas:** heavy user or intermittent-network user selects an unread alert or presses Mark all as read when that mutation fails.
- **Evidence:** [useNotifications][notifications-hook] lines 123–139 silently return for failed HTTP/body responses; network errors are not handled there. [NotificationPanel][notification-panel] invokes callbacks, while error banners reflect other fetch error state.
- **Reproduction:** load real unread fixtures, fail only PATCH read or POST read-all, perform the action, then recover and retry. Capture visible count, read markers and response/error evidence.
- **Expected versus predicted:** failed operation should show a recoverable failure without falsely changing state; source predicts unchanged state with no operation-specific explanation. **Impact/recommendation:** repeated clicks and uncertainty whether the action worked. Add explicit operation feedback without conflating “read” with business action completion. **Acceptance:** failure is visible and retryable, unread count remains honest, recovery converges across tabs, merely reading delivery alert never confirms delivery. **Overlap:** merged PR #184 changed inbox behavior; no exact existing read-error issue verified. P2/S, likelihood UNKNOWN.

## FIND-08 — Admin user Status sort does not compare booleans

- **Trigger/persona:** administrator sorts mixed active/disabled users.
- **Evidence:** [UsersPage][admin-users] invokes `handleSortUsers('status')`; [admin App][admin-app] comparator around 679–694 supports string/number and falls through to `0` for boolean status.
- **Reproduction:** seed interleaved enabled/disabled users, open Users and click Status twice.
- **Expected versus predicted:** the groups should reverse with direction; source predicts no meaningful reordering. **Impact/recommendation:** administrator cannot group accounts by enabled state despite offered control. Add a boolean comparison consistent with the existing sort convention. **Acceptance:** ascending/descending group order is deterministic and existing other-column sorting/pagination still works. **Overlap:** none verified. P2/XS, likelihood UNKNOWN.

## FIND-09 — Whole-system health claims omit Chat

- **Trigger/persona:** administrator checks Microservice Health, especially during a Chat outage.
- **Evidence:** [health specifications][admin-health-api] list only User, Supplier, Order, Credit and Notification; [HealthPage][admin-health-page] says “all 5 services.” Current main also includes Chat on 8006. The sidebar's API Gateway Live line is separately hardcoded and should not be mistaken for a probe result.
- **Reproduction:** compare cards with the configured services, then stop only Chat in the isolated stack and probe again.
- **Expected versus predicted:** describe the services actually monitored and do not imply unprobed Chat is ready. Source predicts five healthy cards regardless of Chat's state. **Impact/recommendation:** chat incidents can be missed during readiness assessment. Add gateway proxy routes for Chat’s existing internal `/health` and `/ready` endpoints, then include Chat in the admin health client, or explicitly identify coverage as partial until wired. **Acceptance:** coverage count matches monitored services; Chat failure is visible when included; fixed Gateway status is not labelled a measured health result. **Overlap:** check open health/dashboard issues. P2/S, likelihood UNKNOWN.

## FIND-10 — Loaded-data filters are not exhaustive search

- **Trigger/personas:** heavy courier searches a zone with older open orders, or admin searches an order outside the first 100 results.
- **Evidence:** [student order client][student-order-api] requests `status=OPEN&limit=100` and [FeedPage][feed-page] has no pagination. Admin [order client][admin-order-api] also requests limit 100 and [admin App][admin-app] filters/pages the returned array locally. Backend enforcement and sort position must be checked with a real >100 fixture before asserting a missing target.
- **Reproduction:** create >100 eligible records with a distinctive target beyond page one; compare API pagination and UI search/zone result.
- **Expected versus predicted:** communicate the bounded result or expose the remaining data. Source predicts no navigation to records outside the fetched subset. **Impact/recommendation:** false “no results” is possible at scale. Establish D4 data-volume scope before implementation; avoid adding pagination architecture solely for a tiny demo dataset. **Acceptance:** target is reachable when volume is in scope, counts accurately describe loaded versus total, searches/filters are consistent across pages. **Overlap:** issue #195 / PR #196 Feed refresh work is related discovery work but does not, by itself, prove paging is fixed. P2/M when applicable; likelihood UNKNOWN.

## HYP-01 — Product terminology needs human comprehension validation

`Dual-Role Peer Network`, `Milestone 3`, `WS Hub`, `Campus Spots (M3)`, and `Supplier Service` appear in student UI ([header][header-nav], [auth][auth-page], [Spots][spots-page]). The accurate asynchronous-credit warning also uses internal service terminology. This establishes what the source says, not whether users misunderstand it.

Ask first-time/nontechnical participants to explain the purpose, next action and meaning of held/available credits without developer coaching. An AI persona may hypothesize confusion, but cannot supply measured comprehension scores. Proposed copy improvements should preserve real pending/settled distinctions. Acceptance is a clearly defined human comprehension check plus source accuracy review; do not fabricate a satisfaction percentage. P2/S after agreed wording; likelihood UNKNOWN.

## Known limits and policy questions, not silently reclassified as regressions

| Limit | Current evidence | Required treatment |
|---|---|---|
| Lost Order-create response | Current frontend displays uncertainty and warns against resubmission; backend creates a new order per create request | Validate recovery/activity reconciliation. No existing idempotency contract or exactly-once creation claim. Any new server contract needs author decision. |
| Former courier chat membership after unassignment | Current documented author policy retains courier until the next accept; proposed wiki change is pending | Record actual behavior and requirements conflict separately. Do not label it a newly introduced access regression without resolving the policy. |
| Disabled/demoted users' existing JWTs | Offline token verification uses issued role/expiry; fresh login/refresh examines persistent state | Measure the current revocation window with isolated fixtures. The test report must not claim immediate invalidation or invent a verified exploit. |
| Campus-only eligibility | Registration validates generic email syntax; no email-domain verification in current route | Clarify requirement before calling missing NUS verification a defect. |
| Feed refresh/offline chat/timestamp wrapping | Issue #195 / PR #196 reported related work after this baseline | Merged implementation; reported runs remain historical evidence. Re-run against the merged commit before claiming fixed or using reported 14/14 as current results. |
| Source documentation age | Several frontend/service pages describe `52d791e` or pre-merge Chat state | Link baseline-specific docs, but use current source for implementation inventory. No old test count proves current readiness. |

## Next evidence needed

For each candidate capture the exact scenario, commit, fixture IDs, actual UI state, response/log evidence and result. Promote to `OBSERVED_UAT` only after execution; otherwise keep source confidence and runtime status separate. The five recommended next candidates are in [the improvement roadmap](Simulated-UAT-Findings-and-Follow-up#follow-up-recommendations). No GitHub issues were created from this register.

[student-app]: ../../apps/student-app/src/App.tsx
[auth-page]: ../../apps/student-app/src/pages/AuthGatePage.tsx
[auth-hook]: ../../apps/student-app/src/hooks/useAuthSession.ts
[post-page]: ../../apps/student-app/src/pages/PostErrandPage.tsx
[profile-page]: ../../apps/student-app/src/pages/ProfileWalletPage.tsx
[chat-hook]: ../../apps/student-app/src/chat/useChat.ts
[chat-hub]: ../../services/chat-service/src/ws/hub.ts
[chat-service]: ../../services/chat-service/src/conversations/service.ts
[credit-service]: ../../services/credit-service/src/credits/service.ts
[notifications-hook]: ../../apps/student-app/src/notifications/useNotifications.ts
[notification-panel]: ../../apps/student-app/src/notifications/NotificationBell.tsx
[student-order-api]: ../../apps/student-app/src/api/orders.ts
[feed-page]: ../../apps/student-app/src/pages/FeedPage.tsx
[spots-page]: ../../apps/student-app/src/pages/SpotsPage.tsx
[header-nav]: ../../apps/student-app/src/components/HeaderNav.tsx
[admin-app]: ../../apps/admin-portal/src/App.tsx
[admin-orders]: ../../apps/admin-portal/src/pages/OrdersPage.tsx
[admin-order-api]: ../../apps/admin-portal/src/api/orders.ts
[admin-supplier-api]: ../../apps/admin-portal/src/api/suppliers.ts
[admin-suppliers]: ../../apps/admin-portal/src/pages/SuppliersPage.tsx
[admin-login]: ../../apps/admin-portal/src/pages/AdminLoginPage.tsx
[admin-users]: ../../apps/admin-portal/src/pages/UsersPage.tsx
[admin-health-api]: ../../apps/admin-portal/src/api/health.ts
[admin-health-page]: ../../apps/admin-portal/src/pages/HealthPage.tsx


## Follow-up recommendations

This is a **proposed validation and improvement backlog**, not an approved sprint plan. It is based on inspected main `f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96`. Integrated UAT is blocked by ENV-01, so the [candidate findings](Simulated-UAT-Findings-and-Follow-up) have not been observed in a live end-to-end run. No application code, GitHub issues or pull requests were changed. Owners and delivery dates remain unassigned.

Start with [environment recovery](Simulated-UAT-Environment-and-Evidence), execute the [test scenarios](Simulated-UAT-Test-Scenarios), then update the [results](Simulated-UAT-Environment-and-Evidence#historical-execution-record). A successful build or unit suite is supporting evidence only. [Persona feedback](Simulated-UAT-Plan-and-Claude-Code-Handoff#appendix-later-human-validation-and-implementation) is hypothetical and must not decide product priorities as if it were collected from people.

## Five highest-impact candidates to validate next

Ranking uses qualitative impact, direct source confidence and bounded effort. Frequency/reach are UNKNOWN, so no RICE score or invented numeric benefit is supplied. Reorder after actual results; an observed critical journey failure outranks this provisional list.

| Rank | Candidate | Why test it early | Proposed change if confirmed | Estimated effort and dependency | Acceptance evidence |
|---|---|---|---|---|---|
| 1 | FIND-01: truthful admin credit outcome | Incorrect “Settled/Refunded” can mislead transaction support | Keep financial copy conditional until the available evidence supports completion | S (~1 focused day), includes delayed Credit fixture; no new projection required for truthful copy | Paused-Credit completed/cancelled cases do not assert moved funds; actual settlement/refund subsequently matches wallet, ledger and receipt |
| 2 | FIND-02: honest supplier outage state | Fabricated “cached” records undermine data trust and invite actions on fake IDs | Replace demo-data fallback with explicit unavailable or genuine last-known-data state | S, controlled Supplier outage; preserve legitimate demo tooling separately | API failure never masquerades as stored data; recovery reloads actual supplier records; fabricated IDs are not submitted for normal mutation |
| 3 | FIND-03: honest chat delivery uncertainty | Lost echo can lead to duplicate instructions or false belief an update was lost | Explain unconfirmed delivery and reconcile history before encouraging resend | S for wording/recovery guidance; additional retry protocol unestimated and separate; reconcile overlap with #195/#196 | Controlled commit-before-echo failure is distinguished from pre-send failure; recovered history is shown; no unsupported exactly-once guarantee |
| 4 | FIND-04: associated form labels | Affects basic onboarding/posting access for assistive-technology users | Associate existing labels and fields, preserving validation | S, browser accessibility inspection and keyboard check | Named login/signup/posting fields expose correct accessible names; labels focus inputs; validation remains usable |
| 5 | FIND-05: preserve account-created recovery feedback | First-time students should know registration succeeded even if automatic login failed | Carry the message into the visible login state | XS–S, deterministic registration-success/login-failure fixture | User sees account-created explanation and recovery action; can log in after recovery; duplicate registration is not encouraged |

Effort bands are approximate developer work: XS ≤ half a day, S about one day, M two–three days. They exclude uncertain environment restoration, review availability and competing deliverables. They are not a commitment to complete all five in a week.

## Remaining focused candidates

| Candidate | Suggested treatment | Exit condition |
|---|---|---|
| FIND-06 Profile refresh | Quick functional fix after reproducing; XS–S | Profile URL/session restoration loads content without a second tab click and cannot show previous-session data |
| FIND-07 failed read/read-all | Add operation-specific error/retry behavior; S | Failed action is visible, unread state stays honest, retry and cross-tab reconciliation work |
| FIND-08 user Status sort | Small correctness fix; XS | Mixed statuses group in both directions without breaking other sorting or page bounds |
| FIND-09 incomplete health | Close current six-service coverage gap or state coverage honestly; S | Chat is monitored through its actual probe or explicitly excluded; summary does not claim full readiness from five services |
| FIND-10 >100 order discovery | Validate intended D4 volume before spending effort; M if required | Out-of-first-page target can be found, or bounded scope is clearly stated and accepted |
| HYP-01 internal vocabulary | Draft copy only after accuracy and human comprehension checks | First-time participants can explain key tasks and credit state without internal service knowledge; no fabricated success rate |

These are refinements of current workflows. Feature expansion such as new recommendation systems, payment mechanisms or new communication channels is outside this UAT exercise.

## Existing-work reconciliation

- [Issue #195](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/195) and [PR #196](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/196) concern Feed refresh, offline chat detection/reconciliation and timestamp wrapping. PR #196 is **merged into the publication snapshot d2f750b**, and its source changes were inspected for this handoff. Verify the implemented paths in a new runtime run before proposing overlapping work. FIND-03's uncertain-send wording and absent persistent retry deduplication remain source-level concerns. Their reported 14/14 UAT run is historical evidence owned by that work, not results of this exercise.
- [Issue #64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64) and its [concurrency/recovery design](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/wiki/Automated-Concurrency-and-Recovery-Suite-Design) address automated concurrency and crash recovery. Reuse that work's evidence where it tests the same guarantee, but retain user-visible failure/recovery checks here. Twenty-courier/100-operation stress coverage is not a prerequisite to documenting a failed user action clearly.
- Earlier PR #148/#184/#190/#192 behavior and older issues may already be changed on main. Historical findings should not be copied into new issues without rechecking source and reproduction.
- The supplier fallback is documented in an existing drift register; documentation does not mean remediation occurred. Search GitHub for duplicates before filing it.

## Scope boundaries that require a separate author decision

| Question | Current behavior to test | What this report does not decide |
|---|---|---|
| Order creation retry | Lost response warns uncertainty; new create can make a second order | A new request-idempotency API/schema |
| Chat retry identity | Client ID correlates replies; persistence is not retry-deduplicated | A new server deduplication contract |
| Courier access after drop | Current documented policy retains the previous courier until reassignment | Revocation policy or changing component ownership |
| Disable/demotion | Existing offline JWT can remain valid until expiry | A new revocation mechanism or token-lifetime trade-off |
| Student eligibility | Current signup checks email syntax, not verified NUS membership | New identity verification requirements |

## Work sequence and evidence gate

1. Restore the documented isolated runtime and capture actual readiness. Keep environment failure separate from product failure.
2. Run one requester/courier happy path, cancellation/refund, relevant administrator operations and chat/notification recovery. Capture failures before any fixes change the baseline.
3. Reproduce the five leading candidates and update severity using observed user impact. Keep blocked/unrun cases explicit.
4. Team reviews the findings and authorises any application changes. If later instructed to create GitHub issues, deduplicate and link this register, reproduction evidence and measurable acceptance criteria first.
5. Implement authorised fixes in bounded changes, run relevant regression checks, and repeat affected complete user journeys.
6. Seek real participant feedback on comprehension, navigation and trust. AI-simulated opinions remain hypotheses even after technical checks pass.

Close a finding only when its acceptance criteria have actual evidence at a recorded commit. Do not equate a merged PR, an issue state, an unavailable screenshot, or a test command's exit code alone with successful UAT.
