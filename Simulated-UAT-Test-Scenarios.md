<!--
AI Assistance Disclosure:
Tool: Codex (model: GPT-6), date: 2026-10-26
Scope: Wiki adaptation of 56 UAT specifications with historical blocked status and source qualifications for d2f750b after PRs #194/#196. No tests executed today; no human research claimed.
Author review: <to be completed by Reallyeasy1>
-->

# Simulated UAT test scenarios

**Original catalogue baseline:** [`f046d97`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96), inspected 26 October 2026 (SGT).

> **Current-source qualification — 26 October 2026:** main has advanced to [`d2f750b`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/commit/d2f750baa18bce4baaffe38179e56817625182d4), including merged [PR #194](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/194) and [PR #196](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/196). Feed polling, browser offline/online handling, visible-chat reconciliation and participant timestamp wrapping are now implemented in source. Relevant cases below identify the changes and link the newer code. **No tests were executed today.** Merged code and other authors' reported runs are not passing results for this catalogue.

All 56 IDs and their historical **BLOCKED / ENV-01** statuses are retained. For a new run, record the actual tested commit, verify the environment, apply the current-source supplements, and create fresh results. Unchanged implementation links remain pinned to the original baseline; they do not imply main is still there.

**Historical execution status: all 56 live cases were BLOCKED by ENV-01.** The original environment lacked the full Docker/PostgreSQL/RabbitMQ application runtime. These are specifications, not completed browser observations. See [environment and evidence](Simulated-UAT-Environment-and-Evidence). Original JSON manifests and logs are available only in the original export; they are not published on these wiki pages. Claude Code must generate a fresh machine-readable manifest and result records from this catalogue for the actual new run.

See the [Claude Code handoff](Simulated-UAT-Plan-and-Claude-Code-Handoff) for execution instructions and [candidate findings and follow-up](Simulated-UAT-Findings-and-Follow-up) for the linked improvement register.

## How to run and score a case

`BASE` means a disposable, isolated stack with all six services, gateway, student/admin apps, PostgreSQL, RabbitMQ and all three CDC connectors ready. Establish readiness with a real registration-to-wallet and submission-to-OPEN smoke check, not container health alone. Use unique run IDs in synthetic usernames, email addresses, supplier names and errand descriptions. Never reuse real student accounts or reset shared databases.

Use requester `R`, courier `C`, second courier `C2`, unrelated student `U` and administrator `A` in independent browser contexts. Record account IDs and actual initial wallet/ledger state. A fresh funded student has 100 available credits only after its welcome grant is observed. Prefer a 10-credit errand for arithmetic checkpoints. Reset by creating new fixtures, not by inventing HTTP credit-mutation routes. The [personas](Simulated-UAT-Plan-and-Claude-Code-Handoff#synthetic-personas) describe lenses, not actual recruited participants.

For every case record start/end time, pinned commit, fixture IDs, viewport, actions actually performed, actual response, PASS/FAIL/BLOCKED/NOT RUN, evidence paths and finding IDs. Keep the expected result below intact when adding actual results. Pass only after all stated objective observations succeed. If a prerequisite fails, mark BLOCKED; do not count an unexecuted case as a product failure. A proposed UX target is evaluated separately from a current API contract, and failure to meet a proposal is not automatically a regression.

P1/P2 are **suggested test-execution priorities**, not new project priorities or approved sprint assignments. Start with complete happy journeys, then correctness/access checks, then interruption and usability passes. All fault injection and destructive fixture actions stay in the isolated environment. Use bounded waits selected and recorded before the run; a UAT timeout is a test setting, not a production SLA. Stop and preserve evidence after data corruption or unauthorized access; do not keep modifying the fixture to manufacture a pass.

Issue [#64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64) remains the separate 20-courier/100-attempt technical suite. Two-client UAT and focused financial checks below do not fulfil that workload. [PR #196](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/196) was absent from the original baseline and is now merged in the current-source qualification above. Its reported runs remain historical evidence, not results of this exercise.

The separate repository [D2 UI runner](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/scripts/uat/uat-d2-ui.mjs#L511-L530) now contains **41 declared checks**, compared with 40 in the original snapshot. PR #194 added `UO0`, checking that the seed requester can afford lifecycle rewards totalling 8 credits. On failure, dependent UO1–UO6 actions do not run; the legacy recorder still emits failed records with “skipped after UO0” details, not a structured BLOCKED status. These counts differ from this catalogue's 56 cases and are not newly executed results. Prefer fresh isolated fixtures here; reseeding existing accounts does not restore balances.

## Case index

| ID | Journey / user goal | Personas | Priority | Historical status |
|---|---|---|---|---|
| [UAT-A01](#uat-a01) | Understand the entry screen and create a fresh account | PA, PE | P1 | BLOCKED / ENV-01 |
| [UAT-A02](#uat-a02) | Recover from invalid and duplicate registration | PA, PH | P1 | BLOCKED / ENV-01 |
| [UAT-A03](#uat-a03) | Handle login errors and registration-login split failure | PA, PE | P1 | BLOCKED / ENV-01 |
| [UAT-A04](#uat-a04) | Resume a session and log out cleanly | PA, PF | P1 | BLOCKED / ENV-01 |
| [UAT-A05](#uat-a05) | Update profile and verify API-only password changes | PF, PE | P2 | BLOCKED / ENV-01 |
| [UAT-A06](#uat-a06) | Clear sensitive form state after logout and self-deletion | PA, PD | P1 | BLOCKED / ENV-01 |
| [UAT-A07](#uat-a07) | Open Profile directly and navigate without a mouse | PE, PF | P2 | BLOCKED / ENV-01 |
| [UAT-B01](#uat-b01) | Choose an active pickup spot and carry selection into Post | PA, PB | P1 | BLOCKED / ENV-01 |
| [UAT-B02](#uat-b02) | Publish one valid errand and verify reservation | PB, PD | P1 | BLOCKED / ENV-01 |
| [UAT-B03](#uat-b03) | Correct invalid reward, duration and required fields | PB, PH | P1 | BLOCKED / ENV-01 |
| [UAT-B04](#uat-b04) | Explain insufficient credits and rejected publication | PD, PE | P1 | BLOCKED / ENV-01 |
| [UAT-B05](#uat-b05) | Refresh supplier availability before posting | PB, PH | P1 | BLOCKED / ENV-01 |
| [UAT-B06](#uat-b06) | Prevent accidental resubmission while publication is pending | PH, PB | P1 | BLOCKED / ENV-01 |
| [UAT-B07](#uat-b07) | Understand long descriptions, instructions and mobile posting | PB, PE | P2 | BLOCKED / ENV-01 |
| [UAT-C01](#uat-c01) | Discover an errand and accept as an eligible courier | PC, PA | P1 | BLOCKED / ENV-01 |
| [UAT-C02](#uat-c02) | Handle two competing couriers without duplicate assignment | PC, PH | P1 | BLOCKED / ENV-01 |
| [UAT-C03](#uat-c03) | Complete pickup and delivery in the correct order | PC, PE | P1 | BLOCKED / ENV-01 |
| [UAT-C04](#uat-c04) | Confirm delivery and distinguish completion from payout | PC, PD | P1 | BLOCKED / ENV-01 |
| [UAT-C05](#uat-c05) | Drop an accepted errand and allow a new courier | PC, PF | P1 | BLOCKED / ENV-01 |
| [UAT-C06](#uat-c06) | Cancel before pickup and explain unavailable cancellation later | PD, PE | P1 | BLOCKED / ENV-01 |
| [UAT-C07](#uat-c07) | Return to the originating list and inspect phone detail layout | PF, PB | P2 | BLOCKED / ENV-01 |
| [UAT-D01](#uat-d01) | Understand first-use wallet initialization | PA, PD | P1 | BLOCKED / ENV-01 |
| [UAT-D02](#uat-d02) | Reconcile held credits with one open errand | PD, PE | P1 | BLOCKED / ENV-01 |
| [UAT-D03](#uat-d03) | Verify settled balances and transaction labels | PD, PC | P1 | BLOCKED / ENV-01 |
| [UAT-D04](#uat-d04) | Verify refund after cancellation or expiry | PD, PB | P1 | BLOCKED / ENV-01 |
| [UAT-D05](#uat-d05) | Protect limited funds across concurrent legitimate errands | PD, PH | P1 | BLOCKED / ENV-01 |
| [UAT-D06](#uat-d06) | Prevent duplicate financial effects on event replay | PD, PH | P1 | BLOCKED / ENV-01 |
| [UAT-D07](#uat-d07) | Browse a populated ledger without confusing totals | PF, PD | P2 | BLOCKED / ENV-01 |
| [UAT-E01](#uat-e01) | Receive relevant alerts for the delivery lifecycle | PB, PC | P1 | BLOCKED / ENV-01 |
| [UAT-E02](#uat-e02) | Use All/Unread and separately verify API-only inbox views | PE, PF | P1 | BLOCKED / ENV-01 |
| [UAT-E03](#uat-e03) | Synchronize individual and bulk read state | PF, PE | P1 | BLOCKED / ENV-01 |
| [UAT-E04](#uat-e04) | Catch up after disconnection without duplicate alerts | PF, PB | P1 | BLOCKED / ENV-01 |
| [UAT-E05](#uat-e05) | Keep historic alerts separate from current actions | PF, PD | P2 | BLOCKED / ENV-01 |
| [UAT-E06](#uat-e06) | Distinguish order outcome from actual payment receipt | PD, PC | P1 | BLOCKED / ENV-01 |
| [UAT-E07](#uat-e07) | Navigate and paginate a busy inbox on mobile | PF, PE | P2 | BLOCKED / ENV-01 |
| [UAT-F01](#uat-f01) | Enforce administrative access and explain denial | PG, PH | P1 | BLOCKED / ENV-01 |
| [UAT-F02](#uat-f02) | Create, edit and retire a supplier safely | PG | P1 | BLOCKED / ENV-01 |
| [UAT-F03](#uat-f03) | Handle directory outage without implying real cached data | PG | P1 | BLOCKED / ENV-01 |
| [UAT-F04](#uat-f04) | Manage users while preserving admin guards | PG | P1 | BLOCKED / ENV-01 |
| [UAT-F05](#uat-f05) | Apply order overrides with an audit reason | PG, PD | P1 | BLOCKED / ENV-01 |
| [UAT-F06](#uat-f06) | Read service health honestly, including chat coverage | PG | P2 | BLOCKED / ENV-01 |
| [UAT-F07](#uat-f07) | Perform routine administration on a narrow viewport | PG, PE | P2 | BLOCKED / ENV-01 |
| [UAT-G01](#uat-g01) | Recover when a creation response is lost after commit | PH, PD | P1 | BLOCKED / ENV-01 |
| [UAT-G02](#uat-g02) | Explain slow or unavailable authentication and service APIs | PA, PE | P1 | BLOCKED / ENV-01 |
| [UAT-G03](#uat-g03) | Recover a pending reservation after Credit interruption | PD, PB | P1 | BLOCKED / ENV-01 |
| [UAT-G04](#uat-g04) | Recover retained outbox work after broker interruption | PD, PH | P1 | BLOCKED / ENV-01 |
| [UAT-G05](#uat-g05) | Handle token expiry and account changes during a session | PF, PG | P1 | BLOCKED / ENV-01 |
| [UAT-G06](#uat-g06) | Keep multiple tabs consistent under refresh and navigation | PF, PH | P2 | BLOCKED / ENV-01 |
| [UAT-G07](#uat-g07) | Detect newly posted errands on a courier Feed | PC, PF | P1 | BLOCKED / ENV-01 |
| [UAT-H01](#uat-h01) | Open chat and exchange messages between participants | PB, PC | P1 | BLOCKED / ENV-01 |
| [UAT-H02](#uat-h02) | Reject unauthorized chat access and restrict administrator sending | PD, PG | P1 | BLOCKED / ENV-01 |
| [UAT-H03](#uat-h03) | Handle blank messages and uncertain send retries | PH, PE | P1 | BLOCKED / ENV-01 |
| [UAT-H04](#uat-h04) | Verify chat access across courier drop and reassignment | PD, PC | P1 | BLOCKED / ENV-01 |
| [UAT-H05](#uat-h05) | Retain terminal history and explain never-opened chat | PD, PF | P1 | BLOCKED / ENV-01 |
| [UAT-H06](#uat-h06) | Recover chat after offline browser or worker restart | PF, PC | P1 | BLOCKED / ENV-01 |
| [UAT-H07](#uat-h07) | Read long chat history without losing position or messages | PF, PE | P2 | BLOCKED / ENV-01 |

## Journey A: First-time onboarding and account use

### UAT-A01

**Goal:** Understand the entry screen and create a fresh account  
**Personas:** PA, PE · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; fresh browser without cookies; unique synthetic username and email.

**Actions:**

1. Open the student entry page and record the first visible content before reading developer instructions.
2. Locate registration and submit valid synthetic values.
3. Observe automatic login, then inspect account identity and eventual wallet state.

**Expected result:** Registration creates one account. The frontend attempts a separate login. The welcome grant arrives asynchronously; no claim of completed credit initialization is made from registration alone. Record whether the purpose and next action are discoverable.

**Evidence / success check:** Entry/signup screenshots, redacted registration/login responses, account ID and grant checkpoint. Record actions and assistance needed; do not invent human comprehension.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/pages/AuthGatePage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/AuthGatePage.tsx) · [apps/student-app/src/hooks/useAuthSession.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/hooks/useAuthSession.ts) · [services/user-service/src/auth/auth-module.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/auth/auth-module.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts)

### UAT-A02

**Goal:** Recover from invalid and duplicate registration  
**Personas:** PA, PH · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; one pre-existing synthetic account; fresh registration form.

**Actions:**

1. Submit an invalid email and a password outside the 8–24 character contract.
2. Correct the fields, then try the existing email/username.
3. Correct the conflicting value and submit once.

**Expected result:** Invalid input is refused and duplicates are refused without creating another account. Valid correction remains possible. Campus-only email eligibility is not established by the generic email validator.

**Evidence / success check:** Validation messages, request status and proof that failed attempts created no account; note whether the error identifies the field.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [services/user-service/src/utils/validation.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/utils/validation.ts) · [services/user-service/src/auth/auth-module.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/auth/auth-module.ts) · [apps/student-app/src/pages/AuthGatePage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/AuthGatePage.tsx)

### UAT-A03

**Goal:** Handle login errors and registration-login split failure  
**Personas:** PA, PE · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; valid student account; controllable test proxy for the second subcase.

**Actions:**

1. Log in with an incorrect password, then correct it.
2. In a separate fresh fixture allow registration to succeed but fail its automatic login request.
3. Inspect the destination screen and try manual login with the new account.

**Expected result:** Wrong credentials do not authenticate. After registration succeeds but login fails, the account remains usable through manual login. Proposed UX expectation: the displayed screen explains that registration succeeded and asks the user to sign in; inspect the signupError/loginError handoff.

**Evidence / success check:** Screenshots of both errors, redacted request timeline distinguishing registration 201 from login failure, eventual manual-login outcome.

**Acceptance basis:** Authentication outcomes are current contracts. Visibility of a useful split-failure explanation is a proposed UX check, not a proven result.

**Sources:** [apps/student-app/src/hooks/useAuthSession.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/hooks/useAuthSession.ts) · [apps/student-app/src/pages/AuthGatePage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/AuthGatePage.tsx) · [services/user-service/src/auth/auth-module.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/auth/auth-module.ts)

### UAT-A04

**Goal:** Resume a session and log out cleanly  
**Personas:** PA, PF · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; student logged in; no other fixture actions pending.

**Actions:**

1. Refresh the browser and verify session restoration through refresh.
2. Log out and revisit a protected view.
3. Use Back/Forward and reload, then inspect the logged-out state.

**Expected result:** A valid refresh session restores identity. Logout clears the refresh cookie/session path and protected data is not shown as an authenticated session after reload. Record any stale in-memory view separately from backend authorization.

**Evidence / success check:** Redacted refresh/logout responses, cookie attributes without values, screenshots after refresh/logout/history navigation.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/hooks/useAuthSession.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/hooks/useAuthSession.ts) · [services/user-service/src/auth/auth-module.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/auth/auth-module.ts) · [apps/student-app/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/App.tsx)

### UAT-A05

**Goal:** Update profile and verify API-only password changes  
**Personas:** PF, PE · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; own profile available; record original username; synthetic known password.

**Actions:**

1. In Profile, change the username and save; inspect email, role and status as read-only fields.
2. As a separately labelled API supplement, call the supported password-change endpoint with an incorrect current password, then with valid current/new passwords. There is no password-change form in the current Profile UI.
3. Log out through the UI and verify login with the new password. Record API and browser outcomes separately.

**Expected result:** Username changes through the supported UI; immutable fields remain read-only. API password probes reject an incorrect current password and accept a valid change. Subsequent login uses the new password. Do not infer immediate revocation of other existing JWTs.

**Evidence / success check:** Profile before/after, redacted update outcomes, login outcomes without passwords, field editability observation.

**Acceptance basis:** Current UI username editing and separate backend password contract. API-only checks do not establish a password-change UI or its usability.

**Sources:** [apps/student-app/src/pages/ProfileWalletPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/ProfileWalletPage.tsx) · [services/user-service/src/users/user-module.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/users/user-module.ts) · [apps/student-app/src/hooks/useAuthSession.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/hooks/useAuthSession.ts)

### UAT-A06

**Goal:** Clear sensitive form state after logout and self-deletion  
**Personas:** PA, PD · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; disposable new account registered in this browser; no open errands or retained evidence required.

**Actions:**

1. Register, log out, and return to the sign-up view.
2. Record whether previous password fields or personal fixture values remain populated.
3. With a separate disposable account, use Delete Account and confirm. Inspect the success modal, click Return to Login, then inspect the login/signup screen.

**Expected result:** Deletion removes the account from subsequent account reads/login; Return to Login clears local browser session state. This does not claim immediate revocation of every pre-issued downstream JWT. Proposed UX/privacy expectation: logged-out credential fields are cleared. Check existing issue #170 before calling it a new defect.

**Evidence / success check:** Screenshots with all passwords redacted, field-empty booleans rather than secret values, logout/delete HTTP outcome.

**Acceptance basis:** Deletion authorization is an implementation contract. Form clearing is a regression/UX expectation tracked in issue #170.

**Sources:** [apps/student-app/src/hooks/useAuthSession.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/hooks/useAuthSession.ts) · [apps/student-app/src/pages/AuthGatePage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/AuthGatePage.tsx) · [services/user-service/src/users/user-module.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/users/user-module.ts) · [issues/170](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/170)

### UAT-A07

**Goal:** Open Profile directly and navigate without a mouse  
**Personas:** PE, PF · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; logged-in student; desktop and 390px viewport; keyboard-only pass.

**Actions:**

1. Open or reload /?tab=profile directly.
2. Check whether username and supported Profile actions load without clicking Profile again. Wallet is a separate mode; navigate there separately if checking its content.
3. Tab through navigation and forms, use Enter/Space, and record accessible names, focus visibility and any trap.

**Expected result:** Proposed usability target: the direct Profile route is usable after reload and core controls can be reached with visible focus. Record the actual behaviour; a keyboard pass is not a full accessibility compliance audit.

**Evidence / success check:** Direct URL, screenshot before extra clicks, requests made, keyboard action log and specific inaccessible controls if any.

**Acceptance basis:** Proposed discoverability/accessibility checks grounded in current UI routes, not an asserted conformance standard.

**Sources:** [apps/student-app/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/App.tsx) · [apps/student-app/src/pages/ProfileWalletPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/ProfileWalletPage.tsx) · [apps/student-app/src/pages/AuthGatePage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/AuthGatePage.tsx)

## Journey B: Requesting an errand

### UAT-B01

**Goal:** Choose an active pickup spot and carry selection into Post  
**Personas:** PA, PB · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; one active and one inactive synthetic supplier; logged-in requester.

**Actions:**

1. Open Spots, inspect category/zone badges, and use the single text search field with name, category and zone queries. Do not assume separate category/zone filter controls.
2. Choose an active pickup location using its errand action.
3. Inspect the selected pickup and zone on Post; compare the inactive location affordance.

**Expected result:** Active supplier selection carries to the post form. An unavailable supplier is not presented as a valid new pickup choice. Record discoverability and terminology without assuming the user knows service names.

**Evidence / success check:** Spots/Post screenshots, supplier IDs and active state, selected-value check.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/pages/SpotsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/SpotsPage.tsx) · [apps/student-app/src/pages/PostErrandPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/PostErrandPage.tsx) · [apps/student-app/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/App.tsx) · [services/supplier-service/src/suppliers/supplierService.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/supplier-service/src/suppliers/supplierService.ts)

### UAT-B02

**Goal:** Publish one valid errand and verify reservation  
**Personas:** PB, PD · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; requester R has available 100/escrow 0; active supplier; no pending request; reward 10, duration 30.

**Actions:**

1. Fill pickup, item, drop-off, notes, reward 10 and duration 30.
2. Submit once and capture PENDING feedback.
3. Wait for the same order to reach OPEN, then inspect Tasks and wallet.

**Expected result:** The API returns 202/PENDING, then the reservation saga produces OPEN. Requester wallet becomes available 90/escrow 10. One form submission yields one recorded order; do not call 202 publication success.

**Evidence / success check:** Order ID, timestamped 202→OPEN observations, wallet/ledger checkpoint, UI feedback at both stages.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/pages/PostErrandPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/PostErrandPage.tsx) · [apps/student-app/src/orders/useOrderSubmission.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/orders/useOrderSubmission.ts) · [services/order-service/src/orders/order.service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.service.ts) · [services/order-service/src/orders/order.routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.routes.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [scripts/uat/uat-cdc.mjs](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/scripts/uat/uat-cdc.mjs)

### UAT-B03

**Goal:** Correct invalid reward, duration and required fields  
**Personas:** PB, PH · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; logged-in requester, active supplier, funds 100.

**Actions:**

1. Try empty item/drop-off, reward 0/fractional reward and duration 29 or 1441.
2. Record which failures are caught before submission and which by the service.
3. Correct to valid whole values and submit a fresh fixture.

**Expected result:** Unsupported values cannot create a valid order. Supported duration is 30–1440 whole minutes and reward is a positive integer. Correction is possible without losing unrelated fields. Do not bypass browser controls except in a separately labelled API validation check.

**Evidence / success check:** Form validation screenshots, attempted values, network request/no-request evidence and final order outcome.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/pages/PostErrandPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/PostErrandPage.tsx) · [services/order-service/src/orders/order.service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.service.ts)

### UAT-B04

**Goal:** Explain insufficient credits and rejected publication  
**Personas:** PD, PE · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; requester available 5; valid errand reward 10; use legitimate fixture transactions to establish balance.

**Actions:**

1. Attempt to post the 10-credit errand.
2. Observe any client-side refusal or, if submitted, PENDING→REJECTED with reason.
3. Return to Tasks/wallet and confirm no published OPEN errand or retained reservation.

**Expected result:** The user cannot spend unavailable credits. If the request reaches the saga, rejection must be distinguished from successful publication and final balances remain consistent. Record the actual client guard path rather than requiring a 202 when the UI blocks first.

**Evidence / success check:** Initial/final wallet, refusal/rejection message, order status if created and relevant ledger rows.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/pages/PostErrandPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/PostErrandPage.tsx) · [apps/student-app/src/orders/useOrderSubmission.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/orders/useOrderSubmission.ts) · [services/order-service/src/orders/order.service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.service.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts)

### UAT-B05

**Goal:** Refresh supplier availability before posting  
**Personas:** PB, PH · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; requester viewing a currently active synthetic supplier; admin in independent context.

**Actions:**

1. Keep student page open while admin deactivates that supplier.
2. Navigate to Spots/Post without a page reload and attempt selection/submission.
3. Refresh explicitly and compare the result.

**Expected result:** Server refuses a new errand for an inactive supplier. Proposed UX expectation: stale selectable suppliers are refreshed or clearly rejected without suggesting successful publication. Track issue #171 rather than filing duplicate work.

**Evidence / success check:** Both contexts and supplier state timestamps, selectable state before/after reload, post response.

**Acceptance basis:** Backend refusal is a current contract; freshness/discoverability is a regression target from issue #171.

**Sources:** [apps/student-app/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/App.tsx) · [apps/student-app/src/pages/SpotsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/SpotsPage.tsx) · [services/order-service/src/orders/order.service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.service.ts) · [services/supplier-service/src/suppliers/supplierService.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/supplier-service/src/suppliers/supplierService.ts) · [issues/171](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/171)

### UAT-B06

**Goal:** Prevent accidental resubmission while publication is pending  
**Personas:** PH, PB · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; fresh requester and valid form; test-controlled delay of the reservation response, not a shared outage.

**Actions:**

1. Click Submit repeatedly before the first request resolves.
2. Observe form/button disabled state and pending status.
3. Restore the delayed path and inspect all orders and holds associated with the attempt.

**Expected result:** The frontend busy state suppresses repeated normal form actions while posting/resolving. Inspect order IDs and balances for accidental duplicates. This does not establish server-side idempotency for replayed HTTP creation requests.

**Evidence / success check:** Click/request counts, busy-state screenshot, resulting order IDs, ledger holds.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/pages/PostErrandPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/PostErrandPage.tsx) · [apps/student-app/src/orders/useOrderSubmission.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/orders/useOrderSubmission.ts) · [services/order-service/src/orders/order.routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.routes.ts) · [services/order-service/src/orders/order.service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.service.ts)

### UAT-B07

**Goal:** Understand long descriptions, instructions and mobile posting  
**Personas:** PB, PE · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; 390px viewport; long but valid description/notes/drop-off; active supplier.

**Actions:**

1. Enter long valid text and adjust reward/duration using accessible controls.
2. Complete the form without horizontal page scrolling or hidden primary action.
3. Open the resulting detail page and expand any truncated instructions.

**Expected result:** Required content and the posting action remain reachable. Stored details match submitted values. Proposed usability target: no essential instruction is permanently truncated at 390px; technical wording such as M3 should be recorded for user-language review.

**Evidence / success check:** Mobile screenshots, viewport dimensions, input/output comparison and count of extra actions needed to reveal details.

**Acceptance basis:** Field limits are current contracts; mobile readability and plain-language findings are proposed UX evaluations.

**Sources:** [apps/student-app/src/pages/PostErrandPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/PostErrandPage.tsx) · [apps/student-app/src/errand/ErrandDetailsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/ErrandDetailsPage.tsx)

## Journey C: Fulfilling an errand

### UAT-C01

**Goal:** Discover an errand and accept as an eligible courier  
**Personas:** PC, PA · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; OPEN reward 10 order owned by R; independent courier C; unexpired deadline.

**Actions:**

1. Browse Feed and open the order detail.
2. Read pickup, destination, reward and current state; accept with a valid contact note.
3. Inspect Tasks accepted and requester updates.

**Expected result:** Only C becomes assigned and state is ACCEPTED. Acceptance does not itself award credits. The UI provides a clear next supported action and identifies the other participant.

**Evidence / success check:** Accept response, assigned courier/order version, requester/courier screenshots, wallet unchanged at acceptance.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/pages/FeedPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/FeedPage.tsx) · [apps/student-app/src/errand/ErrandDetailsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/ErrandDetailsPage.tsx) · [services/order-service/src/repositories/order.repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts)

### UAT-C02

**Goal:** Handle two competing couriers without duplicate assignment  
**Personas:** PC, PH · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; one unexpired OPEN order, distinct eligible C and C2 browser contexts.

**Actions:**

1. Bring both couriers to the same unclaimed order.
2. Coordinate their accept clicks as closely as possible and capture dispatch times.
3. Refresh both views and inspect the authoritative order.

**Expected result:** Exactly one accepts; the loser sees a conflict and can recover to a current list/detail state. Persisted courier is unique. This two-browser UX check does not substitute for issue #64's synchronized 20-courier concurrency suite.

**Evidence / success check:** Both responses and UI messages, timestamps, winner ID and one resulting assignment.

**Acceptance basis:** Current single-winner contract; two-client scope only.

**Sources:** [apps/student-app/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/App.tsx) · [apps/student-app/src/pages/FeedPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/FeedPage.tsx) · [services/order-service/src/repositories/order.repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts) · [issues/64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64)

### UAT-C03

**Goal:** Complete pickup and delivery in the correct order  
**Personas:** PC, PE · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; C assigned to ACCEPTED order; R in another context.

**Actions:**

1. Use Mark Picked Up and inspect status/available actions.
2. Use Mark Delivered and inspect both participants' views.
3. Try an out-of-sequence or wrong-actor action only through supported visible controls, with API probes separately labelled.

**Expected result:** Assigned courier progresses ACCEPTED → IN_TRANSIT → DELIVERED. Requester sees delivery awaiting confirmation. Unsupported actor/state mutations are refused; delivery alone does not prove payment.

**Evidence / success check:** Step screenshots, order status transitions, notification observations and refusal response if probed.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/errand/ErrandDetailsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/ErrandDetailsPage.tsx) · [apps/student-app/src/errand/details.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/details.ts) · [services/order-service/src/repositories/order.repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts)

### UAT-C04

**Goal:** Confirm delivery and distinguish completion from payout  
**Personas:** PC, PD · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; DELIVERED order, reward 10, reserved requester funds, R and C contexts.

**Actions:**

1. R confirms delivery.
2. Record immediate order status and payment wording for each participant.
3. Wait for the actual Credit settlement and receipt, then inspect both wallets and ledger.

**Expected result:** Order becomes COMPLETED before or independently of the async payout. After settlement R escrow drops 10 and C available/earned increase 10. UI wording must not be treated as ledger evidence.

**Evidence / success check:** Order response plus timestamped ledger/wallet/receipt progression and both UI messages.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/errand/details.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/details.ts) · [apps/student-app/src/errand/ErrandDetailsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/ErrandDetailsPage.tsx) · [services/order-service/src/repositories/order.repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [services/notification-service/src/notifications/policy.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/policy.ts)

### UAT-C05

**Goal:** Drop an accepted errand and allow a new courier  
**Personas:** PC, PF · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; C assigned in ACCEPTED state; C2 eligible; reward already held; record original expiresAt and ensure sufficient unexpired time for reassignment.

**Actions:**

1. C uses the supported unassign/drop action.
2. Check that the order returns OPEN with its original expiresAt and that the requester receives its update; explicitly refresh/fetch Feed as C2.
3. While still unexpired, C2 accepts; inspect participant identity, escrow and chat permissions separately.

**Expected result:** Unassignment clears Order courier fields and returns OPEN with the original expiry, without refunding/re-reserving the same held reward. A later Feed fetch includes it only while it remains unexpired. The original baseline did not poll Feed; current source does, as described below. C2 becomes courier on successful reacceptance. Chat policy is checked in H04, not inferred from Order membership alone.

**Evidence / success check:** Before/after order fields, held credit balance, two couriers' UI and reassignment event.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/errand/ErrandDetailsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/ErrandDetailsPage.tsx) · [services/order-service/src/repositories/order.repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [services/chat-service/src/conversations/events.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/events.ts)

**Current-source supplement (`d2f750b`):** With C2 on a visible Feed, first observe the next quiet poll or visibility-return fetch before using the original manual refresh/navigation fallback. Polling runs every 15 seconds only while Feed is on screen with no focused order. Original expiry and escrow expectations are unchanged; record automatic and manual discovery separately. [Current Feed fetch and polling](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/App.tsx#L353-L403).


### UAT-C06

**Goal:** Cancel before pickup and explain unavailable cancellation later  
**Personas:** PD, PE · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; separate OPEN, ACCEPTED and IN_TRANSIT fixtures owned by R.

**Actions:**

1. Cancel the OPEN fixture and inspect its history.
2. Cancel the ACCEPTED fixture and inspect courier feedback.
3. Open the IN_TRANSIT fixture as requester and inspect permitted actions; label any API refusal separately.

**Expected result:** Requester cancellation is allowed for OPEN/ACCEPTED, not after pickup. Refund occurs asynchronously after cancellation. The user can understand why cancellation is unavailable and what supported route remains.

**Evidence / success check:** State/action matrix screenshots, cancel/refusal responses, eventual refund checkpoints.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/errand/details.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/details.ts) · [apps/student-app/src/errand/ErrandDetailsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/ErrandDetailsPage.tsx) · [services/order-service/src/repositories/order.repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts)

### UAT-C07

**Goal:** Return to the originating list and inspect phone detail layout  
**Personas:** PF, PB · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; detail accessible from Feed, Tasks and an Alert; 1440px and 390px viewports.

**Actions:**

1. Open an errand from each source, then use Back→Forward→Back and refresh on detail.
2. Inspect whether the original tab/filter is restored.
3. At 390px inspect participant timestamp, long names, next action and chat scrolling.

**Expected result:** Navigation returns to the intended source state without losing essential context. Mobile details remain readable. PR #196 has merged participant timestamp wrapping; verify its layout in a new run.

**Evidence / success check:** Navigation URL/history trace, screenshots per origin/viewport, clipping/scroll observations.

**Acceptance basis:** Navigation and timestamp wrapping are implemented in source; actual browser behavior still requires this run.

**Sources:** [apps/student-app/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/App.tsx) · [apps/student-app/src/errand/ErrandDetailsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/ErrandDetailsPage.tsx) · [issues/195](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/195) · [pull/196](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/196)

**Current-source supplement (`d2f750b`):** Participant metadata now uses `break-words` instead of truncation. At 390px verify the full Accepted/Posted timestamp is readable without horizontal overflow or obstruction by the contact control. [Current participant markup](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/errand/ErrandDetailsPage.tsx#L74-L94).


## Journey D: Credits and transactions

### UAT-D01

**Goal:** Understand first-use wallet initialization  
**Personas:** PA, PD · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; fresh registered account; Credit and User CDC normally healthy.

**Actions:**

1. Sign in immediately after registration and observe the wallet label.
2. Poll the own-wallet read until grant appears or the recorded test deadline expires.
3. Inspect one welcome-grant ledger entry and explain the available/held values using only visible wording.

**Expected result:** A fresh account eventually receives one 100-credit grant. A temporary 404/initializing state is distinct from zero balance or permanent failure. Record how clearly the UI communicates the wait.

**Evidence / success check:** Registration/grant timestamps, wallet responses, one WELCOME_GRANT row and initialization screenshot.

**Acceptance basis:** Grant contract is current; comprehensibility is an exploratory UX check. Existing issue #168 is historical evidence to recheck.

**Sources:** [services/user-service/src/auth/auth-module.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/auth/auth-module.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [services/credit-service/src/credits/routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/routes.ts) · [apps/student-app/src/pages/ProfileWalletPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/ProfileWalletPage.tsx) · [issues/168](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/168)

### UAT-D02

**Goal:** Reconcile held credits with one open errand  
**Personas:** PD, PE · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; fresh requester 100/0; one 10-credit OPEN fixture from B02.

**Actions:**

1. Open Wallet and inspect available versus held credits.
2. Find the matching hold in transaction history.
3. Compare the displayed order and ledger identifiers with the fixture record.

**Expected result:** Requester displays 90 available and 10 held with one ESCROW_HOLD effect. Held credits are not represented as permanently lost or already earned by the courier.

**Evidence / success check:** Wallet screenshot, hold row and linked order identifier, baseline arithmetic.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/pages/ProfileWalletPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/ProfileWalletPage.tsx) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [services/credit-service/src/credits/routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/routes.ts)

### UAT-D03

**Goal:** Verify settled balances and transaction labels  
**Personas:** PD, PC · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; R and C start 100/0, C earned 0; 10-credit order completed then settled.

**Actions:**

1. Inspect both wallets after confirmed settlement.
2. Locate hold and payout entries for that order.
3. Compare the settlement receipt wording with the ledger and balance delta.

**Expected result:** R finishes 90 available/0 held; C finishes 110 available and 10 earned. Earned is cumulative metadata, not an extra spendable balance. ESCROW_RELEASE means courier payout, not requester refund.

**Evidence / success check:** Before/after wallets, order-scoped ledger entries, beneficiary receipt and sum-of-available-plus-held calculation.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [apps/student-app/src/pages/ProfileWalletPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/ProfileWalletPage.tsx) · [services/notification-service/src/notifications/policy.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/policy.ts)

### UAT-D04

**Goal:** Verify refund after cancellation or expiry  
**Personas:** PD, PB · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; two fresh 10-credit held fixtures: one cancellable OPEN and one near-expiry fixture created by approved test setup.

**Actions:**

1. Cancel the first fixture; allow the second to expire without a courier.
2. Inspect immediate order feedback, then wait for refund processing.
3. Reconcile each order's hold/refund against its own baseline.

**Expected result:** Each refunded requester returns to the pre-hold available balance and zero held for that order. Refund effects/receipts are not duplicated. Expiry is controlled by the server/sweeper; do not change a shared clock.

**Evidence / success check:** State timestamps, per-order ESCROW_HOLD/ESCROW_REFUND rows, wallet deltas and receipts.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [services/order-service/src/repositories/order.repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [services/notification-service/src/notifications/policy.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/policy.ts)

### UAT-D05

**Goal:** Protect limited funds across concurrent legitimate errands  
**Personas:** PD, PH · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; isolated requester with 100 available; six distinct 30-credit submissions, independent IDs.

**Actions:**

1. Submit the six legitimate requests concurrently through a clearly labelled API supplement or coordinated browser contexts.
2. Wait for all reservation outcomes.
3. Inspect every order, ledger effect and final wallet.

**Expected result:** No negative funds: at most three 30-credit reservations succeed. If all three affordable holds complete and none terminates, the wallet is 10 available/90 held. Remaining requests are rejected/refused with explanations. Record infrastructure failures separately from insufficient-credit outcomes. This is a focused accounting supplement, not the 100-attempt issue #64 suite.

**Evidence / success check:** Request/response manifest, all order outcomes, wallet baseline/final and ledger effects.

**Acceptance basis:** Existing credit constraint; API supplementation must be labelled separately from browser UAT.

**Sources:** [services/order-service/src/orders/order.service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.service.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [issues/64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64)

### UAT-D06

**Goal:** Prevent duplicate financial effects on event replay  
**Personas:** PD, PH · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; isolated broker/database; known completed reservation fixture and captured nonsecret event envelope.

**Actions:**

1. Replay exactly the same event ID and payload after its first successful effect.
2. Repeat for grant, reservation, settlement and refund fixtures, keeping each fixture independent.
3. Observe visible wallet/receipt and inspect effect/dedup records.

**Expected result:** Identical delivery produces no second financial effect or duplicate receipt. Conflicting same-ID content is not treated as an identical replay. This is a technical supplement; browser observations alone cannot prove transactional deduplication.

**Evidence / success check:** Event IDs/fingerprints, before/after wallet/ledger/outbox counts and UI receipt count; no credentials in exported evidence.

**Acceptance basis:** Current event-processing contract; complements but does not complete issue #64.

**Sources:** [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [services/notification-service/src/notifications/events.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/events.ts) · [issues/64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64)

### UAT-D07

**Goal:** Browse a populated ledger without confusing totals  
**Personas:** PF, PD · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; own account with sufficient legitimate ledger history for multiple pages; another account has different activity.

**Actions:**

1. Open Wallet and use all supported history navigation.
2. Compare visible items to own-ledger API results and check repeat/skip behaviour.
3. Switch tabs and return, recording loading state and preserved balances.

**Expected result:** History belongs only to the current user and distinguishes grants, holds, payouts and refunds. Record current paging controls and any unimplemented paging expectation as a gap, not an invented capability. A refreshing wallet should not be interpreted as a financial change.

**Evidence / success check:** Ledger IDs across views/pages, network calls and wallet/loading screenshots.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/pages/ProfileWalletPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/ProfileWalletPage.tsx) · [services/credit-service/src/credits/routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/routes.ts) · [apps/student-app/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/App.tsx)

## Journey E: Notifications and attention

### UAT-E01

**Goal:** Receive relevant alerts for the delivery lifecycle  
**Personas:** PB, PC · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; R and C logged in; one fresh accepted-to-delivered lifecycle.

**Actions:**

1. C accepts, picks up and delivers while R watches another tab/view.
2. Inspect badge, toast, inbox and linked errand after each event.
3. Compare message actor, recipient and suggested next action.

**Expected result:** Requester receives relevant acceptance/pickup/delivery alerts. Delivered directs the requester to review/confirm. Actor self-alert suppression and real recipient policy are checked rather than assuming every user receives every event.

**Evidence / success check:** Event/order IDs, recipient identities, screenshot and send/arrival timestamps without calling observed latency a service SLO.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [services/notification-service/src/notifications/policy.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/policy.ts) · [apps/student-app/src/notifications/useNotifications.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/notifications/useNotifications.ts) · [apps/student-app/src/pages/AlertsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/AlertsPage.tsx) · [apps/student-app/src/errand/ErrandDetailsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/ErrandDetailsPage.tsx)

### UAT-E02

**Goal:** Use All/Unread and separately verify API-only inbox views  
**Personas:** PE, PF · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; mixture of informational, delivered-action and financial-receipt notifications for one user.

**Actions:**

1. In the browser switch between the visible All and Unread tabs. Record that Action needed and Important tabs are intentionally hidden at this baseline.
2. As a separately labelled API supplement, query the same authenticated account with view=action_needed and view=important; capture returned IDs and counts.
3. Complete a DELIVERED fixture, wait for the notification projection, then query action_needed again and inspect the visible notification action in All.

**Expected result:** Visible tabs are All and Unread only. API-only filtering follows the server contracts: a delivered action ceases to be current after projected state advances beyond DELIVERED. The global unread count can include records outside an API-filtered view. Hidden tabs are not a defect or an unmet approved UI requirement.

**Evidence / success check:** Browser tab screenshot and All/Unread requests; separately labelled API view responses before/after terminal projection; global unread count and visible action wording.

**Acceptance basis:** Current browser configuration intentionally hides Action needed/Important while server/helper support remains. API checks are technical supplements, not simulated clicks on nonexistent controls.

**Sources:** [apps/student-app/src/pages/AlertsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/AlertsPage.tsx) · [apps/student-app/src/notifications/inbox.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/notifications/inbox.ts) · [services/notification-service/src/notifications/routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/routes.ts) · [services/notification-service/src/notifications/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/store.ts)

### UAT-E03

**Goal:** Synchronize individual and bulk read state  
**Personas:** PF, PE · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; same account in two browser contexts; multiple unread alerts.

**Actions:**

1. Mark one alert read and observe both contexts.
2. Repeat the read action and then mark all read.
3. Reload both views and verify persisted counts/state.

**Expected result:** Read state is user-scoped and persists. Repeated read retains original readAt. Other tabs reconcile after INBOX_CHANGED; no other account's inbox is modified.

**Evidence / success check:** Notification IDs/readAt before/after, two-context screenshots, unread responses.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/notifications/useNotifications.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/notifications/useNotifications.ts) · [services/notification-service/src/notifications/routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/routes.ts) · [services/notification-service/src/notifications/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/store.ts) · [services/notification-service/src/ws/hub.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/ws/hub.ts)

### UAT-E04

**Goal:** Catch up after disconnection without duplicate alerts  
**Personas:** PF, PB · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; R online with known inbox cursor/state; C can advance an errand independently.

**Actions:**

1. Disconnect R's browser while C generates valid lifecycle events.
2. Reconnect and allow reauthentication and REST catch-up.
3. Compare inbox IDs and unread totals to server state.

**Expected result:** Stored missed alerts become visible after catch-up without repeated rows for the same event. WebSocket reconnection is not proof of catching up until REST/inbox state matches.

**Evidence / success check:** Disconnect/reconnect times, alert IDs before/after, RESTresponses and visible connection feedback.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/notifications/useNotifications.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/notifications/useNotifications.ts) · [services/notification-service/src/notifications/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/store.ts) · [services/notification-service/src/ws/hub.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/ws/hub.ts)

### UAT-E05

**Goal:** Keep historic alerts separate from current actions  
**Personas:** PF, PD · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; isolated event fixture with a newer Order version already applied and an older valid event available.

**Actions:**

1. Deliver the older valid event after the newer state.
2. Inspect visible notification history and push/toast; separately query the API-only action_needed view.
3. Open the linked errand to inspect current status.

**Expected result:** An older version can remain historic information without reverting the order projection or pushing a stale action. Inbox ordering reflects storage arrival, so it is not proof of business-event chronology.

**Evidence / success check:** Version/event/arrival timestamps, stored notification, push observation and current detail state.

**Acceptance basis:** Technical event-order supplement; no observed result is claimed until the isolated event run executes.

**Sources:** [services/notification-service/src/notifications/events.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/events.ts) · [services/notification-service/src/notifications/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/store.ts) · [apps/student-app/src/notifications/inbox.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/notifications/inbox.ts)

### UAT-E06

**Goal:** Distinguish order outcome from actual payment receipt  
**Personas:** PD, PC · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; terminal-order event can be observed before Credit receipt in an isolated controlled-delay fixture.

**Actions:**

1. Complete or cancel an errand while Credit processing is temporarily delayed.
2. Read all resulting order alerts and detail messages.
3. Resume Credit and compare the later settlement/refund receipt.

**Expected result:** Order terminal feedback does not serve as proof that credits moved. Financial receipt names the actual beneficiary and agrees with wallet/ledger after processing. Record any premature payout/refund claim as a distinct finding.

**Evidence / success check:** Before/after Credit snapshots, delayed/receipt timestamps and exact visible wording.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [services/notification-service/src/notifications/policy.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/policy.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [apps/student-app/src/errand/details.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/details.ts) · [apps/admin-portal/src/components/OrderStatusBadge.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/components/OrderStatusBadge.tsx)

### UAT-E07

**Goal:** Navigate and paginate a busy inbox on mobile  
**Personas:** PF, PE · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; more than one notification page; 390px and 1440px; long but valid actor/message text.

**Actions:**

1. Open the bell and Alerts from relevant screens, then load additional items.
2. Use filters, open an errand and return to the inbox.
3. Use keyboard/focus controls and inspect long text and loading/error/empty states.

**Expected result:** Every loaded alert is reachable without duplicate/omitted IDs or hidden essential actions. Record rendering, badge context and filter preservation as usability observations. Do not reuse the withdrawn badge observation in PR #196 as a proven defect.

**Evidence / success check:** IDs across pages, mobile/desktop screenshots, history/focus trace and error-state screenshot if injected.

**Acceptance basis:** Current pagination/view contracts plus proposed readability/discoverability checks.

**Sources:** [apps/student-app/src/pages/AlertsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/AlertsPage.tsx) · [apps/student-app/src/notifications/useNotifications.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/notifications/useNotifications.ts) · [apps/student-app/src/notifications/inbox.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/notifications/inbox.ts) · [apps/student-app/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/App.tsx) · [pull/196](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/196)

## Journey F: Administrative workflows

### UAT-F01

**Goal:** Enforce administrative access and explain denial  
**Personas:** PG, PH · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; admin, ordinary student and unauthenticated contexts.

**Actions:**

1. Open /admin/ without a session and sign in as a student.
2. Attempt the supported administration entry path and inspect denial.
3. Sign in as admin and verify only the intended account can perform a harmless fixture read/mutation.

**Expected result:** Administrative mutations require ADMIN. Student/anonymous requests are refused, while the UI gives a usable sign-in/denial path. A visible menu is not authorization evidence.

**Evidence / success check:** Role-tagged screenshots, redacted request status and test fixture audit.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/admin-portal/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/App.tsx) · [services/user-service/src/persistence/user-repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/persistence/user-repository.ts) · [services/supplier-service/src/suppliers/supplierService.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/supplier-service/src/suppliers/supplierService.ts) · [services/order-service/src/orders/order.routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.routes.ts)

### UAT-F02

**Goal:** Create, edit and retire a supplier safely  
**Personas:** PG · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; admin and disposable uniquely named supplier fixture.

**Actions:**

1. Create a valid supplier, then try a missing required field and duplicate location.
2. Edit the valid supplier and toggle availability.
3. Use soft deletion; test permanent deletion only on the disposable fixture after recording confirmation wording.

**Expected result:** Valid changes persist, invalid/duplicate input is refused, and soft-inactive differs from permanent removal. Student pickup behaviour reflects the authoritative supplier state. Permanent deletion is limited to this disposable isolated fixture.

**Evidence / success check:** CRUD responses, supplier before/after, dialog wording and student directory result.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/admin-portal/src/pages/SuppliersPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/pages/SuppliersPage.tsx) · [services/supplier-service/src/suppliers/supplierService.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/supplier-service/src/suppliers/supplierService.ts) · [apps/student-app/src/pages/SpotsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/SpotsPage.tsx)

### UAT-F03

**Goal:** Handle directory outage without implying real cached data  
**Personas:** PG · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; isolated admin Supplier API path can be made unavailable; no shared records affected.

**Actions:**

1. In the isolated stack, make Supplier listing unavailable and open the admin Suppliers page.
2. Record the warning, displayed record identities and enabled actions; compare any supposed cache with previously loaded real fixtures.
3. Restore Supplier, explicitly click Refresh from API, and verify that real records return. Do not assume automatic retry.

**Expected result:** Proposed UX expectation: a failed load must not present hardcoded examples as verified live or previously cached records. Record actual fallback behaviour and distinguish any fake IDs from real fixture IDs.

**Evidence / success check:** Failed request, displayed row IDs/names, alert text and mutation-control states, recovery response.

**Acceptance basis:** Static-risk reproduction and proposed truthful-data UX expectation, not a claimed observed failure.

**Sources:** [apps/admin-portal/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/App.tsx) · [apps/admin-portal/src/pages/SuppliersPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/pages/SuppliersPage.tsx)

### UAT-F04

**Goal:** Manage users while preserving admin guards  
**Personas:** PG · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; at least two enabled admins and disposable student fixtures; isolated accounts only.

**Actions:**

1. Search/filter/sort users including status and inspect pagination.
2. Toggle a disposable student’s role/status and verify persisted state. Using the current admin’s own row, open Downgrade, acknowledge its confirmation, submit and record the backend self-demotion refusal.
3. With separate isolated fixtures, verify the last enabled admin cannot be disabled and the last admin cannot be deleted/demoted. Do not conflate enabled-admin and total-admin guards.

**Expected result:** Permitted changes persist. Self-demotion is refused; disabling preserves an enabled admin, while deletion/demotion follow the current total-admin guard. Sorting is evaluated against displayed values. Previously issued JWT behaviour is tested separately in G05.

**Evidence / success check:** Before/after user records, refusal responses, sorted list screenshot and fixture isolation proof.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/admin-portal/src/pages/UsersPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/pages/UsersPage.tsx) · [services/user-service/src/persistence/user-repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/persistence/user-repository.ts)

### UAT-F05

**Goal:** Apply order overrides with an audit reason  
**Personas:** PG, PD · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; separate ACCEPTED, IN_TRANSIT and DELIVERED fixtures, admin plus affected participants.

**Actions:**

1. Locate eligible order rows/cards in Errands & Orders. Use independent fixtures for ACCEPTED Unassign/Cancel, IN_TRANSIT Dispute Cancel and DELIVERED Force Complete/Dispute Cancel.
2. Click an available override to open its action modal, verify blank-reason validation, then submit a valid audit reason for that fixture. There is no separate admin order-detail page.
3. Verify resulting Order state, asynchronous credit/notification outcomes and recorded reason; separately change a fixture from another session before submitting its stale modal and inspect the conflict/reload path.

**Expected result:** Admin overrides require a reason and valid state. Unassign returns an ACCEPTED order to OPEN; completion requires DELIVERED; cancellation/refund is distinct from completion/payout. UI badges must not substitute for confirmed Credit state.

**Evidence / success check:** Action modal, reason validation, authoritative transitions, participant alerts and eventual ledger.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/admin-portal/src/pages/OrdersPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/pages/OrdersPage.tsx) · [apps/admin-portal/src/components/OrderStatusBadge.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/components/OrderStatusBadge.tsx) · [services/order-service/src/orders/order.service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.service.ts) · [services/order-service/src/repositories/order.repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts)

### UAT-F06

**Goal:** Read service health honestly, including chat coverage  
**Personas:** PG · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; healthy full stack, then one isolated dependency intentionally unavailable.

**Actions:**

1. Open Microservice Health and record all displayed cards and claims, including the separately hardcoded gateway indicator.
2. Use Probe Now; in the isolated stack, interrupt one displayed service and verify its liveness/readiness feedback.
3. Compare coverage with all six services. Chat has internal /health and /ready but no gateway health proxy route at this baseline: use a separately labelled isolated direct probe or record that limitation, then restore the service.

**Expected result:** Displayed status reflects the probes actually performed. The current dashboard covers five services; it must not be treated as proof that Chat or the whole event pipeline is ready. Missing Chat coverage is recorded without inventing /api/health/chat routes.

**Evidence / success check:** Dashboard screenshot, endpoint/status table, known omitted services and recovery timestamps.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/admin-portal/src/pages/HealthPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/pages/HealthPage.tsx) · [apps/admin-portal/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/App.tsx) · [docker-compose.yml](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/docker-compose.yml) · [gateway/nginx.conf](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/gateway/nginx.conf)

### UAT-F07

**Goal:** Perform routine administration on a narrow viewport  
**Personas:** PG, PE · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; 390px viewport, keyboard-only supplement, fixture users/suppliers/orders.

**Actions:**

1. At the narrow viewport, use Supplier View full details or Edit details; inspect required-field validation in the edit modal and cancel without saving.
2. In Users, open an Upgrade/Downgrade or Delete confirmation, then cancel without confirming; verify no mutation. There is no generic user detail/edit dialog.
3. From an eligible Order row/card, open its action modal and verify reason field, confirmation and cancellation controls remain reachable with keyboard and narrow layout.

**Expected result:** Routine controls and validation remain usable without trapped focus or missing confirmation controls. Cancelling a form causes no mutation. Accessibility findings require specific control evidence, not a general compliance score.

**Evidence / success check:** Mobile screenshots, focus/key trace, no-write network record for cancel and unchanged fixture data.

**Acceptance basis:** Proposed mobile/keyboard usability checks over existing workflows.

**Sources:** [apps/admin-portal/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/App.tsx) · [apps/admin-portal/src/pages/UsersPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/pages/UsersPage.tsx) · [apps/admin-portal/src/pages/SuppliersPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/pages/SuppliersPage.tsx) · [apps/admin-portal/src/pages/OrdersPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/pages/OrdersPage.tsx)

## Journey G: Failure recovery and cross-client behaviour

### UAT-G01

**Goal:** Recover when a creation response is lost after commit  
**Personas:** PH, PD · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; isolated test proxy can suppress only a successful Order creation response after upstream persistence; valid funded requester.

**Actions:**

1. Submit once and suppress the response after commit, recording the committed order ID outside the user view.
2. Observe timeout/uncertainty feedback and inspect Tasks/activity before retrying.
3. If evaluating retry risk, replay once in the disposable fixture and record all resulting order IDs/holds.

**Expected result:** Reconciliation can locate the committed request. Creation has no idempotency-key guarantee; a repeated POST can create a second order. Proposed UX target: make uncertainty clear and guide reconciliation before blind retry.

**Evidence / success check:** Proxy commit/drop trace, UI feedback, activity result, request/order/hold mapping.

**Acceptance basis:** Known contract limitation plus proposed uncertainty UX; do not require identical replay success.

**Sources:** [apps/student-app/src/orders/useOrderSubmission.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/orders/useOrderSubmission.ts) · [services/order-service/src/orders/order.routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.routes.ts) · [services/order-service/src/orders/order.service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/orders/order.service.ts) · [issues/64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64)

### UAT-G02

**Goal:** Explain slow or unavailable authentication and service APIs  
**Personas:** PA, PE · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; dedicated isolated stack; restartable service and recorded baseline health.

**Actions:**

1. Delay or stop User Service before opening student and admin pages.
2. Record time to useful feedback, then restore it and attempt sign-in.
3. Repeat a focused read-path outage for Supplier or Order without deleting data.

**Expected result:** Record actual latency and recovery, including spinners, errors and retries. Proposed usability target: clear failure/recovery guidance rather than indefinite waiting. Existing issues #169/#173 reports are evidence to recheck, not current-run results.

**Evidence / success check:** Timers, screenshots, network outcomes, exact stopped/restored component and gateway health.

**Acceptance basis:** Failure communication evaluation; no new response-time SLO is assumed.

**Sources:** [apps/student-app/src/hooks/useAuthSession.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/hooks/useAuthSession.ts) · [apps/admin-portal/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/admin-portal/src/App.tsx) · [gateway/nginx.conf](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/gateway/nginx.conf) · [issues/169](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/169) · [issues/173](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/173)

### UAT-G03

**Goal:** Recover a pending reservation after Credit interruption  
**Personas:** PD, PB · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; isolated stack, healthy broker and Order CDC; fresh funded requester; stop Credit before creation.

**Actions:**

1. Post one valid errand and capture PENDING.
2. Inspect requester feedback while Credit is unavailable and ensure the errand is not advertised as OPEN.
3. Restart Credit and any failed processes, then wait for the same order's actual reservation outcome and wallet.

**Expected result:** Pending work recovers through retained events into OPEN or a legitimate expiry/rejection outcome without duplicate holds. The UI must be evaluated for pending guidance separately from system convergence.

**Evidence / success check:** Component stop/start log, order ID timeline, broker/event evidence, final ledger and UI.

**Acceptance basis:** Current async design exercised in isolation; complements issue #64 R3.

**Sources:** [apps/student-app/src/orders/useOrderSubmission.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/orders/useOrderSubmission.ts) · [services/order-service/src/repositories/order.repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [docker-compose.yml](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/docker-compose.yml) · [issues/64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64)

### UAT-G04

**Goal:** Recover retained outbox work after broker interruption  
**Personas:** PD, PH · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; isolated stack; pause Order CDC while the broker is healthy; commit a PENDING order and outbox before stopping the broker.

**Actions:**

1. Verify the committed pending fixture, then stop the broker before its event publishes.
2. Restore the broker and restart processes that exited; resume CDC without deleting volumes or offsets.
3. Inspect eventual order, credit and user-visible state for that same fixture.

**Expected result:** Committed work can be recovered through the real CDC/broker path without assuming every process reconnects automatically. No data reset is used as proof of recovery. Record a blocked/failure outcome if recovery never converges.

**Evidence / success check:** Outbox commit checkpoint, process lifecycle, broker/CDC logs, final state/ledger and screenshots.

**Acceptance basis:** Controlled issue #64 R4-style recovery supplement; not a resilience claim before execution.

**Sources:** [docker-compose.yml](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/docker-compose.yml) · [services/order-service/src/repositories/order.repository.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/order-service/src/repositories/order.repository.ts) · [services/credit-service/src/credits/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/service.ts) · [issues/64](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/64)

### UAT-G05

**Goal:** Handle token expiry and account changes during a session  
**Personas:** PF, PG · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; synthetic student/admin sessions with known token expiry, controlled test accounts and no real privileges.

**Actions:**

1. Keep a view/socket open until access-token expiry and observe refresh or sign-in recovery.
2. In a separate fixture disable/demote an account from another admin context.
3. Record behaviour of its existing JWT, subsequent refresh and new login until expiry.

**Expected result:** Expired JWTs are rejected and reconnect/re-authentication is handled. Offline JWT verification can retain old role/status until token expiry; do not assert immediate session revocation. Record whether the admin/user interface accurately communicates the limitation.

**Evidence / success check:** Token expiry metadata only, status/role change time, redacted authorization outcomes and UI/socket state.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [packages/auth/src/index.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/packages/auth/src/index.ts) · [services/user-service/src/auth/auth-module.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/user-service/src/auth/auth-module.ts) · [apps/student-app/src/hooks/useAuthSession.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/hooks/useAuthSession.ts) · [services/notification-service/src/ws/hub.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/ws/hub.ts) · [services/chat-service/src/ws/hub.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/ws/hub.ts)

### UAT-G06

**Goal:** Keep multiple tabs consistent under refresh and navigation  
**Personas:** PF, PH · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; same requester in two tabs, courier in a third, active fixture plus independent other order.

**Actions:**

1. Open different views of the same order and perform one valid action from another participant.
2. Refresh one tab and use Back/Forward in the other while a notification arrives.
3. Compare final order, wallet, unread counts and visible errors; verify switching accounts does not retain prior-account rows.

**Expected result:** Views converge to server state and do not leak data across accounts. Repeated UI actions must not produce unsupported transitions. Record stale intervals rather than treating any eventual update as immediate consistency.

**Evidence / success check:** Per-tab URL/account/state timeline, screenshots and authoritative final reads.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/App.tsx) · [apps/student-app/src/hooks/useAuthSession.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/hooks/useAuthSession.ts) · [apps/student-app/src/notifications/useNotifications.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/notifications/useNotifications.ts) · [apps/student-app/src/errand/ErrandDetailsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/ErrandDetailsPage.tsx) · [services/credit-service/src/credits/routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/credit-service/src/credits/routes.ts)

**Current-source supplement (`d2f750b`):** Add a delayed-response check: start a list fetch, complete a supported local order action, then release the older response. Confirm it does not overwrite newer state. The merged code uses request identity and a local-mutation timestamp; this still requires a browser check. [List guard](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/App.tsx#L353-L380); [mutation timestamps](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/App.tsx#L539-L598).


### UAT-G07

**Goal:** Detect newly posted errands on a courier Feed  
**Personas:** PC, PF · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; courier viewing Feed continuously, requester creates a fresh errand and waits until OPEN.

**Actions:**

1. Record the moment the order becomes OPEN while the courier performs no refresh.
2. Observe Feed for 20 seconds and record any update/loading flash.
3. If absent, record the effect of a visibility change, then explicitly reload the browser or navigate away and back. The healthy Feed has no Refresh button.

**Expected result:** Verify the issue #195 target of appearance within 20 seconds without manual refresh or a loading flash under a healthy isolated environment. PR #196 is merged and adds a 15-second quiet poll. That interval is an implementation setting, not a guaranteed end-to-end latency; record actual update time and any recovery action.

**Evidence / success check:** OPENtimestamp, courier screenshot/video timing, polling/network requests and any manual action.

**Acceptance basis:** Issue #195 regression criterion against the merged implementation; source inspection does not establish a passing result.

**Sources:** [apps/student-app/src/App.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/App.tsx) · [apps/student-app/src/pages/FeedPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/pages/FeedPage.tsx) · [services/notification-service/src/notifications/policy.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/notification-service/src/notifications/policy.ts) · [issues/195](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/195) · [pull/196](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/196)

**Current-source supplement (`d2f750b`):** Keep an authenticated courier on visible Feed with no errand detail focused; separately hide/restore the tab and navigate to another view/detail. Verify polling runs only in the intended state and visibility return triggers a fetch. Quiet requests suppress loading/error presentation; retain network evidence for a failed poll. The healthy Feed still has no Refresh button. [Poll interval](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/App.tsx#L111-L112); [fetch and visibility rules](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/App.tsx#L353-L403).


## Journey H: Chat and coordination

### UAT-H01

**Goal:** Open chat and exchange messages between participants  
**Personas:** PB, PC · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; accepted errand with R/C participants; valid usernames and authenticated sockets.

**Actions:**

1. Open the errand chat in both contexts.
2. Send distinct plain-text messages in each direction and inspect sender identity, ordering and timestamp.
3. Reload and verify the stored messages return.

**Expected result:** Authorized participants can send and read durable history with ordered sequences. Sender echo acknowledges a successful append. The clientId correlates a reply but is not proof of deduplicated retries.

**Evidence / success check:** Screenshots, redacted AUTH/SEND/reply frames, message IDs/sequences and history read after reload.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/chat/ChatPanel.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/chat/ChatPanel.tsx) · [apps/student-app/src/chat/useChat.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/chat/useChat.ts) · [services/chat-service/src/conversations/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/service.ts) · [services/chat-service/src/ws/hub.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/ws/hub.ts) · [services/chat-service/src/conversations/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/store.ts)

### UAT-H02

**Goal:** Reject unauthorized chat access and restrict administrator sending  
**Personas:** PD, PG · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; accepted errand, unrelated student U, admin A, valid participant R/C.

**Actions:**

1. In separately labelled REST probes, request chat history as unrelated student U and as admin A. Admin has no dedicated conversation viewer in the current admin portal.
2. In separate authenticated WebSocket probes, attempt SEND as U and admin A without participant membership.
3. Recheck normal requester/courier browser chat after the refused probes; compare history to confirm no unauthorized append.

**Expected result:** Unrelated users cannot read/send. Admin can read history but admin role alone does not grant participant SEND. No unauthorized message is appended. Public/authenticated Order detail readability does not imply chat access.

**Evidence / success check:** Actor/role matrix, 403/errorframes, history response and unchanged unauthorized message count.

**Acceptance basis:** Current backend access contract with explicit REST/WS supplements. This does not claim admin-portal chat UI coverage.

**Sources:** [services/chat-service/src/chat/routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/chat/routes.ts) · [services/chat-service/src/conversations/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/service.ts) · [services/chat-service/src/ws/hub.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/ws/hub.ts) · [services/chat-service/src/conversations/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/store.ts)

### UAT-H03

**Goal:** Handle blank messages and uncertain send retries  
**Personas:** PH, PE · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; accepted conversation, valid participant, isolated proxy able to suppress a committed SEND reply.

**Actions:**

1. In an active participant chat, submit whitespace/blank input and verify the browser prevents an ordinary blank send.
2. In an isolated commit-before-echo fault, send valid text, confirm persistence independently and lose the echo. Record the uncertain feedback, then reload/reopen the conversation to reconcile history before any retry.
3. If testing retries, record that another UI Send creates a new clientId. A same-clientId replay is a separately labelled raw WS supplement, not the ordinary UI retry path.

**Expected result:** Blank messages are refused. A committed message may exist despite missing echo, so capture what the UI claims and what history proves. The current clientId is correlation only; no deduplication or automatic timeout reconciliation is assumed. Proposed recovery expectation: do not label an uncertain commit as definitely unsent.

**Evidence / success check:** Input/error screenshot, committed sequence, dropped echo trace, retry frames and resulting history.

**Acceptance basis:** Current validation and correlation limitation plus proposed clear-uncertainty UX.

**Sources:** [apps/student-app/src/chat/ChatPanel.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/chat/ChatPanel.tsx) · [apps/student-app/src/chat/useChat.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/chat/useChat.ts) · [services/chat-service/src/conversations/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/service.ts) · [services/chat-service/src/ws/hub.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/ws/hub.ts) · [services/chat-service/src/conversations/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/store.ts)

**Current-source supplement (`d2f750b`):** Before the original reload/reopen fallback, observe automatic recovery through AUTH_OK after reconnect, or the mounted open thread's quiet 30-second/focus/visibility reconciliation. Those routes recover stored history; they do not match a REST-fetched message to a successful pending send. Pending-close feedback still says “your message was not sent”; timeout still suggests retry; each UI Send still creates a new `clientId`. FIND-03 remains a candidate and retry deduplication is unchanged. Capture recovered history separately from displayed send outcome. [Current history/send handling](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts#L104-L173); [echo and close handling](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts#L199-L240); [timer](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts#L247-L270).


### UAT-H04

**Goal:** Verify chat access across courier drop and reassignment  
**Personas:** PD, PC · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; R/C conversation contains messages; C2 eligible; independent sockets remain open.

**Actions:**

1. C drops an accepted, unexpired order. Record that the OPEN detail view hides requester chat and the former courier no longer has its participant UI role.
2. Use separately labelled REST/WS probes to check retained former-courier backend access while OPEN, then let C2 accept before expiry.
3. After the Chat projection catches up, check visible R/C2 chat and probe R/C/C2 backend read/send access and history independently.

**Expected result:** UI visibility and backend membership are separate. Current backend policy retains the old courier until the next accept because unassignment is not a Chat binding; the OPEN UI hides chat. A new acceptance updates local courier membership. Record propagation lag and do not impose a pending immediate-revocation proposal.

**Evidence / success check:** Order/event/projection timestamps, per-actor outcomes, retained message IDs and socket behaviour.

**Acceptance basis:** Current policy is distinct from pending D4 proposals; do not silently substitute the proposed policy.

**Sources:** [services/chat-service/src/conversations/events.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/events.ts) · [services/chat-service/src/conversations/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/service.ts) · [services/chat-service/src/conversations/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/store.ts) · [docs/services/chat-service/d4-implementation-specification.md](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/docs/services/chat-service/d4-implementation-specification.md)

**Current-source supplement (`d2f750b`):** Backend membership and the OPEN-state UI policy are unchanged. Unmounting ChatPanel unregisters that thread from the quiet timer; reopening a permitted panel registers it again. Stopping background fetches does not revoke server access. [Panel registration](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/ChatPanel.tsx#L99-L103); [watched-thread reconciliation](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts#L259-L270).


### UAT-H05

**Goal:** Retain terminal history and explain never-opened chat  
**Personas:** PD, PF · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; accepted conversations later COMPLETED/CANCELLED; separate never-accepted CANCELLED fixture.

**Actions:**

1. After terminal processing, open each previously accepted conversation through the appropriate participant errand view.
2. Verify retained history and read-only text, with the composer absent. Use a separately labelled WS probe to verify refusal of a new message; do not click a nonexistent disabled composer.
3. Open the never-accepted terminal fixture and inspect its quiet empty-chat handling.

**Expected result:** Previously established conversations become read-only after terminal event projection; the composer is removed. A never-accepted fixture returns 404 and the frontend renders a quiet empty state. Record any propagation window rather than claiming instant cross-service closure.

**Evidence / success check:** Terminal event timing, history response, absent composer/read-only text, WS refusal and never-accepted empty screenshot.

**Acceptance basis:** Current implementation contract; usability observations are exploratory.

**Sources:** [apps/student-app/src/chat/ChatPanel.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/chat/ChatPanel.tsx) · [services/chat-service/src/conversations/service.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/service.ts) · [services/chat-service/src/conversations/events.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/events.ts) · [services/chat-service/src/conversations/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/store.ts) · [apps/student-app/src/errand/ErrandDetailsPage.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/errand/ErrandDetailsPage.tsx)

**Current-source supplement (`d2f750b`):** Also keep an already-open panel visible during terminal processing. Besides the existing status-triggered load, quiet REST reconciliation can learn `closedAt` and switch to read-only; once closed locally, that thread is skipped by the timer. Record propagation timing and which request revealed closure. Never-accepted 404 behavior and server authorization are unchanged. [Status load](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/ChatPanel.tsx#L99-L103); [conversation refresh](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts#L129-L147); [open-thread condition](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts#L259-L264).


### UAT-H06

**Goal:** Recover chat after offline browser or worker restart  
**Personas:** PF, PC · **Priority:** P1 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; R/C chat open; C can continue while R's network drops; isolated Chat Service restart available.

**Actions:**

1. Take R offline and record indicator/Send state within 5 seconds while C sends messages.
2. Reconnect R and inspect whether all missed messages appear without reload.
3. Separately restart Chat and test socket reauthentication, history catch-up and periodic/focus reconciliation where implemented.

**Expected result:** Measure the issue #195 criterion: disconnected status and disabled Send within 5 seconds of the browser going offline, followed by catch-up without reload. PR #196 is merged and supplies offline/online handlers plus focus/visibility/periodic reconciliation. Verify actual timing and complete history; source presence does not establish a pass.

**Evidence / success check:** Offline/online/restart timestamps, indicator/composer screenshots, message sequences and actual catch-up requests.

**Acceptance basis:** Issue #195 regression criterion against merged code; do not attribute PR #196's reported 14/14 run to this exercise.

**Sources:** [apps/student-app/src/chat/useChat.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/chat/useChat.ts) · [services/chat-service/src/ws/hub.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/ws/hub.ts) · [services/chat-service/src/conversations/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/store.ts) · [issues/195](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/issues/195) · [pull/196](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/pull/196)

**Current-source supplement (`d2f750b`):** Test browser-reported offline separately from a silent socket/message gap. Offline closes the socket; online resets backoff and closes a remaining socket or connects anew. AUTH_OK catches up cached threads. Quiet reconciliation runs every 30 seconds and on focus/visibility return, only for mounted open conversations while the document is visible. Verify both paths and hidden-tab/closed-panel behavior; do not promise instantaneous recovery. Quiet failures retain the thread and retry later, so record failed HTTP requests even without a new banner. [Handlers and timer](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts#L247-L280); [AUTH_OK](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts#L199-L210); [quiet loads](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts#L120-L158).


### UAT-H07

**Goal:** Read long chat history without losing position or messages  
**Personas:** PF, PE · **Priority:** P2 · **Status:** BLOCKED / ENV-01

**Preconditions:** BASE; conversation with more than one history page and long plain-text messages; 390px and 1440px viewports.

**Actions:**

1. Open a conversation with more than one history page and inspect requests: initial loading automatically fetches successive pages until a short response. Verify history completeness without assuming a Load more control.
2. Use Show more for long message text and scroll upward while remote messages arrive, then send your own message and record scroll-follow behaviour.
3. Compare message IDs/sequences with the history API and inspect mobile layout, keyboard focus and long-text wrapping.

**Expected result:** All fetched history is ordered and reachable by scrolling; long-message expansion works. Verify actual complete paging and scroll behaviour. The frontend automatically pages initial history; there is no separate Load more history control.

**Evidence / success check:** First/last sequence and IDs per page, scroll-position observations and screenshots, focus actions and server-history comparison.

**Acceptance basis:** Current history contract plus proposed readability/scroll-control UX checks.

**Sources:** [apps/student-app/src/chat/ChatPanel.tsx](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/chat/ChatPanel.tsx) · [apps/student-app/src/chat/useChat.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/apps/student-app/src/chat/useChat.ts) · [services/chat-service/src/chat/routes.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/chat/routes.ts) · [services/chat-service/src/conversations/store.ts](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/f046d9785aa9d59a1fbb3a9dc11da0a2447a2c96/services/chat-service/src/conversations/store.ts)

**Current-source supplement (`d2f750b`):** Initial history still fetches 100-message pages until a short page. Add a quiet catch-up while scrolled upward: timer/focus requests start at `loadedThrough`, preserve display during the request, and merge messages. Verify no loading flash or unwanted movement while reading older messages, plus own-send behavior. Only mounted open threads are polled; opening many errands should not cause every cached thread to poll. AUTH_OK remains a separate broader catch-up. [Paging and quiet loads](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/useChat.ts#L104-L158); [panel watching and scroll logic](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/d2f750baa18bce4baaffe38179e56817625182d4/apps/student-app/src/chat/ChatPanel.tsx#L99-L118).

