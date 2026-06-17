# Data Model

## Overview

Best Step uses PostgreSQL with Prisma as the schema and migration source of truth. The data model is designed around multi-tenant ERP operations: organizations own business data, users belong to organizations, permissions control actions, and operational modules record products, inventory, orders, shipments, notifications, and audit history.

## Tenancy Model

`Organization` is the root tenant model. Tenant-owned records either include `organizationId` directly or are reached through a tenant-owned parent.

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

Rules:

- `organizationId` is derived from authenticated context.
- Tenant-owned service queries must filter by `organizationId`.
- User roles are scoped to an organization.
- Notifications and audit logs are tenant-scoped.

## Auth And RBAC Entities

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

### Key Models

- `User`: email, name, password hash, organization relation.
- `Role`: organization-level role with unique name per organization.
- `Permission`: global permission catalog by unique key.
- `UserRole`: many-to-many assignment between users and roles.
- `RolePermission`: many-to-many assignment between roles and permissions.
- `RefreshToken`: hashed refresh token records with family tracking, expiry, revocation, replacement, user-agent, and hashed IP metadata.

Refresh tokens include indexes for organization, user, family, expiry, revocation, and replacement relationships.

## Product And Inventory Entities

```mermaid
erDiagram
  ORGANIZATION ||--o{ CATEGORY : owns
  CATEGORY ||--o{ PRODUCT : groups
  ORGANIZATION ||--o{ PRODUCT : owns
  PRODUCT ||--o{ INVENTORY : stocked_as
  WAREHOUSE ||--o{ WAREHOUSE_BIN : contains
  WAREHOUSE_BIN ||--o{ INVENTORY : stores
  PRODUCT ||--o{ STOCK_MOVEMENT : changes
  WAREHOUSE ||--o{ STOCK_MOVEMENT : records
```

### Product Catalog

`Product` stores tenant-scoped catalog records:

- `sku`
- `name`
- `description`
- `unit`
- `price`
- `reorderLevel`
- `status`
- optional `categoryId`

Important constraints:

- Product SKU is unique per organization.
- Category name is unique per organization.
- Products are archived with `status=ARCHIVED` rather than physically deleted in normal flows.

### Warehouses And Bins

`Warehouse` stores tenant-owned warehouse locations. `WarehouseBin` stores physical or logical bin locations inside a warehouse.

Important constraints:

- Warehouse code is unique per organization.
- Bin code is unique inside a warehouse.

### Inventory

`Inventory` stores quantity by product and bin. The unique key is `(productId, binId)`, ensuring one quantity row per product-bin pair.

### Stock Movements

`StockMovement` records operational history for:

- `STOCK_IN`
- `STOCK_OUT`
- `RESERVE`
- `RELEASE`
- `TRANSFER`
- `ADJUSTMENT`
- `FULFILLMENT`

Stock movements are indexed by organization, product, warehouse, movement type, and creation date.

Warehouse transfers create two `TRANSFER` records with the same reference: one negative source movement and one positive destination movement.

## Orders And Shipments

```mermaid
erDiagram
  ORGANIZATION ||--o{ ORDER : owns
  ORDER ||--o{ ORDER_ITEM : contains
  PRODUCT ||--o{ ORDER_ITEM : ordered
  ORDER ||--o{ SHIPMENT : fulfilled_by
  ORGANIZATION ||--o{ SHIPMENT : owns
  SHIPMENT ||--o{ TRACKING_HISTORY : records
```

### Orders

`Order` stores:

- `orderNumber`
- `customerName`
- `status`
- `totalAmount`
- `organizationId`

Order statuses:

- `DRAFT`
- `CONFIRMED`
- `RESERVED`
- `FULFILLED`
- `CANCELLED`

`orderNumber` is unique per organization. Orders are indexed by organization, status, and creation date.

### Order Items

`OrderItem` stores:

- order relation
- product relation
- quantity
- unit price

Order creation and cancellation interact with inventory through service-layer transactions.

### Shipments

`Shipment` stores:

- `orderId`
- `organizationId`
- optional carrier
- optional tracking number
- status

Shipment statuses:

- `PENDING`
- `ASSIGNED`
- `IN_TRANSIT`
- `DELIVERED`
- `CANCELLED`

`TrackingHistory` stores shipment events with status, optional location, optional note, and creation time.

## Notifications And Audit Logs

`Notification` stores tenant-scoped in-app notification records:

- title
- body
- read timestamp
- creation timestamp

`AuditLog` stores tenant-scoped audit events:

- optional user
- action
- entity type
- entity ID
- JSON metadata
- creation timestamp

Audit logs are indexed by organization, user, entity, and creation date.

## Indexing Strategy

The schema adds indexes for:

- Tenant filters: `organizationId`
- Foreign keys: product, warehouse, bin, order, shipment, user
- Common workflow filters: order status, shipment status, movement type
- Timeline views: `createdAt`
- Unique business identifiers: SKU, warehouse code, category name, order number

This supports list screens, search and filter workflows, tenant isolation, and dashboard summaries.

## Transaction Boundaries

Database transactions are required for workflows that touch multiple records:

- Stock reservations
- Stock transfers
- Stock in and stock out mutations
- Order creation
- Order cancellation
- Fulfillment updates
- Refresh-token rotation and token-family revocation

The goal is to prevent partial updates such as an order being created without inventory being reserved, or a transfer subtracting stock without adding it to the destination.
