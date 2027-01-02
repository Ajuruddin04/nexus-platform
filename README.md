# NEXUS — Incident Management & Service Observability Platform

\<p align="center">   \<strong>A unified platform for service monitoring, incident management, deployment intelligence, automation, and AI-assisted investigation.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/TypeScript-Strict-blue?logo=typescript](https://img.shields.io/badge/TypeScript-Strict-blue?logo=typescript)" alt="TypeScript"/>   \<img src="[https://img.shields.io/badge/Next.js-16-black?logo=next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)" alt="Next.js"/>   \<img src="[https://img.shields.io/badge/NestJS-11-red?logo=nestjs](https://img.shields.io/badge/NestJS-11-red?logo=nestjs)" alt="NestJS"/>   \<img src="[https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)" alt="PostgreSQL"/>   \<img src="[https://img.shields.io/badge/Redis-Queue-DC382D?logo=redis](https://img.shields.io/badge/Redis-Queue-DC382D?logo=redis)" alt="Redis"/>   \<img src="[https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker)" alt="Docker"/>   \<img src="[https://img.shields.io/badge/License-MIT-green](https://img.shields.io/badge/License-MIT-green)" alt="MIT License"/> \</p>

\<p align="center">
&#x20; \<strong>Project Status:\</strong> Phase 12 Complete — Production Packaging & Demo
\</p>

---

## Overview

**NEXUS** is a multi-tenant developer operations and incident intelligence platform designed to help engineering teams monitor services, detect failures, investigate incidents, and coordinate resolutions from a centralized workspace.

Instead of managing monitoring tools, deployment history, incident tickets, automation rules, and technical documentation separately, NEXUS brings these workflows together.

Teams can:

- Register and monitor their services.
- Detect service failures and automatically create incidents.
- Track incident lifecycles and assign responsibilities.
- Connect GitHub repositories and associate deployments with incidents.
- Automate responses through configurable rules.
- Maintain searchable technical documentation and runbooks.
- Investigate incidents using evidence-backed AI assistance.
- Receive real-time updates across the application.

### How NEXUS Works

```text
Service Registration
        |
        v
   Health Monitoring
        |
        v
   Failure Detection
        |
        v
 Incident Management
        |
        v
   Investigation
        |
        v
 Automation & Notifications
        |
        v
     Resolution
        |
        v
   Audit & Incident History
```

---

## Product Preview

Screenshots should show the actual running application, not mockups.

> Add your real application screenshots to the `docs/screenshots/` directory and replace these placeholders with the corresponding image paths.

| Application Area       | Screenshot                           |
| ---------------------- | ------------------------------------ |
| Dashboard              | `docs/screenshots/dashboard.png`     |
| Incident Management    | `docs/screenshots/incidents.png`     |
| Service Monitoring     | `docs/screenshots/services.png`      |
| Incident Investigation | `docs/screenshots/investigation.png` |
| Automation Rules       | `docs/screenshots/automation.png`    |

Example image embedding:

```md
![NEXUS Dashboard](docs/screenshots/dashboard.png)
```

---

## Key Features

### 1. Authentication & Organization Management

- Secure registration, login, and logout.
- Argon2id password hashing.
- Opaque, revocable, hashed session tokens stored in HttpOnly cookies.
- Multi-organization support and organization switching.
- Five organizational roles: OWNER, ADMIN, DEVELOPER, SUPPORT, and VIEWER.
- Default-deny permission matrix and role-based access control.
- Tenant isolation enforced at both application and database levels.

### 2. Incident Management

- Complete incident lifecycle:

  `OPEN → ACKNOWLEDGED → INVESTIGATING → MITIGATED → RESOLVED`

- Support for incident cancellation and reopening.

- Four severity levels: SEV-1 to SEV-4.

- Automatic incident numbering per organization.

- Incident assignment and comments.

- Complete incident timeline and audit history.

### 3. Service Health Monitoring

- Configurable HTTP health checks.
- Expected HTTP status, timeout, and monitoring intervals.
- Configurable failure and recovery thresholds.
- Consecutive-failure detection to avoid false alarms.
- Automatic incident creation when a service goes down.
- Service recovery tracking.
- Historical health-check results and failure reasons.
- Monitoring request protection against SSRF attacks.

### 4. Background Job Processing

Powered by **Redis and BullMQ**.

- Asynchronous background task processing.
- Database-driven monitoring scheduler.
- Idempotent job execution.
- Retry handling.
- Multiple worker support.
- Automated data-retention jobs.
- Worker health monitoring and queue smoke tests.

### 5. GitHub Integration

- Connect GitHub repositories.
- Receive deployment events through authenticated webhooks.
- Verify webhook signatures using HMAC.
- Deduplicate incoming webhook deliveries.
- Process deployment events asynchronously.
- Associate deployments with incidents as suspected or confirmed causes.
- Store integration secrets encrypted.

### 6. Automation & Notifications

- Configurable automation rules.
- Trigger, condition, and action-based execution.
- In-app and email notifications.
- Signed outbound webhooks.
- Automatic incident creation.
- Automation templates.
- Execution history and action-level results.
- Cooldowns and execution limits to prevent excessive automation.

### 7. Knowledge Base & Runbooks

- Organization-specific Markdown documentation.
- Runbook management.
- Heading-aware document chunking.
- Keyword-based and semantic search.
- Combined search ranking.
- Contextual runbook suggestions during incident investigation.
- Local embedding support and optional OpenAI-compatible embedding providers.
- Tenant-isolated documentation and search.

### 8. AI-Assisted Incident Investigation

NEXUS provides an investigation assistant that collects relevant incident evidence and generates structured investigation results.

It analyzes:

- Incident timelines.
- Recent deployments.
- Historical health checks.
- Previous incidents.
- Relevant knowledge base documents.

Investigation output includes:

- Incident summaries.
- Potential root causes.
- Evidence-backed explanations.
- Suggested investigation steps.
- Source citations.

**AI provider support:**

- Built-in rule-based investigation engine.
- Local Ollama models.
- OpenAI-compatible APIs.
- Optional providers such as Groq, Gemini, and OpenRouter.

The built-in rule engine works without external API credentials. AI-generated output is validated against a strict schema, and suggestions are never automatically executed.

### 9. Real-Time Updates

- Server-Sent Events (SSE).
- Redis Pub/Sub integration.
- Real-time incident and application notifications.
- Multi-instance event distribution.
- Access-controlled event delivery.
- Automatic access revalidation.
- Polling fallback when real-time communication is unavailable.

### 10. Security & Observability

- Strict Content Security Policy.
- HTTP Strict Transport Security (HSTS).
- Authentication rate limiting.
- Password reset with single-use hashed tokens.
- Encrypted integration credentials.
- Append-only audit logs.
- Structured JSON logging.
- Request ID propagation across API and workers.
- Prometheus metrics behind token authentication.
- PostgreSQL tenant-isolation constraints.
- Dependency security auditing.

---

## System Architecture

NEXUS follows a monorepo architecture with independently running frontend, backend, and worker services.

### High-Level Architecture

```mermaid
flowchart TB
    USER["Users / Engineering Teams"]

    subgraph APPLICATION["Application Layer"]
        WEB["Next.js 16 Frontend"]
        API["NestJS 11 REST API"]
    end

    subgraph PROCESSING["Background Processing"]
        REDIS["Redis"]
        QUEUE["BullMQ Queues"]
        WORKER["Background Workers"]
    end

    subgraph STORAGE["Data Layer"]
        DB[("PostgreSQL")]
        VECTOR["pgvector"]
    end

    subgraph INTEGRATIONS["External Integrations"]
        GITHUB["GitHub Webhooks"]
        AI["AI / Embedding Providers"]
        SMTP["SMTP Email"]
    end

    USER --> WEB
    WEB <--> API
    API <--> DB
    DB --- VECTOR

    API --> REDIS
    REDIS <--> QUEUE
    QUEUE --> WORKER
    WORKER <--> DB
    WORKER <--> REDIS

    GITHUB --> API
    WORKER --> AI
    WORKER --> SMTP
```

### Architecture Explanation

| Component          | Responsibility                                                   |
| ------------------ | ---------------------------------------------------------------- |
| Next.js Frontend   | User interface, dashboards and application workflows             |
| NestJS API         | Authentication, business logic, authorization and REST endpoints |
| PostgreSQL         | Persistent application and organizational data                   |
| Prisma ORM         | Database access, schema management and migrations                |
| Redis              | Queue infrastructure and real-time event distribution            |
| BullMQ             | Background job scheduling and processing                         |
| Workers            | Monitoring, automation, notifications and background processing  |
| GitHub Integration | Deployment event ingestion                                       |
| AI Providers       | Optional investigation and semantic embedding services           |

### Request and Job Flow

1. A user interacts with the Next.js application.
2. The frontend communicates with the NestJS API.
3. The API authenticates and authorizes the request.
4. Application data is stored or retrieved through Prisma and PostgreSQL.
5. Background tasks are dispatched through Redis and BullMQ.
6. Workers execute monitoring, automation, and notification jobs.
7. Redis Pub/Sub distributes real-time update signals.
8. The frontend retrieves updated information through authorized API requests.

For a detailed explanation, see [Architecture Documentation](docs/architecture.md).

---

## Technology Stack

| Category                | Technologies                      |
| ----------------------- | --------------------------------- |
| Languages               | TypeScript, JavaScript            |
| Frontend                | Next.js 16, React, Tailwind CSS 4 |
| Backend                 | NestJS 11, Node.js                |
| Database                | PostgreSQL, pgvector, citext      |
| ORM                     | Prisma                            |
| Caching & Messaging     | Redis, BullMQ                     |
| Validation              | Zod                               |
| State & Data Management | TanStack Query, React Hook Form   |
| Authentication          | Argon2id, secure session cookies  |
| Testing                 | Vitest, Supertest, Playwright     |
| Code Quality            | ESLint, Prettier                  |
| DevOps                  | Docker, Docker Compose            |
| CI/CD                   | GitHub Actions                    |
| Documentation           | Swagger / OpenAPI                 |

---

## Project Structure

The following is a representative view of the documented monorepo structure.

```text
NEXUS/
│
├── apps/
│   ├── web/                    # Next.js frontend
│   │
│   └── api/                    # NestJS REST API
│
├── workers/                    # BullMQ background workers
│
├── packages/
│   ├── database/               # Prisma schema and migrations
│   │
│   ├── shared/                 # Shared Zod contracts
│   │
│   └── config/                 # Environment configuration
│
├── docs/
│   ├── architecture.md         # System architecture
│   ├── database.md             # Database documentation
│   ├── security.md             # Security documentation
│   ├── api.md                  # API documentation
│   ├── ai.md                   # AI investigation design
│   ├── deployment.md           # Deployment instructions
│   ├── hosted-demo.md          # Hosted demo information
│   │
│   └── decisions/              # Architecture decision records
│
├── .devcontainer/              # Development container configuration
│
├── .env.example                # Environment variable template
├── docker-compose.yml          # Local infrastructure and app services
├── docker-compose.prod.yml     # Production configuration
├── SECURITY.md                 # Security policy
├── package.json                # Root workspace configuration
├── pnpm-lock.yaml              # Dependency lockfile
└── README.md                   # Project documentation
```

*This is a representative structure based on the documented repository paths, not an exhaustive filesystem listing.*

---

## Getting Started

Follow these instructions to run NEXUS locally.

### Prerequisites

Install the following tools:

| Requirement    | Version               |
| -------------- | --------------------- |
| Node.js        | 22 or newer           |
| pnpm           | 10                    |
| Docker         | Recent stable version |
| Docker Compose | V2                    |
| Git            | Installed             |

Docker is used to run PostgreSQL with pgvector and Redis.

### 1. Clone the Repository

```bash
git clone https://github.com/Ajuruddin04/nexus-platform.git

cd nexus-platform
```

### 2. Enable pnpm

```bash
corepack enable
```

Use the pnpm version configured in the project.

### 3. Install Dependencies

```bash
pnpm install
```

This also generates the Prisma client as configured by the project.

### 4. Configure Environment Variables

```bash
cp .env.example .env
```

The default configuration uses development placeholders.

Check the configuration:

```bash
pnpm env:check
```

This reports missing or configured environment variables without exposing their values.

### 5. Start Infrastructure

```bash
pnpm dev:infra
```

This starts the PostgreSQL and Redis services and waits for them to become healthy.

### 6. Apply Database Migrations

```bash
pnpm db:migrate:deploy
```

This applies the committed Prisma migrations.

### 7. Start the Application

```bash
pnpm dev
```

The development command starts the frontend, backend, and worker services.

---

## Application URLs

Once the development environment is running:

| Service           | URL                                                                      |
| ----------------- | ------------------------------------------------------------------------ |
| Web Application   | [http://localhost:3000](http://localhost:3000)                           |
| API Readiness     | [http://localhost:3001/health/ready](http://localhost:3001/health/ready) |
| API Documentation | [http://localhost:3001/api/docs](http://localhost:3001/api/docs)         |
| Worker Readiness  | [http://localhost:3002/health/ready](http://localhost:3002/health/ready) |

The API also provides:

- `GET /health/live` — Liveness check.
- `GET /health/ready` — Readiness check.
- `/api/docs` — Swagger API documentation.

---

## Running the Demo

NEXUS includes a demo-data generator to help explore the platform without manually creating every resource.

With the application running locally:

```bash
pnpm demo
```

The demo command creates:

- A sample organization.
- Four demo accounts.
- A project and associated services.
- Service health checks.
- Three knowledge base runbooks.
- Two automation rules.
- Four incidents at different lifecycle stages.
- Two completed investigations.
- GitHub deployment examples when integration encryption is configured.

### Demo Credentials

```text
Email: dana@demo.example.com
Password: demo-passphrase-2026
```

**Security note:** These are publicly documented demo credentials. Use them only for local demonstrations. The demo generator refuses to run against non-localhost environments.

---

## Environment Configuration

NEXUS uses centralized environment validation through `packages/config`.

Create your `.env` file from `.env.example`.

### Essential Configuration

| Variable                     | Purpose                                  |
| ---------------------------- | ---------------------------------------- |
| `DATABASE_URL`               | PostgreSQL connection                    |
| `REDIS_URL`                  | Redis connection                         |
| `WEB_ORIGIN`                 | Frontend origin for CORS and CSRF checks |
| `API_HOST`                   | API bind address                         |
| `API_PORT`                   | API port                                 |
| `API_INTERNAL_URL`           | Server-side API URL used by the frontend |
| `INTEGRATION_ENCRYPTION_KEY` | Encryption key for integration secrets   |
| `AI_PROVIDER`                | Investigation provider                   |
| `EMBEDDING_PROVIDER`         | Embedding provider                       |
| `METRICS_TOKEN`              | Prometheus metrics authentication        |
| `EMAIL_TRANSPORT`            | Email transport configuration            |
| `POSTGRES_PASSWORD`          | PostgreSQL password for Docker Compose   |

### AI Configuration

By default, NEXUS uses:

```env
AI_PROVIDER=rules
EMBEDDING_PROVIDER=local
```

This allows the built-in rule-based investigation engine and local embedding functionality to work without external AI credentials.

For external AI providers, configure the relevant endpoint, model, and API key in `.env`.

### Important Configuration Notes

- Never commit `.env` to Git.
- Never expose API keys or encryption secrets in screenshots or logs.
- The API and worker must use matching AI and embedding configurations.
- Production configuration must be supplied through the actual environment, not a development `.env` file.
- Keep `MONITORING_ALLOW_PRIVATE_NETWORKS=false` unless private-network monitoring is deliberately required in a controlled environment.

For all supported variables and defaults, refer to [.env.example](.env.example).

---

## Database Management

NEXUS uses PostgreSQL with Prisma ORM.

Database schema:

```text
packages/database/prisma/schema.prisma
```

### Common Database Commands

```bash
# Create and apply a development migration
pnpm db:migrate:dev

# Apply committed migrations
pnpm db:migrate:deploy

# Regenerate Prisma Client
pnpm db:generate
```

PostgreSQL uses the `pgvector` and `citext` extensions.

The local Docker configuration publishes PostgreSQL on port `5433` by default to avoid conflicts with an existing PostgreSQL installation.

---

## Testing & Code Quality

NEXUS includes multiple levels of testing to validate application functionality and reliability.

### Available Commands

```bash
# Code quality
pnpm lint

# Formatting verification
pnpm format:check

# Automatically format code
pnpm format

# TypeScript validation
pnpm typecheck

# Unit tests
pnpm test

# Build all packages
pnpm build

# Integration tests
pnpm test:integration

# Test coverage
pnpm test:coverage

# End-to-end tests
pnpm test:e2e
```

### Testing Strategy

| Test Type           | Purpose                                           |
| ------------------- | ------------------------------------------------- |
| Unit Testing        | Individual components and business logic          |
| API Testing         | REST endpoints and request handling               |
| Integration Testing | PostgreSQL, Redis and worker interactions         |
| End-to-End Testing  | Complete application workflows using Playwright   |
| Coverage Testing    | Enforces configured package-level coverage floors |

Integration tests require PostgreSQL and Redis with the appropriate database migrations applied.

The CI pipeline includes:

- Linting.
- Formatting checks.
- Type checking.
- Unit tests.
- Build verification.
- Integration tests.
- Docker image builds.

For testing details and known limitations, see [ADR-018: Testing Strategy](docs/decisions/ADR-018-testing-strategy.md).

---

## Docker Deployment

NEXUS supports running the complete application through Docker Compose.

### Option 1: Use Published Images

```bash
docker compose --profile app pull

docker compose --profile app up --no-build
```

### Option 2: Build from Source

```bash
docker compose --profile app up --build
```

The application profile starts the migration service followed by the API, frontend and worker.

Without the `app` profile, Docker Compose starts only PostgreSQL and Redis.

### Published Container Images

```text
ghcr.io/ntumba9/nexus-api
ghcr.io/ntumba9/nexus-web
ghcr.io/ntumba9/nexus-worker
```

Images are published through GitHub Actions for successful commits on the `main` branch.

The `latest` tag and full commit SHA tags are supported.

---

## Production Deployment

NEXUS uses Docker Compose with a Caddy reverse-proxy overlay for production HTTPS deployment.

Example:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  --profile app up -d
```

### Production Requirements

Configure the following variables:

```env
POSTGRES_PASSWORD=your-secure-password
WEB_ORIGIN=https://your-domain.com
SITE_ADDRESS=your-domain.com
```

The production configuration requires these values and refuses to start without them.

### Production Considerations

- HTTPS through Caddy.
- Database migration as an explicit one-shot operation.
- Environment-based secret management.
- Persistent database storage.
- Monitoring and health checks.
- Backup and restore procedures.
- Version-pinned container images.

For complete instructions, upgrades, backup, restoration and troubleshooting, see [Production Deployment Documentation](docs/deployment.md).

---

## Security

Security is a core part of NEXUS architecture.

Implemented security measures include:

- Argon2id password hashing.
- Revocable, hashed authentication sessions.
- HttpOnly session cookies.
- Default-deny authorization.
- Multi-tenant isolation.
- Database-level tenant integrity constraints.
- SSRF-protected monitoring.
- Signed and deduplicated GitHub webhooks.
- Encrypted integration credentials.
- Rate limiting.
- Content Security Policy.
- Append-only audit logging.

### Deliberately Excluded Features

The following were intentionally not implemented in the documented security phase:

- Multi-factor authentication (MFA).
- Email verification.
- PostgreSQL Row Level Security (RLS).

Their design decisions and rationale are documented in [ADR-017](docs/decisions/ADR-017-security-hardening-and-observability.md).

For additional information:

- [Security Policy](SECURITY.md)
- [Security Documentation](docs/security.md)

---

## Documentation

Explore the detailed technical documentation:

| Document                                  | Description                                    |
| ----------------------------------------- | ---------------------------------------------- |
| [Architecture](docs/architecture.md)      | System architecture and component interactions |
| [Database](docs/database.md)              | Database design and data models                |
| [API](docs/api.md)                        | API documentation                              |
| [Security](docs/security.md)              | Security implementation and threat model       |
| [AI](docs/ai.md)                          | AI investigation and semantic search           |
| [Deployment](docs/deployment.md)          | Production deployment instructions             |
| [Hosted Demo](docs/hosted-demo.md)        | Hosted demonstration information               |
| [Architecture Decisions](docs/decisions/) | Architecture Decision Records                  |

---

## Development Roadmap

The documented implementation roadmap has 12 completed phases.

| Phase | Description                                  | Status    |
| ----- | -------------------------------------------- | --------- |
| 0     | Architecture and Design                      | Completed |
| 1     | Monorepo, Next.js, NestJS, Prisma and Docker | Completed |
| 2     | Authentication, Organizations and RBAC       | Completed |
| 3     | Projects, Services, Incidents and Dashboard  | Completed |
| 4     | Monitoring and Background Workers            | Completed |
| 5     | GitHub Integration                           | Completed |
| 6     | Automation and Notifications                 | Completed |
| 7     | Real-Time Updates                            | Completed |
| 8     | Knowledge Base and RAG                       | Completed |
| 9     | AI-Assisted Investigation                    | Completed |
| 10    | Security and Observability                   | Completed |
| 11    | Comprehensive Testing                        | Completed |
| 12    | Production Packaging and Demo                | Completed |

---

## Contributing

Contributions, bug reports and technical suggestions are welcome.

If you want to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Add or update relevant tests.
5. Run the project's lint, typecheck and test commands.
6. Submit a pull request describing your changes.

Please avoid committing secrets, local environment files or generated credentials.

---

## License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

\<p align="center">
&#x20; \<strong>Built to make incident management, monitoring and developer operations more connected.\</strong>
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/Ajuruddin04/nexus-platform](https://github.com/Ajuruddin04/nexus-platform)">GitHub Repository\</a>
\</p>
