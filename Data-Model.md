<!--
AI Assistance Disclosure:
Tool: Antigravity (model: Gemini 3.1 Pro), date: 2026-10-21
Scope: Synced with main @ 3fd1921 (PR #153): noted per-service PostgreSQL roles in 01-init-databases.sql, updated order_db.orders (PENDING/REJECTED/PICKED_UP statuses, rejection_reason column, Debezium CDC on outbox_events), added credit_outbox_events to credit_db, updated shared event count in common-dtos, and removed the broken link to deleted docs/architecture.md.
Author review: <to be completed by yanhwee>

Tool: Claude Code (model: Claude Opus 5.5 subagent, Claude Fable 5.1 session), date: 2026-10-18
Scope: Added the order_db, credit_db and notification_db schemas and the user_db outbox_events table from each service's schema.prisma and migrations on main @ 7f2d972; replaced the "tables that exist only in the init SQL" section and the links to the removed docs/diagrams files. Transcription of the schemas as built; no design content.
Author review: <to be completed by Reallyeasy1>

Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Wrote this wiki page from docs/diagrams/user-schema.md, supplier-schema.md and the Prisma schemas on main @ 43ce6f0. Transcription of the schema as built; no design content.
Author review: <to be completed by Reallyeasy1>
-->

# Data model

One PostgreSQL 16 server (`wal_level=logical`), one logical database per service: `user_db`, `supplier_db`, `order_db`, `credit_db`, `notification_db`. `docker/postgres-init/01-init-databases.sql` creates the five empty databases, revokes `PUBLIC` connect privileges, and provisions five dedicated least-privilege roles (`user_svc`, `supplier_svc`, `order_svc`, `credit_svc`, `notification_svc`); every table belongs to one service and is created by that service's Prisma migrations (`services/<name>/src/database/prisma/migrations`), which run with `prisma migrate deploy` on container start. Prisma clients are generated into `src/database/generated` (git-ignored). There are no cross-database foreign keys: user, supplier and order ids held by another service are logical references.

## `user_db`

```mermaid
erDiagram
  users ||--o{ sessions : "has (ON DELETE CASCADE)"

  users {
    uuid id PK "default uuid()"
    varchar(50) username "unique on LOWER(username)"
    varchar(320) email "unique on LOWER(email)"
    text password_hash "scrypt; never returned by the API"
    varchar(20) role "STUDENT (default) or ADMIN"
    boolean status "default true"
    timestamptz created_at
    timestamptz updated_at
  }

  sessions {
    uuid id PK "default uuid(); the token's sid claim"
    uuid user_id FK
    text refresh_token_hash UK "SHA-256 of the opaque refresh token"
    boolean persistent "true when keepLoggedIn"
    timestamptz created_at
    timestamptz last_used_at
    timestamptz idle_expires_at
  }

  outbox_events {
    uuid id PK "the event's eventId"
    varchar(50) event_type "user.registered"
    text payload "event JSON"
    varchar(20) status "PENDING, DELIVERED or FAILED"
    int retry_count "default 0"
    timestamptz created_at
    timestamptz updated_at
  }
```

| Index | On | Why it is in raw SQL |
|---|---|---|
| `users_username_case_insensitive_uq` | `LOWER(username)` | Prisma cannot declare an expression index, so the migration adds it by hand |
| `users_email_case_insensitive_uq` | `LOWER(email)` | same |
| `sessions_user_expiry_idx` | `(user_id, idle_expires_at)` | |
| `outbox_events_status_created_at_idx` | `(status, created_at)` | |

Migrations: `20260922170000_initial_user_service`, `20260923150000_add_user_status`, `20261003233000_add_outbox_events`.

## `supplier_db`

```mermaid
erDiagram
  suppliers {
    text id PK "default uuid(), stored as text"
    text supplier_code UK "SUP-NNN, generated when not supplied"
    text name
    text campus_zone "filter: case-insensitive equality"
    text exact_location
    text category "filter: case-insensitive equality; not validated"
    text description "nullable"
    text building "required; part of the uniqueness rule"
    text floor "required; part of the uniqueness rule"
    float latitude "nullable"
    float longitude "nullable"
    text starting_time "nullable"
    text closing_time "nullable"
    text image_url "nullable"
    boolean is_active "default true; soft delete sets false"
    timestamp created_at
    timestamp updated_at
  }
```

| Index | On |
|---|---|
| unique on `supplier_code` | |
| `suppliers_location_case_insensitive_uq` | `LOWER(name), LOWER(category), LOWER(building), LOWER(floor)` |

Migrations: `20260919090038_init`, `20260929134701_add_location_uniqueness`. Seeded with 21 rows from `data/csv/supplier-seed-data.csv` on every boot.

## `order_db`

```mermaid
erDiagram
  orders {
    uuid id PK "default gen_random_uuid()"
    varchar(20) order_code UK "ORD- + 8 hex"
    uuid requester_id "logical ref to users.id"
    uuid courier_id "nullable; logical ref to users.id"
    uuid supplier_id "logical ref to suppliers.id"
    varchar(128) supplier_name "nullable; copied at create"
    varchar(64) campus_zone "nullable; copied at create"
    text item_description
    text special_notes "nullable; admin actions append a tag"
    varchar(255) dropoff_location
    varchar(255) requester_contact_note "nullable"
    varchar(255) courier_contact_note "nullable"
    int reward_credits "CHECK > 0"
    varchar(30) status "default PENDING"
    text rejection_reason "nullable; set when status = REJECTED"
    timestamptz expires_at
    timestamptz accepted_at "nullable"
    timestamptz picked_up_at "nullable"
    timestamptz delivered_at "nullable"
    timestamptz completed_at "nullable"
    timestamptz created_at
    timestamptz updated_at
    int version "default 1; +1 on every transition"
  }

  outbox_events {
    uuid id PK
    varchar(64) event_type "order.*"
    text payload "event JSON"
    varchar(20) status "PENDING, DELIVERED or FAILED"
    int retry_count "default 0"
    timestamptz created_at
    timestamptz updated_at
  }
```

`status` is a `varchar`, not a database enum; the values written are `PENDING`, `REJECTED`, `OPEN`, `ACCEPTED`, `IN_TRANSIT`, `DELIVERED`, `COMPLETED`, `CANCELLED`, `EXPIRED` (`DISPUTED` is also in `OrderStatus`, and `GET /api/orders?status=PICKED_UP` is accepted as a query alias for `IN_TRANSIT`). `outbox_events` is tailed via PostgreSQL logical decoding (`pgoutput`) by Debezium Server 2.7 (or polled when `ORDER_OUTBOX_RELAY_ENABLED=1`).

| Index | On |
|---|---|
| `orders_order_code_key` (unique) | `order_code` |
| `orders_status_expires_at_idx` | `(status, expires_at)` |
| `orders_requester_id_idx` | `requester_id` |
| `orders_courier_id_idx` | `courier_id` |
| `outbox_events_status_created_at_idx` | `(status, created_at)` |

Migrations: `20261007120000_init_order_service`, `20261019120000_add_order_rejection_reason`. Seed: two `OPEN` orders when `orders` is empty. See [[Order Service]].

## `credit_db`

```mermaid
erDiagram
  credit_wallets {
    uuid user_id PK "logical ref to users.id"
    int available_credits "default 100; CHECK >= 0"
    int escrow_credits "default 0; CHECK >= 0"
    int total_earned_credits "default 0"
    timestamptz created_at "nullable, default now()"
    timestamptz updated_at "nullable, default now()"
  }

  credit_transactions {
    uuid id PK "default gen_random_uuid()"
    varchar(30) transaction_code UK "TX- + 24 hex"
    uuid from_user_id "nullable"
    uuid to_user_id "nullable"
    uuid order_id "nullable"
    int amount "CHECK > 0"
    varchar(30) transaction_type "WELCOME_GRANT, ESCROW_HOLD, ESCROW_RELEASE, ESCROW_REFUND"
    text description "nullable"
    timestamptz created_at "nullable, default now()"
  }

  credit_grants {
    uuid user_id PK "one welcome grant per user"
    int amount "CHECK > 0"
    timestamptz created_at
  }

  credit_escrows {
    uuid order_id PK "one escrow per order"
    uuid requester_id
    uuid courier_id "nullable; set exactly when SETTLED"
    int amount "CHECK > 0"
    varchar(16) state "CHECK RESERVED, SETTLED or REFUNDED"
    timestamptz created_at
    timestamptz updated_at
  }

  processed_credit_events {
    uuid event_id PK "consumed eventId"
    varchar(64) event_type
    varchar(64) fingerprint "SHA-256 of the validated event"
    timestamptz processed_at
  }

  credit_outbox_events {
    uuid id PK "the event's eventId"
    varchar(64) event_type "credit.reservation.succeeded or credit.reservation.failed"
    text payload "event JSON"
    varchar(20) status "PENDING, DELIVERED or FAILED"
    int retry_count "default 0"
    timestamptz created_at
    timestamptz updated_at
  }
```

Indexes: the primary keys, the unique `transaction_code`, and `credit_outbox_events_status_created_at_idx` on `(status, created_at)`. CHECK constraints live in the migration SQL, not in `schema.prisma`, including `CHECK ((state = 'SETTLED') = (courier_id IS NOT NULL))` on `credit_escrows`.

Migrations: `20260924050000_init`, `20261019120000_add_credit_outbox_events`. Seed: wallets for the three seeded users. See [[Credit Service]].

## `notification_db`

```mermaid
erDiagram
  notifications {
    uuid id PK "default gen_random_uuid()"
    uuid user_id "the requester; logical ref to users.id"
    uuid event_id UK "the order event's eventId; dedupe"
    text kind "ORDER_ACCEPTED, ORDER_PICKED_UP or ORDER_DELIVERED"
    uuid order_id
    text order_code "nullable"
    uuid courier_id "nullable"
    text title "stored as rendered"
    text body "stored as rendered"
    timestamptz read_at "nullable; null = unread"
    timestamptz created_at "the event's timestamp"
  }
```

| Index | On |
|---|---|
| `notifications_event_id_key` (unique) | `event_id` |
| `notifications_user_id_created_at_idx` | `(user_id, created_at DESC)` |

Migration: `20261005000000_init`. No seed. See [[Notification Service]].

## Shared types

`packages/common-dtos` is the contract between services and apps. It holds `UserRole`, `UserDTO`, `JWTPayload`, `SupplierDTO`, `CreateSupplierRequest` / `UpdateSupplierRequest`, `SupplierQueryOptions`, `OrderStatus`, `OrderDTO`, `CreateOrderRequest`, the admin order request bodies, `CreditWalletDTO`, `CreditTransactionDTO`, the eleven event types (section 5), `NotificationKind`, `NotificationDTO`, `ApiResponse<T>` and `PaginatedResponse<T>`. Changing it is an interface change: the author decides, then `npm run typecheck` across all workspaces.

See [[Architecture]].
