# API Design

## Overview

Best Step exposes a versioned REST API under `/api/v1`. The backend is an Express TypeScript service with route modules, validators, middleware, thin controllers, and service-layer business logic.

Swagger UI is served from `/api/v1/docs`, and the OpenAPI JSON document is available at `/api/v1/openapi.json`.

## API Conventions

### Success Responses

Successful responses use a `data` wrapper:

```json
{
  "data": {
    "id": "resource-id"
  }
}
```

Creation responses use HTTP `201`. Standard successful reads and updates use HTTP `200`.

### Error Responses

Errors are centralized through application error middleware:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": {},
    "requestId": "request-id"
  }
}
```

The not-found handler returns:

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Route not found",
    "path": "/api/v1/example",
    "requestId": "request-id"
  }
}
```

### Middleware Order

The API applies:

- `helmet`
- CORS with configured origin and credentials
- request context
- request logging
- JSON body parsing
- cookie parsing
- route handlers
- not-found handler
- centralized error handler

## Auth Flow

Protected routes require a Bearer access token.

```mermaid
sequenceDiagram
  autonumber
  participant Client
  participant API
  participant Auth as Auth Middleware
  participant RBAC as RBAC Middleware
  participant Service

  Client->>API: Request with Authorization Bearer token
  API->>Auth: Verify access token
  Auth->>Auth: Load user roles and permissions
  Auth->>RBAC: Attach request.user
  RBAC->>RBAC: Check required permission
  RBAC->>Service: Continue
  Service-->>Client: Return data
```

`request.user` contains:

- `userId`
- `organizationId`
- roles
- permissions

## Endpoint Groups

### Health And Docs

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Service health check |
| GET | `/docs` | Swagger UI |
| GET | `/openapi.json` | OpenAPI JSON |

### Auth

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/auth/register` | Create organization owner |
| POST | `/auth/login` | Authenticate user |
| POST | `/auth/refresh` | Rotate refresh token and issue a new access token |
| POST | `/auth/logout` | Revoke refresh token |
| POST | `/auth/logout-all` | Revoke all refresh tokens for authenticated user |
| GET | `/auth/me` | Return authenticated user, organization, roles, and permissions |

Auth endpoints have configurable rate limits for register, login, and refresh.

### Products And Categories

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/products` | List tenant-scoped products with search, filters, and page pagination |
| POST | `/products` | Create tenant-scoped product |
| GET | `/products/:id` | Get product detail with category, stock, value, and location summary |
| PATCH | `/products/:id` | Update tenant-scoped product |
| DELETE | `/products/:id` | Archive product by setting `status=ARCHIVED` |
| GET | `/categories` | List tenant-scoped categories |
| POST | `/categories` | Create tenant-scoped category |

### Warehouses And Inventory

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/warehouses` | List tenant-scoped warehouses |
| POST | `/warehouses` | Create warehouse |
| GET | `/warehouses/:id` | Get warehouse details |
| POST | `/warehouses/:id/bins` | Create warehouse bin |
| POST | `/warehouse-transfers` | Transfer stock between tenant-owned bins |
| GET | `/inventory` | List inventory by product, warehouse, bin, search, and low-stock state |
| POST | `/inventory/stock-in` | Add stock and record a stock movement |
| POST | `/inventory/stock-out` | Remove stock and record a stock movement |
| GET | `/stock-movements` | List stock movement history |

`/warehouse-transfers` requires `inventory.write` and runs as a transaction.

### Orders

| Method | Path | Permission | Purpose |
| --- | --- | --- | --- |
| GET | `/orders` | `orders.read` | List tenant-scoped orders |
| POST | `/orders` | `orders.write` | Create order and reserve inventory |
| GET | `/orders/:id` | `orders.read` | Get order details with items and shipments |
| PATCH | `/orders/:id/status` | `orders.write` | Update order status through allowed transitions |
| POST | `/orders/:id/cancel` | `orders.write` | Cancel order and release reserved inventory |

### Shipments

| Method | Path | Permission | Purpose |
| --- | --- | --- | --- |
| GET | `/shipments` | `shipments.read` | List tenant-scoped shipments |
| POST | `/shipments` | `shipments.write` | Create shipment for a tenant order |
| GET | `/shipments/:id` | `shipments.read` | Get shipment detail with order summary and timeline |
| PATCH | `/shipments/:id/assign` | `shipments.write` | Assign carrier and tracking number |
| PATCH | `/shipments/:id/status` | `shipments.write` | Update shipment status and append history |
| POST | `/shipments/:id/tracking-events` | `shipments.write` | Append tracking event and create notification |

### Analytics, Notifications, And Audit

| Method | Path | Permission | Purpose |
| --- | --- | --- | --- |
| GET | `/analytics/dashboard` | `analytics.read` | KPI summary, order counts, shipment counts, movement summaries |
| GET | `/notifications` | `notifications.read` | List tenant-scoped notifications |
| PATCH | `/notifications/:id/read` | `notifications.write` | Mark notification as read |
| GET | `/audit-logs` | `audit.read` | List tenant-scoped audit events |

## Validation

Request params, query strings, and bodies are validated before controller logic. This keeps controllers thin and prevents invalid inputs from reaching service logic.

Validation applies to:

- IDs and route params
- pagination fields
- filters and search
- enum-like status fields
- create and update request bodies
- auth credentials and refresh/logout payloads

## Pagination And Filtering

List endpoints use pagination and deterministic ordering. Current route docs include page-style pagination for products, warehouses, inventory, stock movements, orders, shipments, notifications, and audit logs.

High-volume or frequently changing future endpoints should prefer cursor pagination, especially:

- orders
- inventory movements
- audit logs
- notifications
- activity feeds

## Rate Limiting

Auth routes have configurable limits:

- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/refresh`

Rate-limit errors return HTTP `429` with an error code and retry details.

Future production hardening should apply stricter tenant-aware or user-aware limits to exports, invite acceptance, webhooks, bulk mutations, and other abuse-prone routes.

## API Design Tradeoffs

| Choice | Reason |
| --- | --- |
| REST API | Clear module boundaries and easy Swagger documentation |
| Versioned `/api/v1` path | Enables future API evolution |
| Thin controllers | Keeps business rules testable in services |
| Backend RBAC middleware | Prevents frontend-only authorization mistakes |
| Centralized errors | Consistent client behavior and safer error messages |
| Service-layer transactions | Protects inventory and order consistency |
