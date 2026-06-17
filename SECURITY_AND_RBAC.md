# Security And RBAC

## Security Overview

Best Step treats authentication, authorization, tenant isolation, refresh-token lifecycle, rate limiting, logging, and secret handling as backend responsibilities. The frontend may hide or show UI affordances, but it is not the source of truth for access control.

## Authentication Model

The application uses:

- Short-lived JWT access tokens
- Longer-lived refresh tokens
- Server-side refresh-token records stored as hashes
- Refresh-token rotation on successful refresh
- Logout for current session
- Logout-all-devices for the authenticated user

Access tokens are submitted as Bearer tokens. The backend verifies token signatures and expected payload shape before loading the user, roles, and permissions.

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant Client
  participant API
  participant DB as PostgreSQL

  User->>Client: Login
  Client->>API: Email and password
  API->>DB: Verify user and password hash
  API->>DB: Store hashed refresh token
  API-->>Client: Access token and refresh token
  Client->>API: Refresh request
  API->>DB: Validate refresh token hash
  API->>DB: Rotate token in transaction
  API-->>Client: New access token and refresh token
```

## Refresh Token Lifecycle

Refresh tokens are never stored as plaintext token values. The database stores:

- token hash
- token family ID
- user ID
- organization ID
- replacement token relation
- optional user agent
- optional hashed IP address
- last-used timestamp
- expiry timestamp
- revocation timestamp and reason

Rotation behavior:

1. Client submits refresh token.
2. Backend hashes and looks up the token.
3. Backend rejects expired or revoked tokens.
4. Backend creates a replacement refresh token.
5. Backend invalidates the previous token in the same transaction.
6. Backend returns a new access token and refresh token.

Reuse detection revokes the token family when a previously rotated or revoked token is used again.

## Authorization Model

RBAC is permission-based. Users are assigned roles. Roles are assigned permissions. Protected routes require specific permission keys.

```mermaid
flowchart LR
  User[User] --> UserRole[UserRole]
  UserRole --> Role[Role]
  Role --> RolePermission[RolePermission]
  RolePermission --> Permission[Permission]
  Permission --> Route[Protected Route]
```

The authenticated request context includes:

- `userId`
- `organizationId`
- role names
- permission keys

Route middleware checks required permissions before controller logic runs.

## Tenant Isolation

Tenant isolation is enforced in the backend, not trusted to the frontend.

Rules:

- The authenticated token resolves the active `organizationId`.
- Tenant-owned queries are scoped by `organizationId`.
- Request bodies should not be trusted for tenant ownership.
- Product, warehouse, order, shipment, notification, and audit data are tenant-scoped.
- RBAC roles are unique per organization.

Example:

```mermaid
sequenceDiagram
  autonumber
  participant Client
  participant API
  participant Service
  participant DB

  Client->>API: GET /api/v1/orders
  API->>Service: organizationId from request.user
  Service->>DB: SELECT orders WHERE organizationId = current organization
  DB-->>Service: Only tenant-owned orders
  Service-->>Client: Tenant-scoped result
```

## Rate Limiting

The backend includes configurable rate-limit settings for auth endpoints:

- `AUTH_RATE_LIMIT_WINDOW_MS`
- `AUTH_LOGIN_RATE_LIMIT_MAX_REQUESTS`
- `AUTH_REGISTER_RATE_LIMIT_MAX_REQUESTS`
- `AUTH_REFRESH_RATE_LIMIT_MAX_REQUESTS`

Rate-limit failures return HTTP `429` with a consistent error shape and retry details.

Future production hardening should use Redis-backed distributed counters for multi-instance deployments and apply tenant-aware or user-aware throttling to authenticated routes.

## Secret Handling

Required secret-bearing values are documented as placeholders in environment examples:

- `DATABASE_URL`
- `DIRECT_DATABASE_URL`
- `POOLED_DATABASE_URL`
- `REDIS_URL`
- `JWT_ACCESS_SECRET`
- `JWT_REFRESH_SECRET`

Rules:

- Do not commit real Supabase credentials.
- Do not commit service role keys, database passwords, JWT secrets, refresh token secrets, API keys, or session cookies.
- Keep real values in deployment environment variables or local untracked `.env` files.

## Logging Safety

Structured logging should include operational context:

- request ID
- user ID
- organization ID
- route
- status code
- latency
- job ID where available

Logs must not include:

- passwords
- JWTs
- refresh tokens
- API keys
- session cookies
- payment data
- other secrets

Authorization failures, validation failures, token reuse detection, rate-limit events, and suspicious auth activity should be logged at appropriate levels.

## Error Safety

Error responses are user-safe and centralized. Internal stack traces are not exposed in production responses. The error shape includes an error code, message, optional details, and request ID so the client can display consistent messages and support can trace failures.

## Security Tradeoffs

| Decision | Benefit | Cost |
| --- | --- | --- |
| Custom JWT and RBAC | Full control over ERP permissions and tenant context | More code than managed auth |
| Refresh-token hashes | Token database leak does not expose live tokens directly | Requires hashing and lookup flow |
| Refresh rotation | Limits stolen-token usefulness | Requires family tracking and reuse detection |
| Backend-only RBAC enforcement | Stronger security boundary | UI must stay synchronized with backend permissions |
| Shared tenant tables | Operationally simple SaaS model | Every query must enforce tenant scope |
