# Best Step ERP SaaS - System Design

## 1. Executive Summary

Best Step is a multi-tenant logistics ERP SaaS platform focused on daily warehouse and fulfillment operations. It supports inventory control, product catalog management, warehouse bins, order reservation, shipment tracking, analytics, notifications, and audit logs.

The architecture uses a Next.js frontend, an Express TypeScript API, Prisma, PostgreSQL hosted on Supabase, Redis, and BullMQ. The backend owns authentication, authorization, business rules, tenant isolation, transactions, and API contracts.

## 2. Goals And Non-Goals

### Goals

- Provide a multi-tenant ERP foundation where every customer business is isolated by organization.
- Support operational workflows for products, warehouses, inventory, orders, shipments, analytics, notifications, and audit logs.
- Keep backend services as the source of truth for RBAC and tenant isolation.
- Use Prisma migrations and schema as the application database source of truth.
- Provide API documentation through Swagger/OpenAPI.
- Support background jobs for slow or retryable operational tasks.

### Non-Goals For Initial V1

- Native mobile applications
- Complex accounting ledger
- Advanced procurement workflows
- Marketplace integrations
- AI inventory prediction
- Invoice PDF generation
- Barcode scanning

## 3. High-Level Architecture

```mermaid
flowchart LR
  User[ERP User] --> Browser[Browser]
  Browser --> Frontend[Next.js App Router<br/>TypeScript + Tailwind + ShadCN UI + Recharts]
  Frontend --> API[Express API<br/>TypeScript + Swagger]
  API --> Auth[Auth Middleware<br/>JWT Validation]
  Auth --> RBAC[RBAC Middleware<br/>Permission Checks]
  RBAC --> Controllers[Thin Controllers]
  Controllers --> Services[Domain Services]
  Services --> Prisma[Prisma ORM]
  Prisma --> Postgres[(Supabase PostgreSQL)]
  Services --> Queue[BullMQ Queues]
  Queue --> Redis[(Redis)]
  Queue --> Workers[Worker Process]
  Workers --> Postgres
  Workers --> Notifications[Notification Records]
```

### Main Design Principle

The frontend helps users navigate workflows, but the backend enforces all business rules. Tenant isolation, RBAC, inventory reservation, stock transfers, refresh-token lifecycle, and audit-sensitive behavior all live in backend services and middleware.

## 4. System Components

### Frontend

The frontend is a Next.js App Router application written in TypeScript. It uses Tailwind CSS, ShadCN-compatible UI components, and Recharts for dashboard visualizations.

The app has two experiences:

- **Public/pre-auth pages:** landing, pricing, login, and registration.
- **Logged-in ERP workspace:** dashboard, products, inventory, warehouses, orders, shipments, analytics, notifications, audit logs, and settings.

Logged-in screens are designed for repeated operational use: dense layouts, tables, filters, forms, status badges, timelines, side navigation, KPI cards, and charts.

### Backend API

The backend is an Express TypeScript API organized by module:

- `controllers`: request/response handling
- `services`: business logic and Prisma access
- `routes`: route registration and middleware composition
- `middlewares`: auth, RBAC, validation, logging, errors, request context, rate limiting
- `validators`: request body, query, and param schemas
- `jobs`: BullMQ queues and processors
- `prisma`: Prisma client setup
- `utils`: response helpers, logger, pagination, OpenAPI, app errors

Controllers stay thin. Services own domain rules and database transactions.

### Database

PostgreSQL is hosted through Supabase. Prisma defines the application schema and migrations. Supabase is not used as a replacement for the Express API, custom JWT auth, refresh-token lifecycle, or backend RBAC.

### Background Jobs

Redis and BullMQ provide background-job infrastructure. Current planned and implemented job categories include refresh-token cleanup, low-stock notifications, shipment notifications, email/report jobs, and other retryable operational work.

## 5. Request And Auth Flow

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant FE as Next.js Frontend
  participant API as Express API
  participant Auth as Auth Middleware
  participant RBAC as RBAC Middleware
  participant Service as Domain Service
  participant DB as PostgreSQL

  User->>FE: Performs ERP action
  FE->>API: Sends request with Bearer access token
  API->>Auth: Validate JWT and token payload
  Auth->>DB: Load user roles and permissions
  Auth->>RBAC: Attach userId, organizationId, roles, permissions
  RBAC->>Service: Check required permission
  Service->>DB: Query using organizationId scope
  DB-->>Service: Return tenant-scoped data
  Service-->>API: Return domain result
  API-->>FE: JSON response
  FE-->>User: Update interface
```

The access token contains the subject user and organization. The backend verifies the token, loads roles and permissions, and attaches `request.user`. Permission middleware then protects module routes.

## 6. Tenancy Model

`organizations` is the root tenant entity. Tenant-owned tables include `organizationId` either directly or through related records. Backend services scope tenant-owned queries using the authenticated organization context.

Core tenancy rules:

- Never trust `organizationId` from request bodies when it can be derived from auth context.
- Products, warehouses, orders, shipments, notifications, and audit logs are tenant scoped.
- RBAC roles are organization-specific.
- Service queries must include tenant filters.
- Audit logs and notifications are also tenant-owned data.

## 7. Core Domain Workflows

### Inventory Stock In And Stock Out

Stock changes update inventory quantities and create stock movement history. Stock-out rejects insufficient stock. Low-stock thresholds can create notification records when crossed.

### Warehouse Transfer

Warehouse transfers are transactional. A transfer creates two `TRANSFER` movement rows with the same reference:

- Negative quantity at the source warehouse
- Positive quantity at the destination warehouse

This preserves an auditable movement history while keeping inventory quantities accurate.

### Order Reservation

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant API as Orders API
  participant Service as Order Service
  participant DB as PostgreSQL
  participant Audit as Audit Log

  User->>API: Create order with items
  API->>Service: Validate tenant and permission
  Service->>DB: Start transaction
  Service->>DB: Check product and inventory availability
  Service->>DB: Create order and order items
  Service->>DB: Reserve inventory and write movements
  Service->>Audit: Record order action
  Service->>DB: Commit transaction
  API-->>User: Created order response
```

Order creation reserves inventory in a transaction and records reservation movements. Order cancellation releases reserved inventory in a transaction.

### Shipment Tracking

Shipments connect to tenant-owned orders. Shipment updates append tracking-history rows and can create notification records.

## 8. API Design

The API uses `/api/v1` as the base path. Major groups are:

- `/auth`
- `/products` and `/categories`
- `/warehouses`, `/warehouse-transfers`, `/inventory`, `/stock-movements`
- `/orders`
- `/shipments`
- `/analytics`
- `/notifications`
- `/audit-logs`
- `/docs` and `/openapi.json`

Successful responses use a `{ data }` JSON wrapper. Errors use a centralized shape:

```json
{
  "error": {
    "code": "PERMISSION_DENIED",
    "message": "You do not have permission to perform this action",
    "details": {},
    "requestId": "request-id"
  }
}
```

## 9. Security Design

Security controls include:

- Password hashes only, never plaintext passwords
- Short-lived JWT access tokens
- Longer-lived refresh tokens stored server-side as hashes
- Refresh-token rotation on each refresh
- Refresh-token family tracking and reuse detection
- Logout current session and logout all devices
- Backend permission checks for protected operations
- Tenant-scoped queries
- Configurable rate limits for auth and abuse-prone routes
- Structured logs that avoid secrets
- Centralized error handling with user-safe responses

## 10. Logging, Auditability, And Observability

The backend includes request context and structured logging middleware. Logs include request IDs, user IDs, organization IDs where available, status codes, route context, and latency. Sensitive values such as passwords, JWTs, refresh tokens, API keys, and cookies must not be logged.

Audit logs capture tenant-scoped user actions and entity changes. They are separate from application logs because audit data is a product feature, while logs are operational telemetry.

## 11. Background Job Flow

```mermaid
flowchart TD
  API[Express API] --> Event[Business Event<br/>low stock, shipment update, cleanup request]
  Event --> Queue[BullMQ Queue]
  Queue --> Redis[(Redis)]
  Redis --> Worker[Worker Processor]
  Worker --> Logic[Notification / Cleanup / Report Logic]
  Logic --> DB[(PostgreSQL)]
  Logic --> Audit[Audit or Notification Record]
```

Jobs are used for work that should not block a user request or may need retry behavior. Processors should be idempotent where practical.

## 12. Deployment Shape

```mermaid
flowchart LR
  Vercel[Vercel<br/>Frontend] --> APIHost[Render / Railway / DigitalOcean<br/>Backend API]
  APIHost --> Postgres[(Supabase PostgreSQL)]
  APIHost --> Redis[(Managed Redis)]
  APIHost --> Worker[Worker Process]
  Worker --> Redis
  Worker --> Postgres
```

Production deployment is planned separately. The documented target shape separates frontend hosting, API hosting, managed PostgreSQL, managed Redis, and worker processes.

## 13. Scaling Strategy

Initial scaling priorities:

- Keep the API stateless so multiple backend instances can run behind a load balancer.
- Use Redis for distributed rate-limit counters and BullMQ queues.
- Add indexes for tenant scope, common filters, foreign keys, SKU, statuses, and dates.
- Use pagination for list endpoints.
- Use background jobs for slow notification, report, email, and cleanup work.
- Keep dashboard analytics optimized for bounded operational summaries.

## 14. Key Tradeoffs

| Decision | Benefit | Tradeoff |
| --- | --- | --- |
| Custom Express API over direct Supabase client access | Strong backend RBAC, service-layer business rules, clear API contracts | More backend code to maintain |
| Prisma as schema source of truth | Typed access, migrations, clear model ownership | Some complex SQL optimization may require careful Prisma design |
| JWT access tokens plus hashed refresh tokens | Stateless access checks and controlled session lifecycle | Refresh rotation and reuse detection add complexity |
| Organization-based tenancy in shared tables | Simpler SaaS operations and easier cross-tenant deployment | Every query must be carefully tenant-scoped |
| BullMQ for jobs | Reliable retryable background work | Requires Redis and worker operations |

## 15. Roadmap

Planned future work includes:

- Docker Compose for frontend, backend, Redis, and worker processes
- CI checks for lint, build, and tests
- Production deployment and monitoring
- Live notification updates
- CSV/Excel exports
- Email notifications
- Portfolio screenshots and live demo link
- Optional future modules such as barcode scanning, invoice PDF generation, procurement, accounting, and AI inventory prediction
