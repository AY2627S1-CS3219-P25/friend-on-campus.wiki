<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/services/supplier-service.md and docs/api/supplier-service.yaml on main @ 43ce6f0. Facts as built; no rationale or design content.
Author review: <to be completed by the service owner>
-->

# Supplier Service

Port **8002**, database **`supplier_db`**, entry `services/supplier-service/src/backend/server.ts`. A directory of verified suppliers and pickup locations: everyone can list, search, filter, sort, paginate and read details; administrators create, edit, toggle availability and remove records.

Sources of truth: [`docs/services/supplier-service.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/services/supplier-service.md), [`docs/api/supplier-service.yaml`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/api/supplier-service.yaml).

## Run

```bash
docker compose up postgres -d
npm run db:migrate --workspace=@campus-errand/supplier-service   # only when the schema changed
npm run db:seed    --workspace=@campus-errand/supplier-service   # 21 rows from data/csv/supplier-seed-data.csv
npm run dev:supplier
```

## Configuration

| Variable | Used for | Default |
|---|---|---|
| `PORT` | HTTP port | `8002` |
| `DATABASE_URL` | Prisma connection | required |
| `JWT_PUBLIC_KEY` | Ed25519 access-token verification | required |
| `JWT_ISSUER` | required `iss` claim | `friend-on-campus-user-service` |
| `JWT_AUDIENCE` | required `aud` claim | `friend-on-campus-services` |

The service never calls the User Service. It verifies tokens locally through `@campus-errand/auth`, and `docker-compose.yml` does not give it the private key.

## API (mounted at `/api/suppliers`)

### Reads (no token)

| Method and path | Result |
|---|---|
| `GET /api/suppliers` | 200 `{ suppliers, total, page, limit, totalPages }` |
| `GET /api/suppliers/:id` | 200 supplier; `:id` may be the uuid or the `supplierCode` (`SUP-007`); 404 otherwise |

Query parameters for the list:

| Parameter | Effect |
|---|---|
| `search` | case-insensitive "contains" over `name`, `exactLocation`, `building`, `description`, `supplierCode`; whitespace-only is ignored |
| `campusZone`, `category` | case-insensitive equality filters |
| `isActive` | `true` or `false` |
| `sortBy` | `name`, `campusZone`, `category`, `createdAt`, `supplierCode`; anything else falls back to `name` |
| `sortOrder` | `desc` only when exactly `desc`, otherwise ascending |
| `page`, `limit` | pagination applies only when one of them is sent; default limit 10, maximum 100; without them the whole list is one page |

Filters combine with AND. `sortBy=name` sorts in the database's byte order, so a lower-case name such as `he by He Brews` sorts after `TOMORO COFFEE`.

Example: `GET /api/suppliers?campusZone=COM3&category=Food&sortBy=name&page=1&limit=5`

### Writes (access token with `role: ADMIN`)

| Method and path | Body | Success | Errors |
|---|---|---|---|
| `POST /api/suppliers` | `CreateSupplierRequest`; required `name, campusZone, exactLocation, category, building, floor`; optional `supplierCode, description, latitude, longitude, startingTime, closingTime, imageUrl` | 201 supplier; `supplierCode` generated as `SUP-NNN` when not supplied | 400 missing or whitespace-only required field; 401; 403; 409 duplicate |
| `PUT /api/suppliers/:id` | any subset of fields, including `isActive` | 200 supplier | 400 when `name`, `category`, `building` or `floor` is sent blank; 401; 403; 404; 409 duplicate |
| `PATCH /api/suppliers/:id/toggle` | — | 200 supplier with `isActive` flipped | 401; 403; 404 |
| `DELETE /api/suppliers/:id` | — | 200; soft delete sets `isActive=false` | 401; 403; 404 |
| `DELETE /api/suppliers/:id?permanent=true` | — | 200; the row is removed | 401; 403; 404 |

Write routes look up `:id` by uuid only (no `supplierCode` fallback).

Duplicate rule (since PR #93): a supplier whose `name`, `category`, `building` and `floor` match another one, trimmed and ignoring case, is rejected:

```json
{
  "success": false,
  "error": "A supplier already exists with this name, category, and location.",
  "duplicate": { "name": "Smooy", "category": "Food", "building": "COM3", "floor": "1" }
}
```

A unique index backs the rule, so a duplicate that slips past the pre-check (two concurrent creates) is also answered with 409, without the `duplicate` object.

Denials: no token → 401 `MISSING_TOKEN`; bad signature, issuer or audience → 401 `INVALID_TOKEN`; expired → 401 `TOKEN_EXPIRED`; `STUDENT` → 403 `ADMIN_REQUIRED`. Other errors have no `code` field: `{ success: false, error: "<message>" }`.

## Data

One table, `suppliers`, no relations. Migrations `20260919090038_init` and `20260929134701_add_location_uniqueness`.

| Column | Type | Notes |
|---|---|---|
| `id` | text PK | uuid stored as text |
| `supplier_code` | text unique | `SUP-NNN` |
| `name`, `campus_zone`, `exact_location`, `category` | text | required; `category` is not validated against the `SupplierCategory` list (Beverages, Food, Printing, Parcels, Shopping, General) |
| `building`, `floor` | text | required since #93; part of the uniqueness rule |
| `description`, `latitude`, `longitude`, `starting_time`, `closing_time`, `image_url` | nullable | `latitude`/`longitude` are stored and returned; no query uses them |
| `is_active` | boolean | default true |
| `created_at`, `updated_at` | timestamp | |

Indexes: primary key; unique on `supplier_code`; unique expression index `suppliers_location_case_insensitive_uq` on `LOWER(name), LOWER(category), LOWER(building), LOWER(floor)`. Diagram: [[Data Model]].

## Seed

`src/database/seed.ts` upserts the 21 rows of `data/csv/supplier-seed-data.csv` by `supplierCode` on every container boot (`created=21` on a fresh volume, then `created=0 updated=21`). It puts the seeded rows' fields back to the CSV values; rows created through the API are not touched. Every CSV row has a building and floor and no two rows collide on the uniqueness rule.

## Behaviour worth knowing

- No `version` column, so concurrent edits are last-write-wins.
- `DELETE` does not check whether any order references the supplier (there are no real orders yet).
- The migration that made `building` and `floor` NOT NULL has no backfill. On a database volume that already holds a supplier without them (possible through the admin portal before #93), `prisma migrate deploy` fails and the service does not start; `docker compose down -v` recreates the volume.

## Tests

- `npm run test:d2`: Scenarios 5 (queries and pagination) and 6 (cross-service RBAC and CRUD).
- `node scripts/uat/uat-d2-api.mjs`: checks S1–S11 and W1–W12.
- `tests/postman/`: collection folders 4–5.

See [[Testing and Evidence]].
