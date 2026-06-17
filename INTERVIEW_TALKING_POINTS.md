# Interview Talking Points

## One-Minute Project Pitch

Best Step is a multi-tenant logistics ERP SaaS for warehouse and fulfillment teams. It manages products, warehouses, bins, inventory movements, order reservations, shipments, analytics, notifications, and audit logs. The stack is Next.js, Express, TypeScript, Prisma, PostgreSQL on Supabase, Redis, and BullMQ. The design emphasizes tenant isolation, backend RBAC, transactional inventory workflows, refresh-token rotation, API documentation, and operational readiness.

## System Design Highlights

- Multi-tenancy starts at the database model with `organizations` as the root tenant.
- The backend derives `organizationId` from authenticated context and scopes tenant-owned queries.
- RBAC is permission-based and enforced in Express middleware.
- Inventory reservation, stock transfer, order cancellation, and token rotation are transaction boundaries.
- Supabase is used as managed PostgreSQL, not as a replacement for the backend API or custom auth.
- Redis and BullMQ support background work such as refresh-token cleanup and notifications.
- Swagger/OpenAPI documents the API surface.
- The frontend is an ERP workspace, not just a marketing site.

## Architecture Questions And Answers

### Why not access Supabase directly from the frontend?

Direct client-side table access would make ERP authorization and business-rule enforcement harder to centralize. Best Step uses Supabase as managed PostgreSQL infrastructure while keeping tenant isolation, RBAC, inventory transactions, refresh-token lifecycle, and audit behavior in the Express service layer.

### Why use organization-based shared-table tenancy?

Shared-table tenancy is operationally simple for an MVP SaaS. It avoids creating a database per customer while still allowing tenant isolation through `organizationId`, indexes, service-layer filters, and backend auth context. The tradeoff is that every query must be carefully scoped.

### How do you prevent cross-tenant data access?

The backend validates the access token, loads the user and permissions, attaches `organizationId` to the request context, and services query tenant-owned tables using that organization. The API does not trust `organizationId` from request bodies when it can be derived from the token.

### Why use permissions instead of only role names?

Permissions make authorization more flexible. Roles can differ by organization, but routes can depend on stable permission keys such as `orders.read`, `orders.write`, or `inventory.write`. This makes role design easier to evolve without changing every protected route.

### Why use refresh-token rotation?

Refresh-token rotation limits the damage of a stolen refresh token. Every successful refresh invalidates the previous token and stores a replacement. If an old token is reused, the system can treat it as suspicious and revoke the token family.

### Why use BullMQ and Redis?

Some ERP tasks should not block user requests: cleanup jobs, notifications, email, report generation, and shipment update processing. BullMQ provides retryable background jobs, while Redis stores queue state and can support distributed rate limiting later.

## Data And Transaction Questions

### How does inventory transfer work?

A warehouse transfer is a transaction. The service subtracts stock from the source location, adds stock to the destination location, and writes two stock movement records with the same reference: a negative source movement and a positive destination movement.

### How does order reservation work?

Order creation validates requested products and available stock, creates the order and order items, reserves inventory, and records stock movements in a transaction. If any part fails, the transaction rolls back.

### Why keep stock movements separate from inventory quantity?

`Inventory` stores current quantity for fast operational reads. `StockMovement` stores the historical ledger of changes. This supports both efficient screens and auditability.

### What indexes matter most?

Important indexes include `organizationId`, product SKU, foreign keys, order status, shipment status, movement type, and `createdAt`. These support tenant filtering, list screens, detail lookups, status filters, movement history, and dashboards.

## API And Backend Questions

### Why keep controllers thin?

Thin controllers keep HTTP concerns separate from business logic. Services are easier to unit test and can own transactions, tenant scoping, and domain rules without brittle HTTP setup.

### What does the API response shape look like?

Successful responses use `{ data }`. Errors use a centralized `{ error: { code, message, details, requestId } }` shape. This makes frontend handling and support tracing more consistent.

### How are validation errors handled?

Request params, query strings, and bodies are validated before controller logic. Invalid requests are rejected early with centralized error responses.

### How is pagination handled?

Current list routes use page-style pagination. For high-volume or frequently changing data such as audit logs, notifications, orders, and stock movements, cursor pagination is preferred as the system grows.

## Frontend Questions

### What makes the frontend ERP-specific?

The logged-in UI prioritizes operational patterns: side navigation, KPI cards, tables, filters, forms, status badges, timelines, detail screens, and dashboard charts. It is designed for repeated daily work rather than a marketing-first experience.

### Does the frontend enforce RBAC?

The frontend can hide unavailable actions for user experience, but backend RBAC is the source of truth. Protected routes require backend permission checks.

## Scaling And Reliability Questions

### How would the system scale?

The API is designed to be stateless, so multiple backend instances can run behind a load balancer. PostgreSQL stores durable data, Redis supports queues and distributed counters, and workers can scale independently for background jobs.

### What would you monitor in production?

Key signals include API error rate, latency, auth failures, rate-limit events, token reuse detection, job failures, queue depth, database performance, Redis availability, and health check status.

### What are the most important production hardening steps?

Add CI/CD, production hosting, managed backups, monitoring, alerting, Supabase advisor review, Redis queue dashboards, deployment rollback steps, and a documented incident response path.

## Tradeoff Summary

| Decision | Why It Works | Tradeoff |
| --- | --- | --- |
| Express API over direct Supabase access | Centralizes auth, RBAC, tenancy, and business rules | More backend code |
| Prisma migrations | Clear typed schema ownership | Some advanced query tuning may need care |
| Shared-table tenancy | Simple SaaS deployment model | Tenant filters must be consistent |
| JWT access + rotating refresh tokens | Practical balance of stateless access and controlled sessions | More auth complexity |
| BullMQ jobs | Reliable background work | Requires Redis and worker operations |

## Strong Interview Closing

The most important architectural choice in Best Step is that ERP integrity lives in the backend service layer. The frontend is optimized for operator productivity, but the backend owns tenant isolation, RBAC, transactions, auditability, and token security. That makes the system easier to reason about as it grows from MVP into a production SaaS product.
