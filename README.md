# API Workbench Enterprise

Commercial API quality intelligence platform for engineering organizations.

Collects API test and contract-validation results from CI/CD pipelines and provides centralized visibility into API quality, specification compliance, contract violations, and specification drift over time.

---

## Overview

API Workbench Enterprise is the commercial server component of the API Workbench product family.

The open-source [API Workbench](https://github.com/your-org/api-workbench) CLI runs inside your CI/CD pipelines, executes API scenarios, validates API contracts, and uploads structured execution reports to this server. The enterprise server normalizes findings, tracks contract violations across releases, and surfaces organization-wide quality metrics through a web application.

**This is not an API development client.** Its value is understanding API contract quality across time and across an entire engineering organization.

## Architecture

| Layer | Technology |
|---|---|
| Backend | Python · FastAPI |
| Database | PostgreSQL |
| ORM / Migrations | SQLAlchemy · Alembic |
| Object storage | S3-compatible |
| Frontend | React · TypeScript · Vite |
| Deployment | Docker · Docker Compose |

Modular monolith architecture. See `docs/product requirements 1.0.md` for full technical design.

## Repository structure

```
api-workbench-enterprise/
├── backend/              # FastAPI application
│   ├── app/              # Application modules
│   ├── tests/
│   └── migrations/       # Alembic database migrations
├── frontend/             # React + TypeScript web application
├── deployments/          # Docker Compose and deployment configs
├── scripts/              # Developer and operational utilities
└── docs/                 # Product and architecture documentation
```

## Getting started

> Setup instructions will be added once the development environment is configured (Phase 0).

## CLI integration

Configure the API Workbench CLI with your enterprise server:

```bash
export API_WORKBENCH_SERVER_URL=https://your-instance.example.com
export API_WORKBENCH_TOKEN=<your-api-token>
export API_WORKBENCH_PROJECT=my-project
export API_WORKBENCH_SERVICE=my-api
export API_WORKBENCH_ENVIRONMENT=staging
```

Run with upload:

```bash
api-workbench run \
  --spec ./openapi.yaml \
  --scenario ./scenarios/api.yaml \
  --upload
```

The CLI/server integration contract is published in the public repository at `contracts/enterprise/v1/openapi.yaml`.

## Deployment

The platform supports both SaaS and self-hosted deployments. Self-hosted deployment uses Docker Compose.

Deployment documentation will be added in Phase 5.

## License

Proprietary. All rights reserved.
