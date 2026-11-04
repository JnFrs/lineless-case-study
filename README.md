# LineLess

> **A real-time mobile ordering and fulfillment platform for high-volume venues.**

🌐 **Website:** [lineless.io](https://lineless.io)

LineLess enables customers to browse a venue's menu, order and pay directly from their phones, while staff manage incoming orders through a real-time fulfillment workflow and managers monitor operations through a dedicated dashboard.

> The application source is maintained privately. This public case study describes the implementation reviewed on **4 November 2026**, using the current local application checkout, configuration, migrations, tests and retained simulation results. Implemented behavior is distinguished from external integrations awaiting live validation and future work. Local simulations are not production measurements.

## Overview

In busy bars, clubs, event venues and cinemas, customers often have to queue before they can place an order. LineLess moves ordering and payment to the customer's phone, then connects the paid order to preparation, collection and operational supervision.

The engineering problem extends beyond accepting orders: preparation can outpace collection, several employees can act on the same ticket, payment notifications can repeat, and a disconnected device can return with stale actions. LineLess addresses these through backend state transitions, transactional quantity updates, capacity-aware preparation release and explicit replay rules.

The current domain treats an **organization as a venue** and a **bar as a service area**. Preparation operates on whole orders; individual products are not independently scheduled production tasks.

## Platform

The customer, staff and manager experiences are routes within one React application, backed by the same business rules.

| Experience | Current capabilities |
| --- | --- |
| Customer | Open a venue/service-area or table QR link; browse products and availability; manage a cart; view preparation estimates; choose pickup or table service; use hosted Stripe Checkout; split payment equally, by items or by custom amount; follow active orders and present a QR ticket. |
| Staff | Read the paid preparation queue; claim/release orders; start and finish preparation; scan or enter a ticket identifier; hand over selected quantities or complete a handover; view published schedules. Selected order actions can be queued during connectivity loss. |
| Manager and owner | Manage service areas, menus/images, tables, staff/roles, schedules and payment settings within authorized scope. Operational views include order history, problem orders, sales/preparation analytics, stock operations and Live Operations. |
| Live Operations | View paid-order counts, observed waits and output, service-area pressure, deterministic alerts, pickup occupancy and backpressure. Configure pickup capacity and current staff duty. An optional read-only Copilot explains selected operational evidence. |
| Inventory operations | Configure variants and ingredient recipes; confirm receipts, counts, waste, returns and adjustments; inspect movements and unresolved consumption; review catalog imports and Square synchronization. Orders and Stock can be enabled independently. |

In-app order updates use Socket.IO. Ready SMS is an optional Twilio integration, dependent on runtime configuration and provider availability. Preparation estimates do not include every delay introduced by pickup holds.

Authentication distinguishes guest customer sessions from staff accounts. Persisted roles include client, employee, bartender, stock agent, owner, manager and administrator; organization membership and service-area assignments further restrict access.

## Tech Stack

Versions below come from the reviewed dependency files and deployment assets; they do not assert the versions currently running on hosted services.

| Layer | Verified technologies |
| --- | --- |
| Frontend | React **18.3.1**, TypeScript **5.9.3**, **Vite 8.2.2**; React Router 7, MUI 7, Recharts 3, i18next, Socket.IO client 4.8.1, ZXing and QR rendering. Vite is the current build tool; CRA is no longer the build path. |
| Gateway | Node.js **20** Docker image, Express **4.22.2**, Socket.IO **4.8.1**, Axios, JSON Web Tokens and Multer. |
| Business backend | **Java 17** target and Docker runtime, **Spring Boot 3.4.3**, Spring MVC, Spring Data JPA/Hibernate and JdbcTemplate in shared Spring transactions; BCrypt password hashing. |
| Persistence | **PostgreSQL**, Flyway migrations **V1–V18**, Hibernate schema validation and HikariCP. Retained local integration/release evidence uses PostgreSQL 17. |
| Payments and integrations | Stripe Checkout/Connect via **stripe-java 32.2.0**; optional Twilio SMS; Square catalog/order integration; optional OpenAI Responses adapter for Manager Copilot. |
| Verification | Vitest 4/Testing Library, Node's test runner, JUnit/Spring integration tests, and k6 with a Node staff/realtime companion. |
| Deployment assets | Vercel SPA rewrite configuration, separate gateway/backend Dockerfiles, environment-based configuration and a GitHub Actions pickup regression workflow. |

## Architecture

The gateway is the normal public API boundary. Spring remains a modular monolith: order, catalog, inventory, payment, integration and analytics domains share PostgreSQL rather than being separate network services.

```mermaid
flowchart LR
    subgraph Browser["One React SPA"]
        C["Customer ordering and ticket"]
        S["Staff queue and scanner"]
        M["Management and Live Operations"]
    end

    G["Node.js gateway<br/>Express, JWT, Socket.IO"]
    B["Spring Boot<br/>Business rules and transactions"]
    DB[("PostgreSQL")]
    P["Stripe Checkout and API"]
    Q["Square API and webhooks"]
    T["Twilio SMS"]
    AI["OpenAI Responses"]

    C -->|"REST"| G
    S -->|"REST"| G
    M -->|"REST"| G
    G <-->|"Socket.IO: WebSocket or polling"| Browser
    G -->|"Trusted service identity"| B
    B --> DB
    B -->|"Create and verify checkout"| P
    C -->|"Redirect to hosted checkout"| P
    P -->|"Signed webhook"| G
    Q -->|"Signed webhook"| G
    B -->|"Catalog and completed orders"| Q
    B -.->|"Optional ready notification"| T
    B -.->|"Optional bounded read-only context"| AI
```

**Gateway:** issues and validates JWT sessions, applies CORS/rate limits and authorization, forwards REST and uploads, preserves signed webhook bodies, and emits realtime updates after successful backend calls. It does not own payment or order truth.

**Backend:** validates prices, availability, identities, fulfillment and transitions; persists orders/payments; enforces claims and capacity; processes consumption and provider events; builds operational projections.

**Database:** holds business state, versions, audit/idempotency records, integration inboxes and constraints. Product images use a backend upload directory proxied by the gateway; an object-storage integration is not present.

## Order Lifecycle

Customer checkout creates a fulfillment order only after server-side payment confirmation. In the paid customer queue, `PENDING` means work awaiting preparation, not an unpaid checkout. A separate staff creation API can persist an unpaid order; preparation still requires a `PAID` payment record.

```mermaid
stateDiagram-v2
    [*] --> PENDING: Confirmed payment
    PENDING --> PREPARING: Authorized start and capacity check
    PENDING --> CANCELLED
    PREPARING --> READY: Whole order prepared
    PREPARING --> CANCELLED
    READY --> READY: Partial quantity handover
    READY --> DELIVERED: All quantities handed over
    READY --> NO_SHOW
    READY --> CANCELLED
    NO_SHOW --> DELIVERED: Explicit status recovery
    DELIVERED --> [*]
    CANCELLED --> [*]
```

The backend enforces state transitions under order locks. The READY self-loop represents a quantity update without a status change. `NO_SHOW → DELIVERED` is supported through status recovery; the ordinary pickup and partial-delivery commands reject no-show tickets. Cancellation records an operational state and does not automatically refund a normal paid order or restore already consumed ingredients.

Starting/finishing preparation checks payment, staff scope, claims and the expected order version. Whole-order completion records actual readiness separately from the estimated ready time. Partial handover changes item quantities and advances the parent version while the order remains `READY`. A full handover records delivery time and actor.

## Payment and Order Flow

The browser requests a checkout session; the backend validates the cart and constructs provider metadata. The browser then redirects to Stripe-hosted Checkout. The success page asks the backend to retrieve and verify the provider session and its owner; a redirect alone cannot establish payment.

```mermaid
sequenceDiagram
    actor Customer
    participant UI as Customer SPA
    participant G as Gateway
    participant B as Spring Boot
    participant DB as PostgreSQL
    participant P as Stripe
    participant Staff as Staff SPA

    Customer->>UI: Submit cart
    UI->>G: Create checkout session
    G->>B: Cart with authenticated identity
    B->>DB: Validate venue, catalog and stock availability
    B->>P: Create Checkout Session
    P-->>B: Session and hosted URL
    B-->>G: Checkout URL
    G-->>UI: Checkout URL
    UI->>P: Redirect customer for payment

    par Signed asynchronous notification
        P->>G: Checkout completed or async payment result
        G->>B: Raw webhook body and signature
        B->>DB: Claim unique event ID in transaction
    and Browser return, if it occurs
        UI->>G: Request session status
        G->>B: Retrieve status for authenticated customer
        B->>P: Retrieve Checkout Session
        P-->>B: Authoritative session/payment status
    end

    Note over B,DB: Only a paid session can materialize the normal order
    B->>DB: Insert order, items, PAID payment and ticket in fresh transaction
    Note over B,DB: Unique checkout-session reference arbitrates competing inserts
    DB-->>B: Commit or retrieve the winning order
    B-->>G: Ticket/result
    G-->>UI: Ticket response or order update
    G-->>Staff: Order upsert after backend success
```

The diagram combines two competing confirmation paths, which need not arrive in this order. Webhooks handle completed, asynchronous success/failure and expired sessions; an unpaid completion does not create the normal fulfillment order. Direct backend webhook delivery is also accepted by the code, but immediate gateway Socket.IO emission depends on the webhook traversing the gateway.

Split checkout has its own persisted basket, contribution reservations and lifecycle. Equal shares, item quantities and custom amounts cannot reserve more than the remaining funding. A final order is materialized when funding is complete. Cancellation/expiration reconciles provider sessions and refunds paid contributions for incomplete splits.

## Engineering Challenges

### 1. Protecting pickup capacity without losing paid work

**Problem.** Faster preparation can create an unsafe physical backlog when collection is slower. Counting only ready orders misses work already in preparation that will soon occupy staging.

**Approach.** One shared pickup station is modeled per venue. `READY + PREPARING` pickup orders reserve whole-order staging slots. A fresh backend capacity check gates `PENDING → PREPARING` across the dedicated, legacy and offline entry points. An organization-row `FOR NO KEY UPDATE` lock serializes release decisions across backend instances without conflicting with checkout's foreign-key checks.

| Backpressure state | Release behavior |
| --- | --- |
| `NORMAL` | Allow new starts while capacity remains. |
| `CAUTION` | Allow starts, expose rising staging/throughput pressure. |
| `THROTTLE` | Hold new starts when reserved slots reach capacity, or configured staffing/rate-pressure conditions apply. |
| `CRITICAL` | Hold new starts when ready occupancy reaches the highest staging threshold. |

Default staging thresholds are 70% warning, 87.5% pressure and 95% critical, with reservation saturation checked independently. A hold returns HTTP 429 without persisting a claim, version change or transition. Running preparation and pickup continue; table-service preparation bypasses this pickup-only gate.

Current duty records distinguish preparation, pickup and off-duty staff. Estimated capacity uses a configurable service-time assumption, not measured employee utilization. Missing duty data remains unknown. A conservative recommendation can identify one idle pickup-capable preparer for manager review; it never moves staff automatically.

**Trade-off and outcome.** Reserving space for all running preparation is conservative and can leave staging temporarily underused. The controller recomputes thresholds without persisted hysteresis or a recovery timer, so adjacent states can oscillate. It protects staging while moving excess demand into the paid pending queue; sustained overload can still increase customer wait. Integration tests cover concurrent starts competing for the last slot, table-service exclusion and recovery after handoff. The measured experiments below verify queue placement and recovery.

### 2. Coordinating employees, stale clients and offline replay

**Problem.** Two employees can scan the same ticket, or an offline device can submit quantities selected before another employee's handover. Retrying an increment blindly can deliver the same units twice.

**Approach.** Quantity delivery locks and refreshes the order and its items, checks `expectedVersion`, combines repeated product IDs, validates every requested quantity, then applies the transaction. The losing stale request receives HTTP 409. Preparation claims coordinate employees; authorized management can override claims. A duplicate preparation completion at the same target is a no-op for timestamps, stock and SMS.

Selected staff actions use an IndexedDB queue. Replay is authorized again and binds the idempotency key to the original staff member, canonical order, expected version and request fingerprint. A held pickup start remains retryable with its original key; dependent actions for that order wait, while independent handovers can free capacity. The client retries held work every five seconds while connected. Version conflicts require refresh/review rather than automatic quantity rebasing.

For realtime delivery, the gateway emits versioned order upserts to authorized service-area/order rooms. Initial load and reconnect reconcile through REST. Live Operations uses a separate consistent projection: read-only `REPEATABLE_READ`, bounded reads, one in-flight snapshot per subscribed venue, two-second invalidation coalescing and 15-second reconciliation. Section patches require an exact base version; gaps trigger resync, and stale/duplicate patches are rejected. Reconnect rejoins with current authorization, and revoked access clears the projection.

**Trade-off and outcome.** Realtime delivery is best-effort; there is no durable event broker/outbox for gateway order broadcasts. Snapshot reconciliation repairs views rather than assuming every event arrived. Rooms, projection versions and rate limits are process-local, so the current topology requires one gateway replica. PostgreSQL concurrency tests verify online/offline delivery races, duplicate preparation and replay authorization; stream tests cover gaps, delayed patches and reconnects. Offline support covers cached data and selected staff mutations, not offline payment or a complete offline-first application.

### 3. Reconciling payment notifications with database commits

**Problem.** A webhook can repeat or race the returning browser. A lost provider response can leave split checkout creation ambiguous even though a reservation was accepted.

**Approach.** Signed Stripe events are claimed by unique event ID inside the webhook transaction. Normal paid-order insertion runs in a fresh transaction with a unique checkout-session reference: if two confirmation paths race, one insert wins and the other retrieves the committed order. This prevents duplicate fulfillment orders without relying on frontend state.

Split contributions reserve the remaining amount/items durably before provider creation, retain ambiguous attempts, and reuse provider idempotency keys. Definitive rejection, asynchronous failure, cancellation and expiration have distinct reconciliation paths. Refund retries also use stable keys. Organizations can charge the platform Stripe account or use a configured Connect destination.

**Trade-off and outcome.** PostgreSQL and Stripe do not share an atomic transaction. These mechanisms make specific operations replay-safe; they do not prove that every paid-but-unmaterialized order will be recovered automatically. Cart/venue changes between checkout and materialization can still cause failures. Normal checkout has no general background payment reconciliation job, and a committed order can outlive a failed realtime broadcast. Integration evidence covers signed split webhooks without a browser return, duplicate notifications, rollback of invalid event processing, asynchronous failure, concurrent funding and expiration/refund behavior. Live provider behavior remains a separate deployment check.

### 4. Unifying order and POS inventory without conflating money and stock

**Problem.** LineLess orders and POS notifications can describe the same physical sale repeatedly. A refund is a financial event and does not establish that ingredients returned to inventory. Physical counts also race ongoing consumption.

**Approach.** A provider-independent consumption engine records a source identity per service area and sale line. LineLess submits consumption at `READY`; Square submits completed order lines. Stable variant IDs select ingredient recipes. Event, stock movements and balance updates commit together, with unique identities preventing double contribution. Reusing an identity with different physical content is rejected.

Stock writes serialize per service area before ingredient locks are taken in ID order. Missing mappings/recipes and stock-disabled events remain durable and repairable. Physical-count confirmation applies **counted quantity minus the theoretical quantity at observation** to the current balance, preserving intervening sales. A manual revision change requires recounting.

Square adds signature verification, a durable inbox, retryable workers, expiring claims with fencing, catalog import proposals, confirmed mappings and catch-up. Unsupported modifiers or fractional quantities go to review. Payments/refunds remain financial-only; pre-completion voids do not consume stock. Physical returns/waste require their own explicit operation.

**Trade-off and outcome.** Per-area serialization simplifies correctness at the expense of write parallelism. Stock is checked at checkout but not reserved during payment/preparation; actual consumption can produce a negative theoretical balance. Cancellation after preparation does not automatically reverse physical consumption. Additional variants exist in catalog/inventory, while the current LineLess ordering flow sells the default variant. PostgreSQL tests cover duplicate/concurrent consumption, rollback, count reconciliation, partial POS retries and refund separation. Square's HTTP/OAuth behavior has mocked test coverage; a real sandbox end-to-end run is still required.

### 5. Keeping operational AI within validated evidence

**Problem.** An operational assistant must not invent metrics, expose raw customer data or hold a database connection while a model responds.

**Approach.** Manager Copilot is disabled by default and runs only on request. An authorized, consistent database read produces an allow-listed aggregate context with evidence IDs and labeled facts, estimates and alerts. The read transaction ends before the OpenAI request.

The model selects current evidence IDs and reviewed interpretation/recommendation IDs under a strict schema. The server validates those selections and constructs the displayed text and numbers itself. Raw orders, customer/staff identities, credentials and stock records are excluded. There are no model tools or operational write calls.

**Trade-off and outcome.** The reviewed vocabulary deliberately limits expressiveness. Missing data is disclosed; confidence remains limited, and service-area names cannot establish category-specific preparation performance. Two concurrent backend requests, provider deadlines and a separate gateway rate limit bound optional work. Provider failure leaves ordering and deterministic operations usable. Tests verify authorization, malformed/unknown evidence rejection, concurrency, timeout behavior and provider execution after the database transaction closes. Actual model access, quality and hosted latency were not validated by those mocked tests.

## Performance Evidence

All results below are **historical local simulations**, using authenticated application APIs, PostgreSQL, Socket.IO clients and an isolated synthetic payment adapter. They exclude real Stripe latency, browser rendering, customer behavior and hosted infrastructure. No new load campaign was run for this documentation update.

### One, two and three pickup workers

The retained final comparison uses **12 scheduled arrivals/minute for 10 minutes**, **12 preparation workers**, **24 staging slots**, variable carts/preparation times and **2–8 seconds per handoff plus a 0.5-second worker pause**. Runs were sequential, one per staffing level, with up to 15 minutes allowed to drain.

| Pickup workers | Paid orders / finally delivered | Delivered/min during traffic | Delivered/min including drain | Maximum READY | READY → handoff P95 | Order creation → handoff P95 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 119 / 119 | 9.93 | 10.09 | 17 | 96.40 s | 111.06 s |
| 2 | 120 / 120 | 10.92 | 10.17 | 6 | 10.59 s | 95.97 s |
| 3 | 120 / 120 | 11.01 | 10.49 | 5 | 7.68 s | 127.05 s |

“During traffic” divides handovers completed before the runner marks traffic ended by that measured interval, which includes generator shutdown overhead. “Including drain” divides all completed orders by the full measured workload window through drain/final checks. It does not mean every order completed within the ten-minute arrival phase. **Both P95 columns include orders completed during drain**; order-to-handoff uses persisted creation/delivery timestamps, not browsing or payment initiation.

The corresponding private run reports end in `1791818495616`, `1791819222162` and `1791819948873`; the retained comparison summary ties them to worker counts and post-drain database checks. All three report zero correctness failures and complete drain. The one-worker case entered CAUTION; none of these 24-slot runs exercised THROTTLE.

Additional workers reduced observed pickup waiting in these samples, but total-order P95 was not monotonic. Random product mix, preparation and handoff durations prevent a controlled causal speedup claim. These are operational comparisons, not maximum sustainable throughput or production SLOs.

### Deterministic overload and recovery

A separate fixed-workload campaign uses one item per order, 12 preparers, one pickup worker, two-second preparation and eight-second handoff. It runs a 3/minute baseline for two minutes, an 18/minute overload for three minutes, stops arrivals until empty/NORMAL is stable, then resumes at 3/minute for one minute. A 16-slot case is compared with a 10,000-slot reference using the same policy.

| Observed measure | Reference | 16-slot case |
| --- | ---: | ---: |
| Accepted orders at end of initial arrivals | 60 | 60 |
| Paid pending / preparing / ready / delivered then | 0 / 0 / 33 / 27 | 17 / 3 / 13 / 27 |
| Maximum READY | 34 | 16 |
| Maximum PREPARING + READY | 34 | 16 |
| Maximum paid pending queue | 1 | 20 |
| Final delivered, including resumed work | 63 | 63 |
| READY → handoff P95, including recovery/drain | 269.98 s | 134.71 s |
| Order creation → handoff P95, including recovery/drain | 272.42 s | 273.76 s |

The retained campaign comparison `1791840050563` reports both experiments and queue-placement assertions passed. It shows the intended result: physical congestion decreased while work waited before preparation, with essentially unchanged total fulfillment time in this experiment.

A newer **3 November 2026** bounded regression (`ci-1793730822778-b176dd78`, local working-tree build) separately reports **63 paid/63 delivered**, real held starts, NORMAL/CAUTION/THROTTLE observations, completion of running work under holds, recovery to NORMAL and release of new work afterward. Both maximum READY and maximum reserved occupancy were 16. This is evidence of a passing deterministic THROTTLE/recovery test, not a claim that the full hosted CI campaign or current production deployment passed.

The workload/service delays are deterministic; HTTP latency and process scheduling are not. Backpressure time measurements are sampled at five-second intervals. Historical benchmark builds precede the final 4 November commits; current targeted regressions validate subsequent behavior changes, not a rerun of these performance numbers.

## Data Model

This selective ER diagram uses recognizable domain names and omits columns, assignment tables, integration inbox details and several audit/configuration entities. It is a conceptual simplification, not the complete production schema.

```mermaid
erDiagram
    ORGANIZATION ||--o{ BAR : owns
    ORGANIZATION ||--o{ USER : employs
    ORGANIZATION ||--o| PICKUP_SETTINGS : configures
    BAR ||--o{ DRINK : offers
    BAR ||--o{ BAR_TABLE : contains
    BAR ||--o{ ORDERS : receives
    CUSTOMER_SESSION o|--o{ ORDERS : owns
    ORDERS ||--|{ ORDER_DRINK : contains
    DRINK ||--o{ ORDER_DRINK : references
    ORDERS ||--o| PAYMENT : records
    ORDERS ||--o{ ORDER_STATUS_EVENT : audits
    SPLIT_ORDER o|--o| ORDERS : materializes
    SPLIT_ORDER ||--|{ SPLIT_ORDER_ITEM : freezes
    SPLIT_ORDER ||--o{ SPLIT_PAYMENT_SHARE : funds
    DRINK ||--|{ MENU_ITEM_VARIANT : defines
    MENU_ITEM_VARIANT ||--o{ DRINK_RECIPE_ITEM : requires
    BAR ||--o{ INVENTORY_ITEM : stocks
    INVENTORY_ITEM ||--o{ DRINK_RECIPE_ITEM : supplies
    MENU_ITEM_VARIANT o|--o{ CONSUMPTION_EVENT : resolves
    CONSUMPTION_EVENT o|--o{ STOCK_MOVEMENT : contributes
    INVENTORY_ITEM ||--o{ STOCK_MOVEMENT : journals
```

`Orders` carries fulfillment type/table context, claim, actor timestamps, ticket and optimistic version. `OrderDrink` carries ordered and delivered quantities. Guest sessions are separate from staff users; legacy user-based customer ownership also remains supported. Payment is modeled one-to-one with an order; operational queues require a `PAID` record.

Separate records preserve processed Stripe event identities, offline request fingerprints, current staff duty and integration notification claims. Recipe-backed consumption is distinct from financial payment state.

## Production Engineering and Validation

Flyway owns the versioned schema and Hibernate validates it at startup; automatic schema repair is disabled by default. Recent migrations separate estimated from actual readiness, index paid operational windows, add pickup settings/duty, bind offline replay to its request and backfill only missing order versions before enforcing non-null/default-zero.

The local release evidence verifies migrations through V18, including legacy null-version backfill without replacing existing versions. Deployment guidance orders database/backend, gateway and frontend compatibility checks, with staging rehearsal and writer coordination. Quantity-delivery clients must send expected versions; stale offline work requires conflict review.

Vercel routing configuration and Dockerfiles establish deployment compatibility. Render appears in operational documentation, but the current hosted provider/topology, resource tiers, upload persistence and deployment state were not independently inspected. Demo reset scripts are tenant-scoped within the shared schema; they do not prove separate production/demo databases. This case study therefore makes no infrastructure-isolation or uptime guarantee.

| Evidence inspected | Supported conclusion |
| --- | --- |
| Pickup and delivery PostgreSQL tests; retained Surefire reports | Last-slot serialization, pickup-only gating, atomic partial handover, version conflicts and recovery are exercised. |
| Offline authorization/replay and order-operation tests | Author/content-bound replay, canonical ticket/order dependencies and duplicate preparation behavior are covered. |
| Inventory and split-payment integration reports | Recorded passing suites include 29 inventory-engine and 20 split-contribution tests, with the specific invariants described above. |
| 4 November staged-release validation | Relevant backend/gateway/frontend checks, TypeScript, targeted lint and production frontend build passed on isolated local snapshots. Counts overlap across runs and are not summed. |
| Full frontend run recorded in that release | 200 passes and one pre-existing date-dependent scheduling failure; this does not support an “all tests green” claim. Earlier review also records outstanding global lint debt. |
| Pickup workflow and local campaign manifests | A regression workflow exists and retained local campaigns passed; hosted execution/branch protection and production capacity are not established by local artifacts. |

The June performance audit remains historical diagnostic context. Its cold-start hypotheses, bundle sizes and optimization estimates are not treated as current production measurements.

## Repository Structure

The private application repository retains historical NightOrder naming:

```text
LineLess/
├── nightorder/       # React/TypeScript SPA, Vite, local staff queue/cache
├── api-gateway/      # Express API boundary and Socket.IO
├── backend/          # Spring domains, PostgreSQL migrations and tests
├── load-tests/       # k6, staff/realtime simulator, oracles and regression runner
├── scripts/          # Database and operational tooling
└── docs/             # Architecture, feature contracts and release procedures
```

This public repository contains the case study, not the private source or retained operational artifacts.

## Security

Staff login uses BCrypt verification and gateway-issued JWTs. Gateway route/room checks are backed by persisted staff resolution, and the backend independently checks trusted service identity and organization/service-area access. Session versions support staff invalidation; cached identity and periodic socket checks mean passive revocation is not instantaneous.

Stripe/Square webhook signature validation is separate from browser authentication. Copilot receives a bounded aggregate projection rather than raw operational records. Credentials, private customer data and infrastructure addresses are intentionally omitted here.

## Current Status and Roadmap

LineLess is under active development. “Verified” below means supported by the reviewed code and relevant local tests/reports, not certified production reliability.

| Status | Scope |
| --- | --- |
| Implemented and locally verified | Paid-order preparation/claims, versioned quantity handover, pickup capacity/backpressure/recovery, operational snapshots and realtime resync, selected offline replay, recipe/variant inventory journal and explicit stock confirmations. |
| Implemented with partial external validation | Stripe checkout/split reconciliation, optional SMS, Square OAuth/catalog/inbox/catch-up and read-only Manager Copilot. Their implementation/test evidence does not replace live provider, credential and deployment verification. |
| In progress / bounded product coverage | Offline resilience covers selected staff operations; catalog supports additional variants while customer ordering uses the default; inventory/POS automation requires confirmed mappings, recipes and review of unsupported physical events. |
| Planned or not implemented | Clover/Toast payment adapters, shared gateway broadcast/rate-limit infrastructure, full offline-first coverage, independent item/station scheduling and pickup hysteresis are absent from the current implementation. These are possible extensions, not dated commitments. |

Near-term engineering work is to validate external integrations and compatible deployments, resolve the known frontend validation debt, and repeat representative measurements before making production scaling claims. Existing backpressure, manager analytics and offline replay are implemented foundations, rather than blanket roadmap items.

## Why This Repository Exists

Most of LineLess is developed in a private repository because it represents an actively developed product.

This public repository documents system architecture, technical decisions, engineering challenges and product flows without exposing proprietary source code, credentials or private customer information.

## About the Project

LineLess is designed and developed as a full-stack product spanning frontend development, backend services, databases, payments, real-time communication, infrastructure, and product design.

🌐 [lineless.io](https://lineless.io)

## Author

**Jordan François-Slama**

Full-Stack Software Engineer

[LinkedIn](https://www.linkedin.com/in/jordan-francoisslama/) · [GitHub](https://github.com/JnFrs) · [LineLess](https://lineless.io)
