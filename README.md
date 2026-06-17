# Best Step ERP SaaS - System Design Portfolio

Best Step is a full-stack logistics ERP SaaS platform for inventory management, warehouse operations, order management, shipment tracking, analytics, notifications, and audit visibility.

This folder is a standalone GitHub showcase packet. It is written for software engineering interviews, portfolio review, and architecture discussions. The content is based on the current Best Step project documentation and implementation.

## Product Summary

Best Step helps small and mid-sized logistics teams manage operational data across warehouses, products, stock movements, customer orders, shipments, and business dashboards. The platform is designed as a multi-tenant SaaS product where each customer business belongs to an organization and tenant-owned data is scoped by `organizationId`.

The current MVP includes:

- Organization-based tenancy
- JWT access tokens and rotating refresh tokens
- Backend RBAC with permission checks
- Product and category management
- Warehouse and bin management
- Inventory quantities and stock movement history
- Order creation, reservation, cancellation, and fulfillment workflows
- Shipment assignment, status updates, and tracking timeline
- Analytics dashboard endpoints and Recharts-powered frontend screens
- Notifications and audit logs
- Redis and BullMQ background-job infrastructure
- Swagger/OpenAPI documentation

## Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js App Router, TypeScript, Tailwind CSS, ShadCN UI, Recharts |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL hosted on Supabase |
| ORM | Prisma |
| Auth | JWT access tokens, hashed refresh tokens, RBAC |
| Jobs | Redis, BullMQ |
| API Docs | Swagger/OpenAPI |
| Local Workflow | npm workspaces, frontend/backend scripts |

Supabase is used as managed PostgreSQL infrastructure. The application does not use Supabase Auth or direct client-side table access; the Express API, Prisma schema, custom JWT lifecycle, and backend RBAC are the application source of truth.

## Architecture At A Glance

```mermaid
flowchart LR
  User[ERP User] --> Browser[Browser]
  Browser --> Frontend[Next.js Frontend]
  Frontend --> API[Express API]
  API --> Auth[JWT Auth + RBAC]
  Auth --> Services[Domain Services]
  Services --> Prisma[Prisma ORM]
  Prisma --> Postgres[(Supabase PostgreSQL)]
  Services --> Queue[BullMQ Queues]
  Queue --> Redis[(Redis)]
  Queue --> Worker[Worker Process]
  Worker --> Postgres
```

## Core Modules

- **Auth and RBAC:** registration, login, refresh rotation, logout, logout-all, current-user profile, roles, permissions, protected route middleware.
- **Products:** tenant-scoped SKU catalog, categories, product status, reorder levels, product detail summaries.
- **Warehouses:** warehouse records, bin locations, warehouse detail views, stock transfer workflow.
- **Inventory:** stock in, stock out, warehouse transfers, movement history, low-stock alerts, valuation summaries.
- **Orders:** order creation, order items, status workflow, inventory reservation, cancellation and release.
- **Shipments:** carrier assignment, tracking number, shipment status flow, tracking history events.
- **Analytics:** dashboard KPIs, order status counts, shipment status counts, inventory and movement summaries.
- **Notifications and Audit Logs:** tenant-scoped operational notifications and user action history.

## Documentation Index

- [System Design](SYSTEM_DESIGN.md)
- [Mermaid Diagrams](DIAGRAMS.md)
- [Data Model](DATA_MODEL.md)
- [API Design](API_DESIGN.md)
- [Security and RBAC](SECURITY_AND_RBAC.md)
- [Deployment and Operations](DEPLOYMENT_AND_OPERATIONS.md)
- [Interview Talking Points](INTERVIEW_TALKING_POINTS.md)

## Why This Project Is Portfolio-Ready

Best Step demonstrates practical SaaS architecture decisions rather than a thin CRUD demo:

- Multi-tenant data isolation is designed into the data model and service layer.
- Inventory mutations are treated as transactional business workflows.
- Auth includes refresh-token rotation and token-family reuse detection.
- Backend authorization is permission-based rather than UI-only.
- Operational concerns such as rate limiting, structured logs, audit logs, background jobs, API docs, and environment configuration are part of the design.
- The frontend is shaped like a real ERP workspace with tables, filters, dashboards, timelines, and detail screens.

## Current MVP Status

The project has frontend and backend workspaces, Prisma schema and migrations, backend services/routes/controllers/validators, tests for critical service and middleware behavior, Swagger/OpenAPI wiring, and logged-in ERP screens that call authenticated API routes.

Future production work includes deployment hardening, CI/CD, production monitoring, backups, screenshots, and live demo hosting.
