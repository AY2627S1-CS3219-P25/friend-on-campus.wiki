<!--
AI Assistance Disclosure:
Tool: Claude Code (model: Claude Fable 5.1), date: 2026-09-30
Scope: Embeds the Mermaid diagrams from docs/diagrams/ on main @ 43ce6f0 unchanged and links their PlantUML twins. As built; no design content.
Author review: <to be completed by Reallyeasy1>
-->

[[Milestone D2]] › Diagrams

# D2 Diagrams

The supporting diagrams the D2 instructions ask for, as built on `main`. Each exists in the repository as a Mermaid block (shown here) and a PlantUML file with the same content and a legend, for slides: [`docs/diagrams/`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/diagrams). Each section starts with the rendered PlantUML image (with legend) for slides, then the Mermaid source. Rendering instructions are in [`component.md`](https://github.com/AY2627S1-CS3219-P25/friend-on-campus/blob/main/docs/diagrams/component.md#rendering).

## 1. Component diagram

![component](images/component.png)

<details><summary>Mermaid source</summary>


```mermaid
flowchart LR
  subgraph Clients
    SA["student-app<br/>React + Vite :5173"]
    AP["admin-portal<br/>React + Vite :5174"]
  end

  GW["api-gateway<br/>nginx :80<br/>routes only, no auth"]

  subgraph Real["Real services"]
    US["user-service :8001<br/>signs tokens (Ed25519 private key)"]
    SS["supplier-service :8002<br/>verifies tokens (public key)"]
  end

  subgraph Mock["In-memory mocks"]
    OS["order-service :8003"]:::mock
    CS["credit-service :8004"]:::mock
    NS["notification-service :8005<br/>WebSocket"]:::mock
  end

  AUTH(["@campus-errand/auth<br/>authMiddleware, requireAdmin"])
  DTO(["@campus-errand/common-dtos"])

  subgraph PG["PostgreSQL 16 (one server)"]
    UDB[("user_db<br/>users, sessions")]
    SDB[("supplier_db<br/>suppliers")]
    ODB[("order_db<br/>empty")]
    CDB[("credit_db<br/>empty")]
  end

  MQ{{"RabbitMQ 3.13<br/>running, no publisher or consumer yet"}}

  SA -->|"/ , /api/*, /ws/"| GW
  AP -->|"/api/* via Vite proxy on :5174"| US
  AP -->|"/api/suppliers via Vite proxy"| SS
  GW -->|"/api/auth/, /api/users/"| US
  GW -->|"/api/suppliers"| SS
  GW -->|"/api/orders"| OS
  GW -->|"/api/credits/"| CS
  GW -->|"/ws/"| NS

  US -->|"read/write users, sessions"| UDB
  SS -->|"read/write suppliers"| SDB
  US -. uses .-> AUTH
  SS -. uses .-> AUTH
  US -. types .-> DTO
  SS -. types .-> DTO

  subgraph Legend
    direction LR
    L1[ ] -->|"control flow: request"| L2[ ]
    L3[ ] -->|"data flow: DB read/write"| L4[ ]
    L5[ ] -.->|"compile-time dependency"| L6[ ]
  end

  classDef mock stroke-dasharray: 5 5;
  classDef legendDot width:0px,height:0px,stroke:none,fill:none;
  class L1,L2,L3,L4,L5,L6 legendDot;
  linkStyle 8,9,15 stroke:#1F5FBF,stroke-width:2px;
```

</details>

PlantUML: `component.puml`. Facts: the Supplier Service never calls the User Service; the gateway only routes; `http://localhost/admin/` does not render the admin portal (use `:5174`).

## 2. User Service schema (`user_db`)

![user-schema](images/user-schema.png)

<details><summary>Mermaid source</summary>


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
    text refresh_token_hash UK "hash of the opaque refresh token"
    boolean persistent "true when keepLoggedIn"
    timestamptz created_at
    timestamptz last_used_at
    timestamptz idle_expires_at
  }
```

</details>

Indexes: `users_username_case_insensitive_uq` and `users_email_case_insensitive_uq` (expression indexes on `LOWER(...)`, in the migration SQL because Prisma cannot express them); `sessions_user_expiry_idx` on (`user_id`, `idle_expires_at`). PlantUML: `user-schema.puml`.

## 3. Supplier Service schema (`supplier_db`)

![supplier-schema](images/supplier-schema.png)

<details><summary>Mermaid source</summary>


```mermaid
erDiagram
  suppliers {
    text id PK "default uuid(), stored as text"
    text supplier_code UK "SUP-NNN, generated when not supplied"
    text name
    text campus_zone "filter: case-insensitive equality"
    text exact_location
    text category "filter: case-insensitive equality; not validated against SupplierCategory"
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

</details>

Indexes: primary key; unique on `supplier_code`; unique expression index `suppliers_location_case_insensitive_uq` on `LOWER(name), LOWER(category), LOWER(building), LOWER(floor)`. PlantUML: `supplier-schema.puml`.

## 4. Sequence: login and token refresh

![auth-login](images/auth-login.png)

<details><summary>Mermaid source</summary>


```mermaid
sequenceDiagram
  autonumber
  actor U as User (browser)
  participant GW as api-gateway (nginx)
  participant US as user-service
  participant DB as user_db

  U->>GW: POST /api/auth/login {email, password, keepLoggedIn}
  GW->>US: proxy
  US->>DB: find user by LOWER(email)
  DB-->>US: user row (password_hash, role)
  US->>US: verify password against the scrypt hash
  alt wrong email or password
    US-->>U: 401 INVALID_CREDENTIALS [L1]
  else correct
    US->>DB: insert session (refresh_token_hash, idle_expires_at)
    US->>US: sign access token with the Ed25519 private key<br/>claims: sub, sid, role, iat, exp (15 min), iss, aud
    US-->>U: 200 {accessToken, user}<br/>Set-Cookie: refresh_token (HttpOnly, SameSite=Lax, Path=/api/auth) [L2, L3]
  end

  Note over U,US: later, when the access token has expired
  U->>GW: POST /api/auth/refresh (cookie)
  GW->>US: proxy
  US->>DB: look up session by hash of the cookie value
  alt unknown, expired or already rotated
    US-->>U: 401 INVALID_SESSION [L7, L10]
  else valid
    US->>DB: store the new refresh_token_hash, extend idle_expires_at
    US->>US: sign a new access token with the user's current role
    US-->>U: 200 {accessToken} + rotated cookie [L6]
  end
```

</details>

PlantUML: `auth-login.puml`.

## 5. Sequence: supplier write, allowed or denied

![auth-supplier-write](images/auth-supplier-write.png)

<details><summary>Mermaid source</summary>


```mermaid
sequenceDiagram
  autonumber
  actor U as Caller
  participant GW as api-gateway (nginx)
  participant SS as supplier-service
  participant MW as @campus-errand/auth<br/>(inside supplier-service)
  participant DB as supplier_db

  U->>GW: POST /api/suppliers<br/>Authorization: Bearer (access token)
  GW->>SS: proxy (headers passed through unchanged)
  SS->>MW: authMiddleware
  alt no Bearer token
    MW-->>U: 401 MISSING_TOKEN [W1]
  else bad signature, issuer or audience
    MW-->>U: 401 INVALID_TOKEN [W12]
  else expired
    MW-->>U: 401 TOKEN_EXPIRED
  else token verified with the public key
    MW->>MW: requireAdmin reads role from the verified claims
    alt role is STUDENT
      MW-->>U: 403 ADMIN_REQUIRED [W2]
    else role is ADMIN
      MW->>SS: next()
      SS->>SS: required fields present and not blank?<br/>(name, campusZone, exactLocation, category, building, floor)
      alt a required field is missing
        SS-->>U: 400 [W3]
      else
        SS->>DB: find supplier with the same name, category,<br/>building, floor (trimmed, case-insensitive)
        DB-->>SS: existing row or none
        alt duplicate found
          SS-->>U: 409 {error, duplicate}
        else none
          SS->>DB: insert supplier (generated SUP-NNN code)
          DB-->>SS: row
          SS-->>U: 201 {success, data: supplier} [W4]
        end
      end
    end
  end
```

</details>

The User Service does not appear: the Supplier Service verifies the token locally. `GET /api/suppliers` and `GET /api/suppliers/:id` skip both middleware steps. PlantUML: `auth-supplier-write.puml`.

Check IDs in brackets are defined in `scripts/uat/uat-d2-api.mjs`; see [[D2 Evidence]].
