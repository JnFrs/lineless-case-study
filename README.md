# LineLess

> A real-time mobile ordering and fulfillment platform for high-volume venues.

🌐 **Live:** [lineless.io](https://lineless.io)

LineLess allows customers to browse a venue's menu, order and pay directly from their phones, while staff manage fulfillment through a real-time order queue and managers monitor operations through a dedicated dashboard.

> The production source code is private.  
> This repository documents the architecture, engineering decisions and product flows behind LineLess.

---

## Platform

LineLess consists of three main experiences:

### Customer
- Browse venue menus
- Build and manage a cart
- Pay online
- Track order status in real time
- Receive confirmation when an order is ready

### Staff
- Receive incoming orders
- Manage the preparation queue
- Update fulfillment status
- Coordinate high-volume order processing

### Manager
- Monitor venue operations
- Manage menu items and availability
- Track orders and stock
- Access operational analytics

---

## Tech Stack

**Frontend**
- React
- TypeScript

**Backend**
- Java
- Spring Boot
- Node.js
- Express

**Database**
- PostgreSQL

**Real-time**
- Socket.IO
- WebSockets

**Payments**
- Stripe

**Deployment**
- Vercel
- Production and demo environments

---

## Architecture

```text
                    ┌──────────────────────┐
                    │     Customer App     │
                    │  React + TypeScript  │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │     API Gateway      │
                    │ Node.js + Express    │
                    │      Socket.IO       │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │  Spring Boot Backend │
                    │   Business Logic     │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      PostgreSQL      │
                    └──────────────────────┘

              ┌────────────────────────────┐
              │         Staff App          │
              │   Real-time fulfillment    │
              └────────────┬───────────────┘
                           │
                      WebSockets
                           │
                           ▼

Stripe ──────────────► Payment workflow

Manager Dashboard ──► Orders · Stock · Analytics
