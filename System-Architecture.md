# Arcadia — System Architecture

The architecture of the platform as built, described against the running deployment. Where
this document differs from the Phase 1 design, the difference is called out and explained:
the plan was a hypothesis and the code is the result.

- [1. What the platform is](#1-what-the-platform-is)
- [2. C4 Level 1 — System context](#2-c4-level-1--system-context)
- [3. C4 Level 2 — Containers](#3-c4-level-2--containers)
- [4. C4 Level 3 — Components](#4-c4-level-3--components)
- [5. Service catalogue](#5-service-catalogue)
- [6. Data ownership](#6-data-ownership)
- [7. Event topology](#7-event-topology)
- [8. The purchase saga](#8-the-purchase-saga)
- [9. Cross-cutting patterns](#9-cross-cutting-patterns)
- [10. Security model](#10-security-model)
- [11. Architecture decisions](#11-architecture-decisions)

---

## 1. What the platform is

Arcadia sells games. Around that sit the things that make a store a platform: an internal
wallet, a player-to-player market for in-game items, per-game forums, reviews, seasonal
festivals, and a recommendation engine.

Four roles, and most interesting screens are gated by one:

| Role | Can do |
|---|---|
| `BASIC_USER` | Browse, buy, gift, review, post, trade items |
| `DEVELOPER` | + register games, submit for review, set prices, publish |
| `SUPPORT` | + review submissions, issue gift cards, moderate content |
| `ADMIN` | + approve registrations, grant roles, suspend accounts, run festivals |

A user has exactly one role. Gating in the UI is for tidiness; **every service verifies the
token itself**, so a hand-typed URL gets a 403 rather than data.

### Architectural style

Microservices, one database per service, communicating two ways:

- **Synchronous REST** when the answer must be current at the moment of asking — "may this
  game be sold to this person, and for how much".
- **Asynchronous Kafka events** for everything else, so a service being down delays a
  notification rather than failing a purchase.

Each service is a self-contained repository with its own tests, Dockerfile and CI pipeline.
No shared library binds them; they share only wire contracts.

---

## 2. C4 Level 1 — System context

```mermaid
graph TB
    subgraph people[" "]
        player["<b>Player</b><br/>Buys and plays games,<br/>trades items, posts"]
        developer["<b>Developer</b><br/>Publishes and prices games"]
        support["<b>Support</b><br/>Reviews submissions,<br/>moderates content"]
        admin["<b>Admin</b><br/>Approves accounts,<br/>grants roles, runs festivals"]
    end

    arcadia["<b>Arcadia</b><br/>Digital game distribution platform<br/><br/>Storefront, wallet, item market,<br/>communities, festivals"]

    bank["<b>Bank / PSP</b><br/>External payment provider<br/><i>sandbox in this deployment</i>"]
    llm["<b>LLM &amp; Embedding provider</b><br/>OpenAI-compatible API<br/><i>recommendation reasons</i>"]

    player --> arcadia
    developer --> arcadia
    support --> arcadia
    admin --> arcadia

    arcadia -->|"top-up redirect,<br/>signed callback"| bank
    arcadia -->|"embeddings,<br/>explanations"| llm

    classDef person fill:#0b6bcb,stroke:#08509c,color:#fff
    classDef system fill:#1168bd,stroke:#0b4884,color:#fff
    classDef external fill:#6b6b6b,stroke:#4d4d4d,color:#fff
    class player,developer,support,admin person
    class arcadia system
    class bank,llm external
```

Both external dependencies are optional in the sense that the platform degrades rather than
fails without them: the bank is a sandbox implementation behind an Anti-Corruption Layer,
and the recommendation service falls back to sparse scoring with no LLM configured.

---

## 3. C4 Level 2 — Containers

```mermaid
graph TB
    browser["<b>Browser</b><br/>Player, Developer,<br/>Support, Admin"]

    subgraph edge["Edge"]
        ingress["<b>Traefik Ingress</b><br/>TLS termination<br/>cert-manager, DNS-01"]
        frontend["<b>Storefront</b><br/>Next.js 16 · React 19<br/>SSR + client queries"]
        gateway["<b>API Gateway</b><br/>Go · reverse proxy<br/>CORS, rate limit,<br/>token verification,<br/>correlation ids"]
    end

    subgraph core["Core domain"]
        auth["<b>Auth &amp; Profile</b><br/>Python · :8085"]
        catalog["<b>Catalog</b><br/>Python · :8082"]
        order["<b>Order</b><br/>Python · :8083<br/><i>saga orchestrator</i>"]
        wallet["<b>Wallet</b><br/>Go · :8080 / gRPC :9090"]
        payment["<b>Payment</b><br/>Go · :8081 / gRPC :9091"]
    end

    subgraph supporting["Supporting"]
        media["<b>Media</b><br/>Python · :8084"]
        notification["<b>Notification</b><br/>Python · :8086"]
        marketplace["<b>Marketplace</b><br/>Go · :8087"]
        review["<b>Review</b><br/>Python · :8088"]
        festival["<b>Festival</b><br/>Python · :8089"]
        community["<b>Community</b><br/>Python · :8091"]
        search["<b>Search</b><br/>Python · :8092"]
        reco["<b>Recommendation</b><br/>Python · :8093"]
    end

    subgraph data["Stateful backing services"]
        postgres[("<b>PostgreSQL 16</b><br/>+ pgvector<br/>13 databases")]
        kafka[("<b>Kafka</b><br/>KRaft mode<br/>11 topics")]
        redis[("<b>Redis</b><br/>cache, rate limits,<br/>presence, idempotency")]
        minio[("<b>MinIO</b><br/>S3 object storage")]
    end

    browser --> ingress
    ingress --> frontend
    ingress --> gateway
    frontend -.->|"browser calls"| gateway

    gateway --> auth & catalog & order & wallet & payment
    gateway --> media & notification & marketplace & review
    gateway --> festival & community & reco

    order -->|"REST: saleability,<br/>recipient exists"| catalog
    order -->|"REST: discount quote"| wallet
    order -->|"REST: account exists"| auth
    wallet -->|"gRPC: initiate payment"| payment
    marketplace -->|"REST: balance"| wallet
    notification -->|"REST: staff directory"| auth
    community -->|"REST: game published"| catalog
    festival -->|"REST: audience"| auth

    auth & catalog & order & wallet & payment --> postgres
    media & notification & marketplace & review --> postgres
    festival & community & search & reco --> postgres

    auth & catalog & order & wallet & payment --> kafka
    media & notification & marketplace & review --> kafka
    festival & community & search & reco --> kafka

    auth & catalog & festival & community & search & reco --> redis
    media --> minio

    classDef edgeC fill:#1168bd,stroke:#0b4884,color:#fff
    classDef coreC fill:#2d7dd2,stroke:#1a5a9e,color:#fff
    classDef suppC fill:#5b9bd5,stroke:#3d7ab5,color:#fff
    classDef dataC fill:#7d5ba6,stroke:#5c4179,color:#fff
    class ingress,frontend,gateway edgeC
    class auth,catalog,order,wallet,payment coreC
    class media,notification,marketplace,review,festival,community,search,reco suppC
    class postgres,kafka,redis,minio dataC
```

### Why a gateway

One public origin, one CORS policy, one rate limiter, one place that mints correlation ids.
The important design decision is what the gateway does **not** do: it verifies a token if
one is present and passes its absence through untouched. It holds no route-level
authorisation table.

That is deliberate. An edge that enforces authentication needs a list of which routes are
public — login, register, browsing the catalogue — and that list is a second copy of
knowledge the services already hold. Two lists that must agree will drift. Instead, garbage
dies at the edge, and each service remains the authority on what needs a credential.

---

## 4. C4 Level 3 — Components

Every Python service follows the same clean-architecture layering; the Go services follow
the equivalent hexagonal shape. Catalog is representative:

```mermaid
graph TB
    subgraph inbound["Inbound adapters"]
        rest["<b>REST routers</b><br/>FastAPI · /v1/games,<br/>/v1/library, workflow"]
        consumer["<b>Kafka consumer</b><br/>catalog-commands"]
    end

    subgraph application["Application layer"]
        gamesvc["<b>GameService</b><br/>register, submit, price,<br/>publish, withdraw"]
        ownsvc["<b>OwnershipService</b><br/>grant, revoke, library"]
        dto["<b>DTOs</b><br/>request/response contracts"]
    end

    subgraph domain["Domain layer — no I/O"]
        game["<b>Game</b> aggregate<br/>10-state machine,<br/>versions, media, promotions"]
        ownership["<b>Ownership</b><br/>entitlement records"]
        rules["<b>Invariants</b><br/>illegal transition = 409"]
    end

    subgraph outbound["Outbound adapters"]
        repo["<b>Repositories</b><br/>SQLAlchemy 2 async"]
        publisher["<b>OutboxPublisher</b><br/>writes to outbox table<br/>in the same transaction"]
        dispatcher["<b>OutboxDispatcher</b><br/>polls, publishes to Kafka"]
    end

    db[("PostgreSQL<br/>arcadia_catalog")]
    broker[("Kafka<br/>game-events")]

    rest --> gamesvc & ownsvc
    consumer --> ownsvc
    gamesvc & ownsvc --> game & ownership
    game --> rules
    gamesvc & ownsvc --> repo & publisher
    repo --> db
    publisher --> db
    dispatcher --> db
    dispatcher --> broker

    classDef in fill:#5b9bd5,stroke:#3d7ab5,color:#fff
    classDef app fill:#2d7dd2,stroke:#1a5a9e,color:#fff
    classDef dom fill:#f5a623,stroke:#c4841c,color:#000
    classDef out fill:#7d5ba6,stroke:#5c4179,color:#fff
    classDef store fill:#4d4d4d,stroke:#333,color:#fff
    class rest,consumer in
    class gamesvc,ownsvc,dto app
    class game,ownership,rules dom
    class repo,publisher,dispatcher out
    class db,broker store
```

The dependency rule is enforced, not merely intended: the domain layer imports nothing from
`adapters`, and community-service has an architecture test that fails the build if it does.

---

## 5. Service catalogue

### Core domain

| Service | Owns | Key decision |
|---|---|---|
| **auth-profile-service** | Accounts, roles, sessions, profiles, presence | Registration lands `ACTIVE`; only role upgrades need an administrator. Passwords hashed with bcrypt off the event loop. |
| **catalog-service** | Games, the publishing workflow, ownership | An illegal state transition is a 409, not a no-op. Ownership lives here, not in Order. |
| **order-service** | Purchases, gifts, pre-orders, instalments | Orchestrates the purchase saga. Money never moves here — it publishes commands. |
| **wallet-service** | Balances, append-only ledger, gift cards, discounts | The ledger is the source of truth; the balance column is a cached projection reconciled on demand. |
| **payment-service** | Payment intents, bank callbacks | An Anti-Corruption Layer. One switch chooses the provider; a sandbox bank ships with it. |

### Supporting

| Service | Owns | Key decision |
|---|---|---|
| **media-service** | Uploads, storage, signed delivery | Content type verified against the file's leading bytes, not its extension. Public images get direct S3 URLs. |
| **notification-service** | Notifications | A terminal consumer: subscribes to five topics, produces nothing. Translates events into notifications, including staff-directed ones. |
| **marketplace-service** | Item definitions, holdings, order book, trades | Price-then-time priority matching. Both wallets move or neither does. |
| **review-service** | Reviews, ratings, reports | Ownership is checked via Catalog's entitlement route — including refunded owners. |
| **festival-service** | Festivals, discount proposals | Support proposes a discount; the **developer** decides. Requirement 1.9 in both halves. |
| **community-service** | Posts, comments, reactions, moderation | Cursor pagination. Publishes `community-events`; Search and Profile consume. |
| **search-service** | Full-text post index | A read-model built entirely from `community-events`. |
| **recommendation-service** | User taste profiles, suggestions | Sparse scoring by default; semantic vectors (pgvector) and LLM-written reasons when configured. |

### Edge

| Component | Notes |
|---|---|
| **api-gateway** | Longest-prefix routing, strips prefixes, rewrites redirect `Location` headers so no internal hostname reaches a browser. Minimum 3 replicas. |
| **arcadia-frontend** | Next.js 16 App Router. Public browsing without an account; the signed-in shell behind an auth guard. A mock adapter mirrors every service for offline development. |

---

## 6. Data ownership

Thirteen PostgreSQL databases on one server, one per service. No service reads another's
tables — a foreign key across a service boundary would make independent deployment a
fiction.

```mermaid
erDiagram
    USER ||--o{ OWNERSHIP : holds
    USER ||--|| WALLET : has
    USER ||--o{ ORDER : places
    GAME ||--o{ OWNERSHIP : "granted as"
    GAME ||--o{ GAME_VERSION : has
    GAME ||--o{ PROMOTION : "discounted by"
    ORDER ||--o| GIFT : "may be"
    ORDER ||--o| INSTALMENT_PLAN : "may have"
    WALLET ||--o{ LEDGER_ENTRY : records
    GAME ||--o{ REVIEW : receives
    GAME ||--o{ POST : discusses
    GAME ||--o{ MARKET_ITEM : "drops"
    MARKET_ITEM ||--o{ HOLDING : "held as"
    MARKET_ITEM ||--o{ MARKET_ORDER : "traded via"
    FESTIVAL ||--o{ PROMOTION : proposes

    USER {
        uuid id PK
        string email UK
        string display_name
        enum role
        enum state
    }
    GAME {
        uuid id PK
        uuid developer_id
        enum state "10-state machine"
        money final_price
        int discount_bps
    }
    OWNERSHIP {
        uuid id PK
        uuid game_id
        uuid owner_id
        uuid order_id
        string gifted_by
    }
    ORDER {
        uuid id PK
        uuid buyer_id
        enum state
        enum saga_step
        money total_charged
        money developer_share
        money platform_share
    }
    LEDGER_ENTRY {
        uuid id PK
        uuid wallet_id
        money amount "signed"
        string reason
    }
```

The entities above live in **different databases**. The relationships are logical, carried
by id references and kept consistent by events, not by referential integrity.

| Database | Service | Holds |
|---|---|---|
| `arcadia_auth` | auth-profile | users, sessions, role requests, profiles, login audit |
| `arcadia_catalog` | catalog | games, versions, media refs, reviews of submissions, ownership, promotions |
| `arcadia_order` | order | orders, gifts, instalment plans, saga state, idempotency keys |
| `arcadia_wallet` | wallet | wallets, ledger, holds, gift cards, discount codes |
| `arcadia_payment` | payment | payment intents, provider references |
| `arcadia_media` | media | media metadata, ownership, quotas |
| `arcadia_notification` | notification | notifications, read state |
| `arcadia_marketplace` | marketplace | items, holdings, orders, trades |
| `arcadia_review` | review | reviews, reactions, reports |
| `arcadia_festival` | festival | festivals, participating games |
| `arcadia_community` | community | posts, comments, reactions, reports |
| `arcadia_search` | search | post index |
| `arcadia_recommendation` | recommendation | game profiles, user preferences, embeddings (`vector`) |

---

## 7. Event topology

Eleven Kafka topics. Events are named `arcadia.<context>.v1.<EventName>` and carry a common
envelope: `event_id`, `event_type`, `schema_version`, `occurred_at`, `producer`,
`correlation_id`, `aggregate_id`, `payload`.

```mermaid
graph LR
    subgraph producers["Producers"]
        auth[Auth]
        catalog[Catalog]
        order[Order]
        wallet[Wallet]
        payment[Payment]
        media[Media]
        marketplace[Marketplace]
        review[Review]
        festival[Festival]
        community[Community]
    end

    ue(("user-events"))
    ge(("game-events"))
    pe(("purchase-events"))
    we(("wallet-events"))
    wc(("wallet-commands"))
    cc(("catalog-commands"))
    pye(("payment-events"))
    te(("trade-events"))
    re(("review-events"))
    fe(("festival-events"))
    ce(("community-events"))
    me(("media-events"))

    auth --> ue
    catalog --> ge
    order --> pe & wc & cc
    wallet --> we
    payment --> pye
    marketplace --> te
    review --> re
    festival --> fe
    community --> ce
    media --> me

    subgraph consumers["Consumers"]
        notif[Notification]
        reco[Recommendation]
        search[Search]
        profile[Profile projection]
    end

    ue --> notif & marketplace & review & community & profile
    ge --> notif & reco & review & festival & community & catalog
    pe --> notif & reco
    we --> order & auth
    wc --> wallet
    cc --> catalog
    pye --> wallet
    te --> notif & auth & wallet
    re --> notif & reco
    fe --> notif
    ce --> search & profile

    classDef prod fill:#2d7dd2,stroke:#1a5a9e,color:#fff
    classDef topic fill:#f5a623,stroke:#c4841c,color:#000
    classDef cons fill:#5b9bd5,stroke:#3d7ab5,color:#fff
    class auth,catalog,order,wallet,payment,media,marketplace,review,festival,community prod
    class ue,ge,pe,we,wc,cc,pye,te,re,fe,ce,me topic
    class notif,reco,search,profile cons
```

**Commands versus events.** `wallet-commands` and `catalog-commands` carry imperatives with
one intended handler; every `*-events` topic carries facts that already happened and may
have any number of consumers. Keeping them on separate topics means a new consumer can
subscribe to facts without accidentally receiving instructions.

---

## 8. The purchase saga

The most complex flow, and the one that justifies the architecture. Buying a game spans
three services and must never leave a buyer charged without a game, or holding a game
nobody was paid for.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant G as Gateway
    participant O as Order
    participant C as Catalog
    participant W as Wallet
    participant K as Kafka
    participant N as Notification

    B->>G: POST /orders/v1/orders<br/>{game_id} + Idempotency-Key
    G->>O: forward (token verified)

    O->>C: GET saleability(game, buyer)
    C-->>O: price, publishable, not already owned
    O->>O: create Order (PENDING, step=DEBIT)
    O-->>B: 202 Accepted

    O->>K: DebitWalletCommand
    K->>W: consume
    W->>W: debit, append ledger entry
    W->>K: WalletDebited
    K->>O: consume → step=OWNERSHIP

    O->>K: GrantOwnershipCommand
    K->>C: consume
    C->>C: create Ownership
    C->>K: OwnershipGranted
    K->>O: consume → step=SPLIT

    O->>K: CreditWalletCommand ×2<br/>(developer 70%, platform 30%)
    K->>W: consume
    W->>K: WalletCredited ×2
    K->>O: consume → COMPLETED

    O->>K: PurchaseCompleted
    K->>N: consume
    N->>N: notify buyer and developer
```

### Failure and compensation

```mermaid
stateDiagram-v2
    [*] --> PENDING: order placed
    PENDING --> FAILED: debit rejected<br/><i>nothing to compensate</i>
    PENDING --> OWNERSHIP: wallet debited
    OWNERSHIP --> COMPENSATING: grant failed
    COMPENSATING --> FAILED: refund issued
    OWNERSHIP --> SPLIT: ownership granted
    SPLIT --> COMPLETED: shares credited
    COMPLETED --> REFUNDING: refund requested<br/><i>within 12 hours</i>
    REFUNDING --> REFUNDED: reversals confirmed
    COMPLETED --> [*]
    FAILED --> [*]
    REFUNDED --> [*]
```

Three properties hold throughout, and each is load-bearing:

**Every step is idempotent.** Kafka delivers at least once, and duplicates genuinely do
arrive. Each transition is guarded on the step the aggregate expects, so a repeat is a
no-op rather than a second debit.

**Compensation only runs after the buyer was charged.** A failed debit needs no
compensation — nothing moved — and refunding it would credit a wallet that was never
debited.

**A lost reply heals.** A sweeper finds sagas that have stopped advancing and re-issues the
command they are waiting on. Without it, one dropped message leaves a buyer charged with no
game and no error, discovered only by a support ticket.

### Variants

| Flow | Difference |
|---|---|
| **Gift** | The recipient is resolved from an email or display name first, and their account is verified to exist before anything is charged. Ownership goes to them; the debit comes from the buyer. Not refundable. |
| **Pre-order** | Starts at `HOLD` rather than `DEBIT`. Money is reserved, not spent; captured at release, released on cancellation. |
| **Instalments** | The game is granted from the first payment. The order sits in `PAYING`, not `COMPLETED` — the buyer has the game and the platform has not been paid for it. Missed payments past the grace period revoke the entitlement (`DEFAULTED`). |

---

## 9. Cross-cutting patterns

### Transactional outbox

Every service that publishes events writes them to an `outbox` table **inside the same
database transaction** as the state change, and a dispatcher polls that table and publishes
to Kafka. Either the state changed and the event will be delivered, or neither happened.

```mermaid
sequenceDiagram
    participant S as Service
    participant DB as PostgreSQL
    participant D as Dispatcher
    participant K as Kafka

    S->>DB: BEGIN
    S->>DB: UPDATE aggregate
    S->>DB: INSERT INTO outbox
    S->>DB: COMMIT
    Note over S,DB: atomic — both or neither
    loop every N ms
        D->>DB: SELECT unpublished
        D->>K: publish
        D->>DB: mark published
    end
```

The alternative — publishing to Kafka inside the request — fails the moment the broker is
briefly unavailable, and leaves the database changed with no event.

### Idempotency

Money-moving writes require an `Idempotency-Key` header. The services deliberately refuse
to invent one: only the caller knows whether a second request is a new purchase or the same
one arriving twice. The storefront mints a key per mutation and reuses it across retries of
that same request.

### Correlation ids

There is no distributed tracing backend. Instead one `X-Correlation-Id` is minted at the
gateway, propagated through HTTP headers and the Kafka envelope, and stamped on every log
line. It answers the question that actually matters — *show me every line for this
purchase, across all the services it touched* — for the cost of one string.

### Money

`amount_minor` is a **string** on the wire holding an integer count of minor units, because
a JavaScript client truncates integers above 2^53. Arithmetic is integer-only:

- Splits use integer division; the remainder goes to the last part.
- Discounts are basis points (`2000` = 20%), never floats.
- The developer's 70% is computed from the game's price, capped at what was actually
  charged.

### Health and readiness

Every service exposes `/livez`, `/readyz` and `/metrics`. Liveness deliberately checks
nothing — conflating the two means a database blip restarts every replica, turning a brief
outage into a long one.

---

## 10. Security model

```mermaid
graph LR
    browser["Browser"] -->|"HTTPS"| ingress["Ingress<br/>TLS via cert-manager"]
    ingress --> gw["Gateway<br/>· CORS allow-list<br/>· rate limit<br/>· verify token if present"]
    gw -->|"Bearer JWT<br/>+ X-Correlation-Id"| svc["Service<br/>· verify signature<br/>· check role<br/>· check ownership"]
    svc --> db[("Own database only")]

    classDef n fill:#2d7dd2,stroke:#1a5a9e,color:#fff
    class ingress,gw,svc n
```

| Layer | Control |
|---|---|
| Transport | TLS everywhere at the ingress; Let's Encrypt via DNS-01, so certificates issue behind a proxy |
| CORS | An allow-list, never `*` — a wildcard plus a bearer token lets any page call the API with a phished token |
| Authentication | HS256 JWTs with issuer and audience claims, verified independently by every service |
| Authorisation | Role checks in each service; ownership checks in the domain layer |
| Passwords | bcrypt, hashed off the event loop so one sign-in cannot stall the process |
| Secrets | Kubernetes secrets, never in manifests or images |
| Uploads | Content type verified against magic bytes; downloads served `attachment` with `nosniff` |
| Headers | `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, strict CSP |

**Known limitation.** The platform signs JWTs symmetrically (HS256) with a shared secret,
which means any service able to verify a token can also mint one. This is what lets a
service call a sibling without a separate credential. Moving to RS256 would remove that
ability and require real client credentials — a deliberate trade recorded here rather than
discovered later.

---

## 11. Architecture decisions

| # | Decision | Why | Trade-off accepted |
|---|---|---|---|
| 1 | Microservices with a database each | Independent deployment; a failure in Community cannot take down purchases | Distributed transactions, eventual consistency |
| 2 | Saga over 2PC | No distributed locks; each service commits locally | Compensation logic must be written and tested |
| 3 | Transactional outbox | State and event are atomic | A polling dispatcher adds latency measured in hundreds of ms |
| 4 | Gateway does not authorise | One source of truth for what needs a credential | Every service must verify for itself |
| 5 | Correlation id, not a tracing backend | Answers the real question with no collector to run | No latency waterfalls or span trees |
| 6 | Two languages, Go and Python | Go where throughput and money precision matter; Python where domain modelling dominates | Two toolchains, two CI shapes |
| 7 | Money as integer minor units in strings | Exact arithmetic; survives JavaScript | Every client must parse deliberately |
| 8 | Kafka commands separate from events | A consumer of facts cannot accidentally receive instructions | More topics to operate |
| 9 | Mock adapter mirrors every service | The storefront develops and demos with no backend | The mock must be kept honest — a divergence hides real bugs |
| 10 | pgvector in the same PostgreSQL | Semantic search without a second datastore | Postgres image must carry the extension |

### Where the build differs from Phase 1

| Phase 1 said | Built as | Reason |
|---|---|---|
| Order states: PENDING/COMPLETED/FAILED/REFUNDED | Added `RESERVED`, `REFUNDING`, `PAYING`, `DEFAULTED`, `CANCELLED` | Claiming `REFUNDED` before the wallet confirms overstates what happened to somebody's money |
| Support publishes games (§6.4 diagram) | The **developer** publishes | Requirement 1.3 gives pricing and publication to the developer, and was finalised later |
| OpenTelemetry collector for tracing | Correlation ids only | A collector to run and nobody reading span trees; the id answers the question asked in practice |
| 14 services | 14 services, 12 behind the gateway | `search-service` is reached only through Community; the frontend never calls it directly |
