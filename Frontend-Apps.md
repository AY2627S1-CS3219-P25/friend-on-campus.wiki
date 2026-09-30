<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/architecture/overview.md, the apps' vite.config.ts files and the D2 UAT browser checks on main @ 43ce6f0. Facts as built; no design content.
Author review: <to be completed by Reallyeasy1>
-->

# Frontend apps

Two React + Vite + Tailwind apps, each a single `src/App.tsx` without a router. Both talk to the services with relative `/api/...` paths and send the access token as `Authorization: Bearer <jwt>`; the Vite dev server proxies those paths to the services, in Docker via the env vars `SUPPLIER_SERVICE_URL`, `USER_SERVICE_URL` (and for the student app `GATEWAY_URL`, `NOTIFICATION_SERVICE_URL`), on a laptop via `localhost` defaults.

## Student app (`apps/student-app`, :5173)

Mobile-first UI for requesters and couriers. Reached at `http://localhost/` through the gateway or `http://localhost:5173/` directly.

| Screen | Built today |
|---|---|
| Login and registration | Against user-service; "Keep me logged in" sets the 30-day refresh session; wrong password shows an error box |
| Session | Silent refresh on load (`POST /api/auth/refresh`), retry once on a 401, logout clears the session |
| Feed | Sample errands from the mock order data; no order API calls yet |
| Spots | Live supplier directory from `GET /api/suppliers`, with search. A hard-coded fallback list is shown only if the API call fails |
| Post | Pre-selects a live supplier; does not create an order yet |
| Wallet | Mock figures; no credit API calls |
| Profile | Live account; email, role and status read-only; username editable through `PATCH /api/users/me` |

It opens `/ws/` on load (the notification mock). Verified at 390 px and 1440 px (UAT checks US1–US9, UD1).

## Admin portal (`apps/admin-portal`, :5174)

Desktop-first supplier and user management. Reached at `http://localhost:5174/`; `http://localhost/admin/` through the gateway renders the student app instead (root-absolute asset URLs, `conflicts.md` row 19).

| Screen | Built today |
|---|---|
| Login gate | Refuses non-`ADMIN` accounts (`FORBIDDEN_ROLE`); page reload keeps the session by silent refresh |
| Suppliers | Table at desktop width, cards at mobile width; search with an empty state, filter modal by category, sort by clicking the Name header, pagination (page size 8), details modal |
| Add / Edit supplier | Modals with client-side required-field checks (name, campus zone, category, exact location, and since #93 building and floor); a 409 from the API shows the duplicate that exists |
| Delete | Soft delete (row stays, inactive) and permanent delete, each behind a confirmation |
| Users | List and search accounts; Disable / Reinstate (`toggle-status`), Upgrade / Downgrade (`toggle-role`), Delete behind a confirmation checkbox. The buttons are shown on the admin's own row too, because the portal does not know its own user id |
| Navigation | Hamburger drawer at 390 px |

Every write goes through the API and was verified by reading it back (UAT checks UA1–UA16, UM1–UM3).

## What the apps do not do yet

- No calls to the order or credit APIs; wallet, escrow and feed data are mock.
- No routing library; screens are state in `App.tsx` (~730 lines student, ~1650 lines admin).
- No client-side handling of an expired role: a demoted admin keeps working in the portal until the next refresh returns a `STUDENT` token.
- After deleting their own account in the portal, an admin keeps the orphaned token in memory until the next refresh fails.

The team discussed moving from Vite to Next.js after the D2 checkpoint; nothing has been decided or built.
