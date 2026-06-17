# Best Step ERP SaaS - Mermaid Diagrams

This page collects GitHub-ready Mermaid diagrams for the Best Step ERP SaaS system design portfolio.

## High-Level Architecture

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

## Request, Auth, And RBAC Flow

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

## Multi-Tenant Data Ownership

```mermaid
erDiagram
  ORGANIZATION ||--o{ USER : has
  ORGANIZATION ||--o{ ROLE : owns
  ORGANIZATION ||--o{ REFRESH_TOKEN : owns
  ORGANIZATION ||--o{ CATEGORY : owns
  ORGANIZATION ||--o{ PRODUCT : owns
  ORGANIZATION ||--o{ WAREHOUSE : owns
  ORGANIZATION ||--o{ ORDER : owns
  ORGANIZATION ||--o{ SHIPMENT : owns
  ORGANIZATION ||--o{ NOTIFICATION : owns
  ORGANIZATION ||--o{ AUDIT_LOG : owns
```

## Auth And RBAC Data Model

```mermaid
erDiagram
  ORGANIZATION ||--o{ USER : has
  ORGANIZATION ||--o{ ROLE : owns
  USER ||--o{ USER_ROLE : assigned
  ROLE ||--o{ USER_ROLE : assigned_to
  ROLE ||--o{ ROLE_PERMISSION : grants
  PERMISSION ||--o{ ROLE_PERMISSION : included_in
  USER ||--o{ REFRESH_TOKEN : has
  ORGANIZATION ||--o{ REFRESH_TOKEN : scopes
```

## Product, Warehouse, And Inventory Model

```mermaid
erDiagram
  ORGANIZATION ||--o{ CATEGORY : owns
  CATEGORY ||--o{ PRODUCT : groups
  ORGANIZATION ||--o{ PRODUCT : owns
  ORGANIZATION ||--o{ WAREHOUSE : owns
  PRODUCT ||--o{ INVENTORY : stocked_as
  WAREHOUSE ||--o{ WAREHOUSE_BIN : contains
  WAREHOUSE_BIN ||--o{ INVENTORY : stores
  PRODUCT ||--o{ STOCK_MOVEMENT : changes
  WAREHOUSE ||--o{ STOCK_MOVEMENT : records
```

## Orders And Shipments Model

```mermaid
erDiagram
  ORGANIZATION ||--o{ ORDER : owns
  ORDER ||--o{ ORDER_ITEM : contains
  PRODUCT ||--o{ ORDER_ITEM : ordered
  ORDER ||--o{ SHIPMENT : fulfilled_by
  ORGANIZATION ||--o{ SHIPMENT : owns
  SHIPMENT ||--o{ TRACKING_HISTORY : records
```

## Order Reservation Workflow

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

## Warehouse Transfer Workflow

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant API as Inventory API
  participant Service as Inventory Service
  participant DB as PostgreSQL

  User->>API: Request warehouse transfer
  API->>Service: Validate inventory.write permission
  Service->>DB: Start transaction
  Service->>DB: Check source bin quantity
  Service->>DB: Decrease source inventory
  Service->>DB: Increase destination inventory
  Service->>DB: Create negative TRANSFER movement
  Service->>DB: Create positive TRANSFER movement
  Service->>DB: Commit transaction
  API-->>User: Transfer result
```

## Refresh Token Rotation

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

## Background Job Flow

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

## Deployment Shape

```mermaid
flowchart LR
  User[User Browser] --> Vercel[Vercel<br/>Next.js Frontend]
  Vercel --> API[Backend API Host<br/>Render / Railway / DigitalOcean]
  API --> Postgres[(Supabase PostgreSQL)]
  API --> Redis[(Managed Redis)]
  API --> Worker[Worker Process]
  Worker --> Redis
  Worker --> Postgres
```
