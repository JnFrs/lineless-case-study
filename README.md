# LineLess

> **A real-time mobile ordering and fulfillment platform for high-volume venues.**

🌐 **Website:** [lineless.io](https://lineless.io)  
🧪 **Demo:** TODO: add demo URL if you want it public

LineLess enables customers to browse a venue's menu, order and pay directly from their phones, while staff manage incoming orders through a real-time fulfillment workflow and managers monitor operations through a dedicated dashboard.

> **Note:** The production source code is maintained privately.  
> This repository is a technical case study documenting the architecture, product flows, and engineering decisions behind LineLess.

---

## Overview

In busy bars, clubs, event venues, cinemas, and other high-volume environments, customers often have to queue before they can place an order.

LineLess moves that interaction to the customer's phone.

Instead of waiting in line, customers can:

1. Open the venue's ordering experience
2. Browse available products
3. Build their order
4. Pay online
5. Follow the order status
6. Collect it once it is ready

At the same time, staff receive incoming orders through a dedicated fulfillment interface and managers have access to operational tools for products, stock, orders, and analytics.

---

## Platform

LineLess is built around three main experiences.

### Customer Application

The customer-facing application allows users to:

- Browse a venue's menu
- View product information and availability
- Add and remove items from their cart
- Place an order from their phone
- Pay online
- Track order progress
- Receive confirmation when the order is ready
- Access their active orders

TODO: Add anything important currently supported that is missing here.

---

### Staff Application

The staff interface is designed around fulfillment speed.

Staff members can:

- Receive incoming orders
- View the active preparation queue
- Start preparing an order
- Update order status in real time
- Mark orders as ready
- Complete order fulfillment
- Coordinate multiple simultaneous orders

The objective is to provide staff with a focused operational interface rather than reproducing the customer experience.

---

### Manager Dashboard

Managers can use the administration interface to:

- Monitor current orders
- Manage menu items
- Manage product availability
- Track stock
- Review operational information
- Access analytics
- Configure venue-specific information

TODO: Adjust this list to exactly match the current production capabilities.

---

## Tech Stack

### Frontend

- React
- TypeScript
- TODO: Vite / CRA — keep the correct one
- TODO: add other meaningful frontend technologies

### Backend

- Java
- Spring Boot
- Node.js
- Express

### Database

- PostgreSQL

### Real-Time Communication

- Socket.IO
- WebSockets

### Payments

- Stripe

### Infrastructure & Deployment

- Vercel
- TODO: backend hosting provider
- GitHub
- Separate production and demonstration environments

### Other

- REST APIs
- TODO: add authentication technology if relevant
- TODO: add monitoring / analytics tools if relevant

---

## Architecture

LineLess separates frontend applications, gateway responsibilities, business logic, persistence, payments, and real-time communication.

```mermaid
flowchart TD

    C[Customer App<br/>React + TypeScript]
    S[Staff App<br/>React + TypeScript]
    M[Manager Dashboard<br/>React + TypeScript]

    G[API Gateway<br/>Node.js + Express + Socket.IO]

    B[Backend API<br/>Java + Spring Boot]

    DB[(PostgreSQL)]

    STRIPE[Stripe]

    C --> G
    S --> G
    M --> G

    G --> B
    B --> DB

    C --> STRIPE
    STRIPE --> G

    G -. Real-time events .-> C
    G -. Real-time events .-> S
    G -. Real-time events .-> M
```

### Main Responsibilities

**React applications**

Handle the user experience for customers, staff, and managers.

**API Gateway**

Acts as an intermediary between clients and backend services and supports real-time communication through Socket.IO.

**Spring Boot Backend**

Contains the core business logic and manages entities such as venues, users, products, orders, and stock.

**PostgreSQL**

Stores persistent application and operational data.

**Stripe**

Handles the payment workflow.

TODO: Adjust this description if the actual production architecture differs.

---

## Order Lifecycle

A core part of LineLess is the order state machine.

A typical order follows the following lifecycle:

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PREPARING
    PREPARING --> READY
    READY --> DELIVERED
    DELIVERED --> [*]
```

Each transition needs to remain synchronized across the customer interface, staff interface, backend, and database.

For example:

```text
Customer places order
        ↓
PENDING
        ↓
Staff starts preparation
        ↓
PREPARING
        ↓
Staff completes preparation
        ↓
READY
        ↓
Customer collects order
        ↓
DELIVERED
```

---

## Real-Time Synchronization

A traditional request/response-only application would force clients to constantly refresh or poll the backend for changes.

LineLess instead uses real-time communication so that important state changes can propagate between applications.

For example:

```text
Staff changes order status
        ↓
API / Backend processes transition
        ↓
Real-time event emitted
        ↓
Customer interface updates
```

This is especially important in high-volume environments where delays between the staff interface and customer interface can directly affect the user experience.

---

## Engineering Challenges

### 1. Real-Time Order Synchronization

The same order can be represented simultaneously across several interfaces:

- Customer application
- Staff application
- Manager dashboard
- Backend
- Database

When a staff member changes an order from `PREPARING` to `READY`, that state must propagate reliably to the other parts of the platform.

One of the main engineering challenges is therefore keeping distributed application state synchronized without creating unnecessary network traffic or inconsistent client state.

---

### 2. Reliable Order State Transitions

Order status is business-critical.

Invalid transitions need to be prevented and valid transitions need to remain consistent between the frontend and backend.

For example:

```text
PENDING → PREPARING → READY → DELIVERED
```

The system must avoid situations such as:

```text
READY → PREPARING
DELIVERED → PENDING
```

unless explicitly supported by the business rules.

Centralizing these rules on the backend helps keep clients consistent.

---

### 3. Payment and Order Consistency

Payments and internal order state are separate systems.

A payment may succeed while a network request fails, or an application may receive events more than once.

The system therefore needs to avoid situations such as:

- Successful payment without a corresponding valid order
- Duplicate orders
- Duplicate payment processing
- Order confirmation before payment validation
- Repeated event processing

TODO: Mention Stripe Checkout / PaymentIntent / webhook implementation depending on what LineLess currently uses.

---

### 4. Multi-Role Architecture

LineLess serves several types of users with very different objectives.

A customer wants the simplest possible ordering flow.

A staff member wants speed and operational clarity.

A manager needs control and visibility.

These experiences share the same underlying business entities while exposing very different interfaces and permissions.

This requires keeping common business logic centralized while allowing each frontend experience to remain focused on its specific workflow.

---

### 5. Production and Demo Isolation

LineLess maintains different environments for production usage and demonstrations.

Production:

```text
https://app.lineless.io
```

Demo:

```text
TODO: https://nightorder.vercel.app
```

TODO: Verify the exact URLs you want to expose publicly.

Demo data and production client data must remain separated so that demonstrations and product testing cannot accidentally affect real venues.

This requires careful handling of:

- Environment variables
- Backend configuration
- Databases
- Seed data
- Deployment configuration
- API endpoints

---

### 6. Offline and Unreliable Connectivity

Hospitality venues do not always have perfect network conditions.

A temporary connectivity issue should not automatically make the staff workflow unusable.

LineLess is therefore evolving toward more resilient application behavior using concepts such as:

- Local caching
- IndexedDB
- Offline action queues
- Synchronization after reconnection
- Idempotency
- Last-sync tracking

The challenge is not simply storing data locally, but safely reconciling local actions with the server when connectivity returns.

TODO: Keep this section only if you want to present offline support as current work rather than a completed feature.

---

### 7. Performance

Real-time systems can still feel slow if the underlying request path performs unnecessary work.

An order status update can involve several components:

```text
Frontend
   ↓
API Gateway
   ↓
Backend
   ↓
Database
   ↓
API Gateway
   ↓
Frontend
```

Performance work therefore involves looking beyond raw infrastructure capacity and identifying bottlenecks across the complete request lifecycle.

Areas investigated include:

- Database queries
- Backend endpoints
- Serialization
- Real-time event propagation
- Frontend rendering
- Static bundle size
- Network waterfalls

TODO: Adjust this section based on what you want publicly documented from your performance work.

---

## Data Model

At a simplified level, the platform revolves around several core entities.

```mermaid
erDiagram

    USER ||--o{ ORDER : places
    VENUE ||--o{ PRODUCT : offers
    VENUE ||--o{ ORDER : receives
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : referenced_by

    USER {
        bigint id
        string role
    }

    VENUE {
        bigint id
        string name
    }

    PRODUCT {
        bigint id
        string name
        decimal price
        boolean available
    }

    ORDER {
        bigint id
        string status
        datetime createdAt
    }

    ORDER_ITEM {
        bigint id
        int quantity
    }
```

> This diagram intentionally represents a simplified version of the production model.

TODO: Modify entity names if your actual model still uses `Bar`, `Drink`, `OrderDrink`, etc., or keep this abstraction if you prefer not to expose implementation details.

---

## Example Order Flow

A simplified successful transaction looks like this:

```mermaid
sequenceDiagram

    participant C as Customer
    participant F as Frontend
    participant G as API Gateway
    participant B as Spring Boot Backend
    participant D as PostgreSQL
    participant P as Stripe
    participant S as Staff App

    C->>F: Submit order
    F->>P: Start payment
    P-->>F: Payment confirmed

    F->>G: Create order
    G->>B: Forward request
    B->>D: Persist order
    D-->>B: Order saved
    B-->>G: Order created

    G-->>S: Emit new order event
    G-->>F: Order confirmed

    S->>G: Update status
    G->>B: Persist status
    B->>D: Update order

    G-->>F: Emit status update
```

TODO: Change the payment sequence if your actual Stripe integration works differently.

---

## Repository Structure

The production codebase is organized into separate responsibilities.

A simplified representation looks like:

```text
LineLess/
│
├── frontend/
│   └── React / TypeScript application
│
├── api-gateway/
│   └── Node.js / Express / Socket.IO
│
├── backend/
│   └── Spring Boot application
│
├── scripts/
│   └── Database and operational scripts
│
└── docs/
    └── Technical documentation
```

TODO: Your frontend folder is currently named `nightorder/`. Decide whether you want the case study to show the real folder name or use the cleaner conceptual name `frontend/`.

---

## Screenshots

TODO: Add screenshots here.

### Customer Experience

![Customer menu](docs/screenshots/customer-menu.png)

### Ordering Flow

![Customer order](docs/screenshots/customer-order.png)

### Staff Fulfillment

![Staff dashboard](docs/screenshots/staff-dashboard.png)

### Manager Dashboard

![Manager dashboard](docs/screenshots/manager-dashboard.png)

> Screens shown here may use demonstration data rather than production venue data.

---

## Environments

LineLess uses separate environments for different purposes.

| Environment | Purpose |
|---|---|
| Production | Real venue/client usage |
| Demo | Sales demonstrations and product presentations |
| Local | Development and testing |

Environment-specific configuration is used to isolate:

- API endpoints
- Databases
- credentials
- Stripe configuration
- seed data
- deployment behavior

---

## Security

The public repository intentionally does **not** contain:

- Production source code
- API keys
- Environment files
- Database credentials
- Stripe secrets
- Production customer data
- Internal infrastructure credentials

Sensitive application configuration remains in private infrastructure and environment-specific secret management.

---

## Development Principles

Some of the principles guiding the development of LineLess include:

**Reliability over optimistic assumptions**

Important business operations should remain correct even when requests are retried or connectivity becomes unreliable.

**Backend-enforced business rules**

Critical rules such as order state transitions should not depend solely on frontend behavior.

**Clear separation of responsibilities**

Frontend presentation, gateway communication, backend business logic, persistence, and external integrations are kept conceptually separated.

**Production and demo isolation**

Demonstrations should never compromise real customer data.

**Operational usability**

Interfaces used by staff need to remain fast and understandable during high-volume periods.

---

## Current Status

LineLess is under active development.

Current engineering priorities include:

- Improving real-time performance
- Increasing resilience to unreliable connectivity
- Strengthening offline synchronization
- Improving stock consistency
- Expanding manager tooling
- Improving operational analytics
- Preparing the architecture for additional production venues

TODO: Keep only priorities you are comfortable publishing.

---

## Roadmap

Potential areas of continued development include:

- Offline-first staff workflows
- Stronger idempotency guarantees
- Improved synchronization conflict handling
- Notification improvements
- Advanced venue analytics
- Inventory automation
- Performance optimization
- Additional integrations

This roadmap reflects engineering direction and may evolve as the product develops.

---

## Why This Repository Exists

Most of LineLess is developed in a private repository because it represents an actively developed product.

This public repository exists to document:

- System architecture
- Technical decisions
- Engineering challenges
- Product flows
- Technologies used
- Lessons learned while building the platform

The goal is to provide technical visibility into the project without exposing production credentials, private customer information, or proprietary application code.

---

## About the Project

LineLess is designed and developed as a full-stack product spanning frontend development, backend services, databases, payments, real-time communication, infrastructure, and product design.

🌐 [lineless.io](https://lineless.io)

---

## Author

**Jordan François-Slama**

Full-Stack Software Engineer

[LinkedIn](https://www.linkedin.com/in/jordan-francoisslama/) · [GitHub](https://github.com/JnFrs) · [LineLess](https://lineless.io)
