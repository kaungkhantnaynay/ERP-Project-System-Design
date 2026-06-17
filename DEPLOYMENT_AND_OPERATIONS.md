# Deployment And Operations

## Deployment Overview

Best Step is structured as a monorepo with separate frontend and backend workspaces. The intended production shape separates static/frontend hosting, API hosting, managed PostgreSQL, managed Redis, and worker processes.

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

Production deployment is planned separately. Local development already uses environment-driven PostgreSQL and Redis connection strings.

## Runtime Components

### Frontend

- Next.js App Router application
- TypeScript
- Tailwind CSS
- ShadCN-compatible UI components
- Recharts dashboards

Target hosting: Vercel or another Next.js-compatible frontend platform.

### Backend API

- Node.js
- Express
- TypeScript
- Prisma Client
- Swagger/OpenAPI
- Centralized middleware for request context, logs, auth, validation, RBAC, rate limits, and errors

Target hosting: Render, Railway, DigitalOcean, or another Node-capable application platform.

### Worker Process

- BullMQ workers
- Redis-backed queues
- Jobs for refresh-token cleanup, notifications, reports, emails, and other retryable work

The worker should run as a separate process from the web API.

### Database

- PostgreSQL hosted on Supabase
- Prisma schema and migrations as the source of truth
- Direct database URL for migrations where required
- Pooled database URL where appropriate for horizontally scaled or serverless runtime environments

### Redis

- Used by BullMQ
- Planned for distributed rate-limit counters in multi-instance deployments
- Can be provided by managed Redis or Upstash-compatible Redis

## Environment Variables

Current backend environment placeholders include:

| Variable | Purpose |
| --- | --- |
| `NODE_ENV` | Runtime environment |
| `PORT` | Backend API port |
| `DATABASE_URL` | Prisma database connection |
| `DIRECT_DATABASE_URL` | Direct PostgreSQL URL for migrations where required |
| `POOLED_DATABASE_URL` | Pooled PostgreSQL URL for deployed runtime where appropriate |
| `REDIS_URL` | Redis connection for BullMQ and future distributed counters |
| `JWT_ACCESS_SECRET` | Access-token signing secret |
| `JWT_REFRESH_SECRET` | Refresh-token signing secret |
| `JWT_ACCESS_EXPIRES_IN` | Access-token lifetime |
| `JWT_REFRESH_EXPIRES_IN` | Refresh-token lifetime |
| `REFRESH_TOKEN_COOKIE_NAME` | Refresh-token cookie name |
| `AUTH_RATE_LIMIT_WINDOW_MS` | Auth rate-limit window |
| `AUTH_LOGIN_RATE_LIMIT_MAX_REQUESTS` | Login limit |
| `AUTH_REGISTER_RATE_LIMIT_MAX_REQUESTS` | Registration limit |
| `AUTH_REFRESH_RATE_LIMIT_MAX_REQUESTS` | Refresh limit |
| `AUTH_REFRESH_TOKEN_CLEANUP_CRON` | Cleanup job schedule |
| `AUTH_REFRESH_TOKEN_CLEANUP_RETENTION_DAYS` | Retention window for expired/revoked tokens |
| `CORS_ORIGIN` | Allowed frontend origin |

Real credentials must not be committed.

## Local Development

Install dependencies from the repository root:

```bash
npm install
```

Copy backend environment placeholders:

```bash
cp backend/.env.example backend/.env
```

Start frontend and backend together:

```bash
npm run dev:all
```

Or run each process separately:

```bash
npm run frontend:dev
npm run backend:dev
npm run backend:worker:auth
```

## Verification Commands

Full local check suite:

```bash
npm run check
```

Targeted checks:

```bash
npm run frontend:lint
npm run frontend:build
npm run backend:build
npm run backend:lint
npm run backend:test
```

## Database Operations

Prisma migrations should be committed with schema changes. Applied migration files should not be edited; new migrations should be created for changes.

Operational rules:

- Add indexes for tenant scope, foreign keys, SKU, statuses, dates, and common filters.
- Use transactions for multi-record inventory, order, fulfillment, cancellation, and refresh-token operations.
- Review Supabase performance and security advisors before production launch and after major schema changes.

## Observability

The backend includes structured request logging and centralized error handling. Production observability should include:

- API request logs
- error logs
- worker job logs
- rate-limit events
- auth failure events
- token reuse detection events
- database query performance
- Redis/BullMQ queue depth and failure counts

Request IDs should be propagated through responses and logs so support and engineering can trace failures.

## Reliability And Recovery

Recommended production controls:

- Managed PostgreSQL backups through Supabase
- Redis monitoring for job queue health
- Worker retry and dead-letter review policy
- Health check endpoint monitoring
- Deployment rollback plan
- Environment variable validation at startup
- Alerting on API error rate, job failures, and database connectivity

## CI/CD Plan

Planned GitHub Actions or equivalent CI should run:

- frontend lint
- frontend build
- backend build
- backend lint
- backend tests

Schema-changing pull requests should include Prisma migration files and relevant service or validator tests.

## Production Hardening Roadmap

- Add Docker Compose for frontend, backend, Redis, and worker processes.
- Add CI/CD pipeline.
- Add production monitoring and alerting.
- Add deployment documentation for selected frontend/backend hosts.
- Add backup and restore runbooks.
- Add Supabase advisor review checklist.
- Add screenshots and a live demo link for portfolio presentation.
