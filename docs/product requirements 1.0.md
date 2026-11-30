# API Workbench Enterprise
## Product Requirements Document (PRD)

**Version:** 1.0  
**Date:** November 14, 2026  
**Status:** Draft — MVP Planning  
**Product:** API Workbench Enterprise  
**Related Project:** API Workbench (Open Source)

---

# 1. Executive Summary

API Workbench Enterprise is a commercial API quality intelligence platform that collects API testing and contract-validation results from CI/CD pipelines across engineering organizations.

The platform provides centralized visibility into API quality, specification compliance, contract violations, and API contract drift over time.

The product extends the existing open-source API Workbench project without restricting its core developer tools.

The commercial server receives structured execution results from the API Workbench CLI, stores versioned OpenAPI specifications and execution history, and provides organization-wide insights through a web application.

The platform will initially focus on:

- API contract validation.
- OpenAPI specification version history.
- Contract violations and specification drift.
- CI/CD execution history.
- Organization-wide API quality visibility.

The product will support both SaaS and customer-hosted deployments.

## 1.1 Product Vision

Become the API quality intelligence platform that helps engineering organizations understand, monitor, and improve the quality and reliability of their APIs across teams, services, environments, and releases.

## 1.2 Product Positioning

**An enterprise API quality intelligence platform that turns API Contract Validation and Spec Conformance results from CI/CD pipelines into organization-wide visibility and actionable insights.**

This is not intended to be another API development client or generic test-reporting platform.

Its differentiation is the ability to understand API contract quality across time and across an entire engineering organization.

---

# 2. Product Strategy

## 2.1 Product Components

The product consists of two independently maintained repositories.

### A. API Workbench — Open Source

The existing public project remains free and open source.

Components:

- Go core engine.
- Desktop application built with Wails.
- CLI.
- React/TypeScript frontend.
- API testing and scenario execution.
- OpenAPI import and validation.
- Contract Validation and Spec Conformance.
- Local execution reports.
- CI/CD integration.
- Public Enterprise API integration contract.

### B. API Workbench Enterprise — Commercial

A separate, private repository containing:

- Enterprise backend.
- Enterprise web application.
- Organization and user management.
- API catalog.
- OpenAPI specification version storage.
- CI/CD execution ingestion.
- Contract violation intelligence.
- API quality dashboards.
- Execution history and reporting.
- SaaS and self-hosted deployment support.

The enterprise implementation may use a different technology stack from the open-source project.

## 2.2 Product Principles

1. **Open-source first:** Existing CLI and desktop functionality remains free.
2. **API-specific intelligence:** Focus on API contracts rather than generic test aggregation.
3. **CI-native:** Results are collected directly from the CLI running in CI/CD.
4. **Customer-network friendly:** API testing happens inside the customer's environment; the server does not need direct access to customer APIs.
5. **Historical traceability:** Specifications and execution results are associated with exact versions and commits.
6. **Deployment flexibility:** Support SaaS and self-hosted installations.
7. **Simple initial architecture:** Start with a modular monolith, not microservices.
8. **Reliable ingestion:** Uploads must support retries and idempotency.
9. **Security by design:** Tenant isolation, credential protection, and data minimization are mandatory.

---

# 3. Business Requirements

## 3.1 Target Customers

Primary target:

- Mid-size and enterprise software engineering organizations.
- Organizations with multiple teams developing and maintaining APIs.
- Organizations with numerous microservices or independently deployed API services.
- Organizations using CI/CD pipelines and OpenAPI specifications.
- Organizations that need centralized API quality governance.

Potential initial customer profiles:

- Financial services.
- Healthcare technology.
- SaaS companies.
- E-commerce platforms.
- Enterprise software vendors.

## 3.2 Customer Problems

The platform should address the following problems:

| Problem | Business Impact | Product Response |
|---|---|---|
| API test results are scattered across pipelines | No organization-wide visibility | Centralized execution history |
| API specifications change over time | Difficult to identify contract drift | Immutable specification history |
| Contract violations are difficult to track | Repeated issues go unnoticed | Violation tracking and fingerprints |
| Teams use different testing approaches | Inconsistent quality reporting | Standardized result ingestion |
| API quality degrades across releases | Regressions are discovered late | Historical quality trends |
| Management lacks API quality visibility | Difficult to prioritize engineering work | Organization and service dashboards |

## 3.3 Business Goals

### MVP goals

- Establish a working commercial server.
- Connect the open-source CLI to the enterprise server.
- Collect API specification versions.
- Collect API test and contract-validation results.
- Track contract violations over time.
- Provide an organization-wide API quality dashboard.
- Support multiple organizations with strict tenant isolation.
- Support SaaS and self-hosted deployment.

### Longer-term goals

- Identify recurring contract problems across services.
- Compare API quality across teams and environments.
- Detect new violations introduced by releases.
- Identify breaking specification changes.
- Provide API quality governance and policy enforcement.
- Support enterprise identity providers and SSO.
- Introduce advanced analytics and AI-assisted explanations.

## 3.4 Business Model

Commercial product:

- SaaS subscription.
- Self-hosted enterprise license.
- Potential enterprise pricing based on API services, execution volume, or organization size.

Open-source product:

- Free desktop application.
- Free CLI.
- Free local API testing and contract validation.
- Free local execution reports.

Pricing details and licensing terms are outside the MVP implementation scope and require customer validation.

## 3.5 Success Metrics

Initial product metrics:

| Metric | Description |
|---|---|
| Connected projects | Number of projects sending results |
| Registered API services | Number of APIs tracked |
| CI executions | Number of uploaded executions |
| Specification versions | Number of stored unique specifications |
| Contract violations | Total and active violations |
| Recurring violations | Findings observed across multiple executions |
| New violations | Findings first detected in a recent execution |
| Ingestion success rate | Successful uploads / attempted uploads |
| Active organizations | Organizations using the platform |

Suggested MVP acceptance targets:

- A developer can configure a CLI integration in under 15 minutes.
- An execution can be uploaded and viewed in the dashboard.
- Repeated uploads do not create duplicate executions.
- A specification can be associated with its exact execution.
- A recurring violation can be identified across multiple executions.
- Data from one organization is never visible to another.

---

# 4. Functional Requirements

## 4.1 Organization Management

The system must support multiple independent organizations.

Requirements:

- Create organizations.
- Create and manage organization members.
- Assign organization roles.
- Manage API tokens.
- Associate projects with organizations.
- Ensure all organization-owned resources are isolated.

Initial roles:

| Role | Permissions |
|---|---|
| Owner | Full organization access |
| Admin | Manage members, projects, services, tokens |
| Developer | View and manage assigned project resources |
| Viewer | Read-only access |

For MVP, role implementation may begin with Owner, Admin, and Viewer. Developer-level resource permissions can follow if needed.

## 4.2 Project Management

A project represents an application or engineering initiative containing one or more APIs.

Requirements:

- Create projects.
- Edit project information.
- List projects.
- Archive projects.
- Associate API services with projects.

Example:

```text
Organization: Acme Corporation
  ├── Project: Payments
  │     ├── Payment API
  │     └── Refund API
  └── Project: Customer Platform
        ├── Customer API
        └── Profile API
```

## 4.3 API Service Catalog

An API service represents an independently managed API.

Requirements:

- Register API services.
- Associate services with projects.
- Store service metadata.
- Track specification versions.
- Track environments.
- Display execution history.
- Display contract quality metrics.

Service metadata:

- Name.
- Description.
- Project.
- Repository URL.
- Team or owner.
- Created date.
- Active/inactive status.

## 4.4 OpenAPI Specification Management

The platform must maintain a historical record of API specifications.

Requirements:

- Accept OpenAPI documents from the CLI.
- Support OpenAPI 3.x initially.
- Validate uploaded documents.
- Calculate content hashes on the server.
- Store immutable specification versions.
- Associate specification versions with API services.
- Record Git repository, branch, commit, and file path when available.
- Retrieve specification history.
- Compare specification versions in a future iteration.

Important design decisions:

- Git remains the source of truth.
- The enterprise server stores immutable copies for historical traceability.
- Identical specification content should not create duplicate versions for the same service.
- Specification identity is based on content hash, not Git commit.
- The server must independently verify the supplied content hash.

## 4.5 CI/CD Execution Ingestion

The CLI is the only initial ingestion client.

Workflow:

1. CI/CD executes API Workbench CLI.
2. CLI runs API scenarios and contract validation.
3. CLI generates a structured execution report.
4. CLI uploads the specification if necessary.
5. CLI uploads the execution result.
6. Enterprise server validates and stores the result.
7. Dashboard displays the execution and findings.

Execution information:

- External execution ID.
- Project and service.
- Environment.
- Specification version/hash.
- Git repository.
- Branch.
- Commit SHA.
- Pull request number, if available.
- CI provider.
- Workflow/build URL.
- CLI version.
- Conformance engine version.
- Execution start and end times.
- Execution status.
- Test results.
- Contract violations.

Requirements:

- Support authenticated ingestion.
- Support idempotent uploads.
- Support asynchronous processing.
- Return an execution ID and status URL.
- Preserve execution history.
- Provide meaningful ingestion errors.
- Handle retryable network failures.

## 4.6 Contract Violation Management

This is the first major intelligence feature.

The platform must normalize and track API contract violations.

Initial violation categories:

| Rule ID | Description |
|---|---|
| response.status.unspecified | Response status not defined in specification |
| response.content_type.unsupported | Unsupported response content type |
| response.schema.mismatch | Response does not match expected schema |
| response.property.required_missing | Required response property missing |
| response.property.type_mismatch | Property type mismatch |
| request.parameter.invalid | Invalid request parameter |
| request.body.schema_mismatch | Request body does not match schema |
| security.requirement.mismatch | Security requirement mismatch |

Each finding should include:

- Rule ID.
- Severity.
- API service.
- Operation.
- HTTP method.
- Path.
- Location.
- Expected value.
- Actual value.
- Description.
- Specification version.
- Execution ID.
- First-seen timestamp.
- Last-seen timestamp.
- Occurrence count.

### Finding identity

A stable fingerprint must identify the same underlying violation across multiple executions.

Proposed fingerprint inputs:

```text
service_id
+ rule_id
+ operation_identity
+ normalized_location
+ expected_type_signature
+ actual_type_signature
```

Operation identity:

1. Use `operationId` when it is reliable.
2. Otherwise use HTTP method + normalized path.

The fingerprint algorithm must be deterministic and versioned.

### Violation lifecycle

The platform should classify findings as:

- New.
- Recurring.
- Previously observed.
- Resolved or no longer observed.

Resolution must be handled carefully. A finding absent from one execution should not automatically be considered permanently resolved unless the relevant API operations were actually evaluated.

## 4.7 API Quality Dashboard

The MVP should provide:

### Organization overview

- Total projects.
- Total API services.
- Total executions.
- Active contract violations.
- New violations.
- Services with recent failures.
- Recent execution activity.

### API service detail

- Service metadata.
- Latest execution.
- Execution history.
- Specification versions.
- Active violations.
- Violation trends.

### Violation list

Filters:

- Project.
- API service.
- Environment.
- Severity.
- Rule ID.
- Operation.
- First seen.
- Last seen.
- New/recurring status.

### Execution detail

- Execution metadata.
- Git commit and CI build information.
- Specification version.
- Execution summary.
- Test results.
- Contract violations.

---

# 5. Non-Functional Requirements

## 5.1 Security

- All server communication must use HTTPS in production.
- API tokens must be securely hashed at rest.
- Tokens must support revocation and expiration.
- Tokens must be scoped to an organization.
- Tenant isolation must be enforced at the application and database levels.
- Sensitive headers and credentials must be redacted.
- Full request/response bodies must not be stored by default.
- Audit logs must capture important administrative actions.
- Production secrets must not be committed to source control.

## 5.2 Reliability

- Ingestion must support retries.
- Upload operations must be idempotent.
- Execution processing must tolerate worker restarts.
- Failed background processing must be recoverable.
- Database backups must be supported.
- The system must distinguish test execution failure from upload failure.

## 5.3 Performance

Initial design targets, subject to validation:

- Typical ingestion response: under 2 seconds for accepted requests.
- Dashboard API response: under 1 second for normal queries.
- Support concurrent ingestion from multiple CI pipelines.
- Support pagination for execution and violation history.
- Large documents and reports must have configurable size limits.

These are initial engineering targets, not production SLAs.

## 5.4 Scalability

The MVP must support horizontal scaling of the application and ingestion workers without requiring a distributed microservices architecture.

Start with:

- PostgreSQL.
- Object storage.
- Background workers.
- Stateless application instances.

Do not introduce Kafka, ClickHouse, or Kubernetes solely for anticipated future scale.

## 5.5 Observability

- Structured application logs.
- Request IDs and correlation IDs.
- Error tracking.
- Ingestion metrics.
- Background worker metrics.
- Database health checks.
- Operational health endpoints.

---

# 6. Technical Architecture

## 6.1 Technology Stack

| Layer | Technology |
|---|---|
| Backend | Python + FastAPI |
| Frontend | React + TypeScript + Vite |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| API contract | OpenAPI |
| Object storage | S3-compatible storage |
| Authentication | Organization API tokens initially |
| Frontend data fetching | TanStack Query |
| Deployment | Docker / Docker Compose |
| CI/CD | GitHub Actions initially |

The commercial server does not need to share the Go implementation or runtime with the open-source project.

The CLI is responsible for execution and conformance validation. The server is responsible for ingestion, persistence, normalization, analytics, and presentation.

## 6.2 Repository Strategy

### Public repository

`api-workbench`

```text
api-workbench/
├── packages/
│   └── core/
├── apps/
│   ├── cli/
│   └── desktop/
├── contracts/
│   └── enterprise/
│       └── v1/
│           └── openapi.yaml
└── tests/
    └── enterprise-scenarios/
```

### Private repository

`api-workbench-enterprise`

```text
api-workbench-enterprise/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── identity/
│   │   ├── organizations/
│   │   ├── projects/
│   │   ├── catalog/
│   │   ├── specifications/
│   │   ├── ingestion/
│   │   ├── executions/
│   │   ├── conformance/
│   │   ├── analytics/
│   │   ├── artifacts/
│   │   └── audit/
│   ├── tests/
│   └── migrations/
├── frontend/
├── deployments/
├── scripts/
└── docs/
```

## 6.3 API Contract Ownership

The CLI/server integration contract should be public even though the enterprise implementation remains proprietary.

Canonical contract:

```text
api-workbench/
  contracts/enterprise/v1/openapi.yaml
```

The enterprise repository pins a specific released version of this contract.

Benefits:

- No private module dependency in the CLI.
- Clear separation between client and server.
- Independent release cycles.
- External documentation for enterprise integrations.
- Contract compatibility testing.
- Potential future third-party ingestion clients.

### API versioning

- REST base path: `/api/v1`.
- Additive changes remain backward-compatible.
- Breaking changes require `/api/v2`.
- CLI declares supported server API versions.
- Server advertises supported API versions.
- Contract artifacts use semantic versioning.

## 6.4 Backend Architecture

Use a modular monolith.

Initial modules:

| Module | Responsibility |
|---|---|
| Identity | Authentication and authorization |
| Organizations | Organization and membership management |
| Projects | Project management |
| Catalog | API service catalog |
| Specifications | OpenAPI storage and versioning |
| Ingestion | CI execution and specification ingestion |
| Executions | Execution lifecycle and results |
| Conformance | Violation normalization and tracking |
| Analytics | Quality metrics and aggregation |
| Artifacts | Report and specification storage |
| Audit | Administrative activity history |

Modules should have clear boundaries and should not access each other's internal data structures directly.

## 6.5 High-Level Data Flow

```text
Developer
   |
   v
Git Repository
   |
   v
CI/CD Pipeline
   |
   v
API Workbench CLI
   |
   |-- Load OpenAPI specification
   |-- Execute scenarios
   |-- Validate API contracts
   |-- Generate structured report
   |
   v
Enterprise Ingestion API
   |
   |-- Authenticate
   |-- Validate payload
   |-- Verify specification hash
   |-- Check idempotency
   |-- Persist execution
   |
   v
PostgreSQL + Object Storage
   |
   v
Background Worker
   |
   |-- Normalize findings
   |-- Calculate fingerprints
   |-- Update violation history
   |-- Update analytics
   |
   v
Enterprise Web Application
   |
   |-- Organization dashboard
   |-- API service catalog
   |-- Execution history
   |-- Contract violations
   |-- Quality metrics
```

## 6.6 Database Design

Primary entities:

| Entity | Purpose |
|---|---|
| organizations | Tenant accounts |
| users | User accounts |
| organization_memberships | User-to-organization relationship |
| api_tokens | CLI authentication |
| projects | Engineering projects |
| api_services | Registered APIs |
| environments | Development, staging, production |
| api_spec_versions | Immutable OpenAPI versions |
| ci_integrations | CI metadata and configuration |
| executions | CI execution records |
| execution_results | Individual test results |
| assertion_results | Assertion outcomes |
| contract_violations | Normalized violation records |
| execution_artifacts | Report and artifact references |
| outbox_events | Reliable asynchronous processing |

### Important data constraints

- Use UUID primary keys.
- Store timestamps in UTC.
- Use JSONB for flexible metadata.
- Use tenant-aware foreign keys.
- Use PostgreSQL Row-Level Security as defense in depth.
- Store specification content hashes.
- Keep specification versions immutable.
- Store large artifacts in object storage.
- Keep credentials and sensitive payload data out of execution reports.

### Specification identity

A specification version is identified by:

```text
organization_id
+ service_id
+ canonical_content_hash
```

The server must calculate and verify the hash.

Preserve original document bytes when exact source fidelity is required. Use deterministic canonicalization for semantic comparison and hashing, with the algorithm version recorded.

### Execution identity

Executions must be separate from API service identity.

An API service can have many executions across:

- Projects.
- Branches.
- Commits.
- Environments.
- CI pipelines.
- Time periods.

Use an idempotency key to prevent duplicate logical uploads.

## 6.7 Background Processing

Use a PostgreSQL outbox pattern initially.

Ingestion transaction:

1. Validate request.
2. Persist execution.
3. Persist an outbox event.
4. Commit transaction.
5. Background worker processes the event.
6. Normalize and persist findings.
7. Update execution status.

The worker must be idempotent so that processing the same event again does not create duplicate findings.

A separate message broker is not required for MVP.

## 6.8 Initial API Endpoints

Base path: `/api/v1`

### Projects

```http
POST   /projects
GET    /projects
GET    /projects/{projectId}
PATCH  /projects/{projectId}
```

### API services

```http
POST   /projects/{projectId}/services
GET    /projects/{projectId}/services
GET    /services/{serviceId}
PATCH  /services/{serviceId}
```

### Specification versions

```http
POST   /services/{serviceId}/spec-versions
GET    /services/{serviceId}/spec-versions
GET    /services/{serviceId}/spec-versions/{versionId}
```

### Executions

```http
POST   /services/{serviceId}/executions
GET    /executions/{executionId}
GET    /services/{serviceId}/executions
GET    /executions/{executionId}/violations
```

### Quality and violations

```http
GET    /services/{serviceId}/quality
GET    /services/{serviceId}/violations
GET    /violations/{violationId}
```

### Operational endpoints

```http
GET    /health
GET    /ready
GET    /api/v1
```

## 6.9 Specification Upload

Example request:

```http
POST /api/v1/services/{serviceId}/spec-versions
Authorization: Bearer <token>
```

```json
{
  "format": "openapi",
  "openapiVersion": "3.1.0",
  "contentHash": "sha256:...",
  "source": {
    "repository": "https://github.com/acme/payments",
    "branch": "main",
    "commit": "abc123",
    "path": "openapi.yaml"
  },
  "document": "..."
}
```

Expected behavior:

- Validate document.
- Calculate content hash.
- Verify the supplied hash.
- Find an existing matching version.
- Return the existing version when content is identical.
- Otherwise create an immutable specification version.

## 6.10 Execution Upload

Example request:

```http
POST /api/v1/services/{serviceId}/executions
Authorization: Bearer <token>
Idempotency-Key: <unique-key>
```

```json
{
  "schemaVersion": "1.0",
  "externalExecutionId": "github-run-12345",
  "environment": "staging",
  "specification": {
    "contentHash": "sha256:..."
  },
  "source": {
    "provider": "github-actions",
    "repository": "acme/payments",
    "branch": "main",
    "commit": "abc123",
    "buildUrl": "https://github.com/acme/payments/actions/runs/12345"
  },
  "tool": {
    "name": "api-workbench",
    "version": "0.3.0",
    "conformanceEngineVersion": "1.0.0"
  },
  "execution": {
    "status": "completed",
    "startedAt": "2026-11-14T10:00:00Z",
    "finishedAt": "2026-11-14T10:01:30Z"
  },
  "results": []
}
```

Expected response:

```http
202 Accepted
```

```json
{
  "executionId": "uuid",
  "status": "queued",
  "statusUrl": "/api/v1/executions/uuid"
}
```

The full execution result schema must be defined in the public OpenAPI contract before CLI implementation.

## 6.11 Standard Error Format

```json
{
  "error": {
    "code": "SPEC_VERSION_NOT_FOUND",
    "message": "The referenced specification version was not found.",
    "requestId": "request-uuid",
    "details": {}
  }
}
```

Initial HTTP status handling:

| Status | Meaning |
|---|---|
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Insufficient permissions |
| 404 | Resource not found |
| 409 | Idempotency conflict |
| 413 | Payload too large |
| 422 | Semantic validation failure |
| 429 | Rate limit exceeded |
| 500 | Internal server error |
| 503 | Temporarily unavailable |

---

# 7. CLI Integration Requirements

The CLI remains responsible for executing API tests and validating contracts.

The server is responsible for collecting and analyzing results.

## 7.1 Configuration

Environment variables:

```bash
API_WORKBENCH_SERVER_URL=https://app.apiworkbench.com
API_WORKBENCH_TOKEN=...
API_WORKBENCH_PROJECT=payments
API_WORKBENCH_SERVICE=payment-api
API_WORKBENCH_ENVIRONMENT=staging
```

## 7.2 Proposed Commands

```bash
api-workbench server login \
  --url https://app.apiworkbench.com \
  --token "$API_WORKBENCH_TOKEN"
```

Execution and upload:

```bash
api-workbench run \
  --spec ./openapi.yaml \
  --environment staging \
  --scenario ./scenarios/payments.yaml \
  --upload \
  --project payments \
  --service payment-api
```

Separate upload command:

```bash
api-workbench upload ./reports/execution.json
```

## 7.3 CLI Behavior

- CLI must work without an enterprise server.
- Local reports must continue to work.
- Upload must be optional.
- Failed uploads should be retryable.
- Test results and upload results must be separate.
- Upload failure must not hide an actual test failure.
- By default, a passing test should remain passing if optional upload fails.
- `--upload-required` should make an upload failure fail the CI step.
- CLI should retain a local report for recovery.

---

# 8. Deployment Architecture

## 8.1 SaaS

Initial logical deployment:

```text
Internet
   |
   v
Reverse Proxy / Load Balancer
   |
   v
FastAPI Application
   |
   +------ PostgreSQL
   |
   +------ Object Storage
   |
   +------ Background Worker
   |
   +------ React Web Application
```

Requirements:

- TLS.
- Managed PostgreSQL.
- Object storage.
- Application monitoring.
- Database backups.
- Secure secret management.
- Automated deployment.

## 8.2 Self-Hosted

Initial customer-hosted deployment:

```text
Customer Infrastructure
   |
   +-- Docker Compose
         |
         +-- Web Application
         +-- FastAPI Backend
         +-- Background Worker
         +-- PostgreSQL
         +-- S3-compatible storage
```

Requirements:

- Docker Compose deployment.
- Environment-based configuration.
- Database migrations.
- Health checks.
- Backup/restore documentation.
- Upgrade documentation.
- No mandatory dependency on the SaaS control plane.

Helm/Kubernetes support is deferred until validated customer demand exists.

---

# 9. MVP Scope and Prioritization

## 9.1 MVP Must Have

- Organization management.
- Project management.
- API service catalog.
- API token authentication.
- OpenAPI specification upload.
- Immutable specification history.
- CLI execution ingestion.
- Idempotent uploads.
- Execution history.
- Contract violation normalization.
- Stable violation fingerprints.
- Organization dashboard.
- API service dashboard.
- Violation list and detail.
- Docker-based deployment.
- Tenant isolation.
- Automated tests.

## 9.2 MVP Should Have

- Environment management.
- Git metadata.
- CI build links.
- Execution artifact storage.
- Basic quality metrics.
- Basic audit logging.
- Self-hosted deployment instructions.

## 9.3 Deferred

- SAML/OIDC/enterprise SSO.
- Advanced RBAC and resource-level permissions.
- Multiple ingestion clients.
- Postman or other testing tool integrations.
- AI-generated explanations.
- AI-driven root-cause analysis.
- Breaking-change policy enforcement.
- Advanced specification diff visualization.
- Cross-service dependency mapping.
- Advanced analytics warehouse.
- Kafka or distributed event streaming.
- Kubernetes/Helm deployment.
- Billing and subscription management.
- Marketplace integrations.

---

# 10. MVP Implementation Plan and Task Checklist

The implementation should proceed in phases. Each phase should produce a working, testable increment.

## Phase 0 — Product Foundation and Contract Definition

**Goal:** Establish the public CLI/server integration contract and development foundations.

### Product and architecture

- [ ] Confirm commercial product name and initial positioning.
- [ ] Confirm SaaS and self-hosted deployment requirements.
- [ ] Confirm initial organization roles.
- [ ] Finalize MVP functional requirements.
- [ ] Finalize public/private repository boundaries.
- [ ] Define CLI/server compatibility policy.
- [ ] Define API versioning strategy.

### Integration contract

- [ ] Create `contracts/enterprise/v1/openapi.yaml` in the public repository.
- [ ] Define standard error response format.
- [ ] Define authentication requirements.
- [ ] Define specification upload request/response.
- [ ] Define execution upload request/response.
- [ ] Define execution status response.
- [ ] Define violation/result schema.
- [ ] Define idempotency behavior.
- [ ] Define payload size limits.
- [ ] Add contract examples.
- [ ] Add contract validation to CI.
- [ ] Publish the initial contract version.

### Development foundations

- [ ] Create private `api-workbench-enterprise` repository.
- [ ] Establish backend/frontend project structure.
- [ ] Add README and architecture documentation.
- [ ] Configure linting and formatting.
- [ ] Configure unit-test framework.
- [ ] Configure GitHub Actions.
- [ ] Add development Docker Compose configuration.

**Phase completion criteria:**

The public API contract is published, the private repository is initialized, and the team can run the backend and frontend locally.

## Phase 1 — Backend Foundation and Multi-Tenancy

**Goal:** Build a secure enterprise backend with organization, project, and API service management.

### Backend

- [ ] Initialize FastAPI application.
- [ ] Configure application settings.
- [ ] Configure PostgreSQL connection.
- [ ] Configure SQLAlchemy.
- [ ] Configure Alembic migrations.
- [ ] Add structured logging.
- [ ] Add request ID middleware.
- [ ] Implement health endpoint.
- [ ] Implement readiness endpoint.
- [ ] Add centralized exception handling.
- [ ] Implement standard API error responses.

### Database

- [ ] Create organizations table.
- [ ] Create users table.
- [ ] Create organization memberships table.
- [ ] Create API tokens table.
- [ ] Create projects table.
- [ ] Create API services table.
- [ ] Create environments table.
- [ ] Add tenant-aware foreign keys.
- [ ] Add indexes for organization-scoped queries.
- [ ] Implement PostgreSQL RLS policies.
- [ ] Add database migration tests.

### Authentication and authorization

- [ ] Implement API token generation.
- [ ] Hash tokens before database storage.
- [ ] Implement token authentication middleware/dependency.
- [ ] Implement token revocation.
- [ ] Implement token expiration.
- [ ] Implement organization-scoped authorization.
- [ ] Implement Owner/Admin/Viewer roles.
- [ ] Add authentication tests.
- [ ] Add cross-tenant isolation tests.

### Project and catalog APIs

- [ ] Implement organization creation.
- [ ] Implement project creation.
- [ ] Implement project listing.
- [ ] Implement project update.
- [ ] Implement API service registration.
- [ ] Implement API service listing.
- [ ] Implement API service detail.
- [ ] Implement environment management.
- [ ] Add pagination and filtering.

**Phase completion criteria:**

An authenticated organization can create projects, register API services, manage tokens, and access only its own resources.

## Phase 2 — Specification Catalog and CLI Ingestion

**Goal:** Connect the existing open-source CLI to the enterprise backend.

### Specification management

- [ ] Create API specification versions table.
- [ ] Define canonicalization strategy.
- [ ] Implement server-side SHA-256 calculation.
- [ ] Validate uploaded OpenAPI documents.
- [ ] Implement specification upload endpoint.
- [ ] Implement immutable version storage.
- [ ] Prevent duplicate versions for identical content.
- [ ] Store Git repository metadata.
- [ ] Store branch and commit information.
- [ ] Implement specification version listing.
- [ ] Implement specification retrieval.
- [ ] Add specification upload tests.

### Execution ingestion

- [ ] Create executions table.
- [ ] Create execution results table.
- [ ] Create assertion results table.
- [ ] Create execution artifacts table.
- [ ] Create outbox events table.
- [ ] Define execution payload validation.
- [ ] Implement execution ingestion endpoint.
- [ ] Implement idempotency key handling.
- [ ] Validate specification version references.
- [ ] Persist CI metadata.
- [ ] Return HTTP 202 for accepted uploads.
- [ ] Implement execution status endpoint.
- [ ] Implement execution history endpoint.
- [ ] Add ingestion integration tests.

### Background processing

- [ ] Implement outbox event creation.
- [ ] Implement background worker.
- [ ] Implement retry behavior.
- [ ] Implement failed-event handling.
- [ ] Ensure worker processing is idempotent.
- [ ] Update execution status after processing.
- [ ] Add worker recovery tests.

### CLI integration

- [ ] Implement enterprise server configuration.
- [ ] Implement token-based CLI authentication.
- [ ] Implement specification upload client.
- [ ] Implement execution report serialization.
- [ ] Implement execution upload client.
- [ ] Implement upload retry behavior.
- [ ] Add `--upload` support to execution command.
- [ ] Add `--upload-required` option.
- [ ] Add standalone report upload command.
- [ ] Preserve local reports after upload failures.
- [ ] Add CLI/server compatibility checks.
- [ ] Add CLI integration tests against a local enterprise server.

**Phase completion criteria:**

A CI pipeline can execute API Workbench, upload its specification and execution results, and retrieve the resulting execution from the enterprise server.

## Phase 3 — Contract Intelligence

**Goal:** Turn raw execution findings into persistent, searchable API quality intelligence.

### Violation processing

- [ ] Create contract violations table.
- [ ] Define initial violation taxonomy.
- [ ] Implement violation normalization.
- [ ] Define stable operation identity.
- [ ] Implement deterministic fingerprints.
- [ ] Version the fingerprint algorithm.
- [ ] Persist expected and actual values safely.
- [ ] Redact sensitive values.
- [ ] Associate violations with executions.
- [ ] Associate violations with specification versions.
- [ ] Implement occurrence tracking.
- [ ] Track first-seen and last-seen timestamps.
- [ ] Classify new and recurring violations.
- [ ] Implement safe resolution detection.
- [ ] Add violation processing tests.

### Quality analytics

- [ ] Implement service-level quality summary.
- [ ] Implement organization-level quality summary.
- [ ] Count active violations.
- [ ] Count new violations.
- [ ] Count recurring violations.
- [ ] Aggregate findings by rule ID.
- [ ] Aggregate findings by operation.
- [ ] Aggregate findings by environment.
- [ ] Add date-range filtering.
- [ ] Add execution trend queries.
- [ ] Add analytics integration tests.

### Specification drift

- [ ] Identify specification versions associated with executions.
- [ ] Compare specification content hashes.
- [ ] Define structural OpenAPI comparison approach.
- [ ] Identify changed operations.
- [ ] Identify added and removed operations.
- [ ] Identify changed request/response schemas.
- [ ] Identify potentially breaking changes.
- [ ] Store comparison results.

Note: Advanced breaking-change classification can be delivered after the initial contract violation workflow.

**Phase completion criteria:**

The platform can identify the same violation across multiple executions, distinguish new and recurring findings, and report API quality metrics.

## Phase 4 — Enterprise Web Application

**Goal:** Deliver a usable web interface for engineering teams and organization administrators.

### Frontend foundation

- [ ] Initialize React + TypeScript + Vite.
- [ ] Configure routing.
- [ ] Configure API client.
- [ ] Configure TanStack Query.
- [ ] Implement application layout.
- [ ] Implement authentication flow.
- [ ] Implement organization selection.
- [ ] Implement error handling.
- [ ] Implement loading and empty states.
- [ ] Implement shared table and filter components.

### Organization and project management

- [ ] Build organization overview.
- [ ] Build project list.
- [ ] Build project detail.
- [ ] Build project creation form.
- [ ] Build API service list.
- [ ] Build API service registration form.
- [ ] Build API service detail.
- [ ] Build API token management screen.
- [ ] Build environment management screen.

### Quality dashboards

- [ ] Build organization quality dashboard.
- [ ] Display total API services.
- [ ] Display execution counts.
- [ ] Display active violations.
- [ ] Display new violations.
- [ ] Display recent activity.
- [ ] Build API service quality dashboard.
- [ ] Display execution history.
- [ ] Display specification versions.
- [ ] Display quality trends.

### Violation management

- [ ] Build violation list.
- [ ] Add severity filters.
- [ ] Add service filters.
- [ ] Add environment filters.
- [ ] Add rule filters.
- [ ] Add date filters.
- [ ] Build violation detail.
- [ ] Display first-seen and last-seen.
- [ ] Display occurrence count.
- [ ] Link violations to related executions.
- [ ] Link violations to specification versions.

### Execution detail

- [ ] Build execution detail page.
- [ ] Display Git commit information.
- [ ] Display CI build link.
- [ ] Display execution summary.
- [ ] Display test results.
- [ ] Display contract violations.
- [ ] Display specification version.
- [ ] Add pagination for large result sets.

**Phase completion criteria:**

An organization administrator can view API services and quality metrics, while developers can inspect executions and investigate contract violations.

## Phase 5 — Security, Deployment and MVP Release

**Goal:** Make the product suitable for initial design partners and controlled enterprise use.

### Security and reliability

- [ ] Review authentication and authorization.
- [ ] Validate tenant isolation.
- [ ] Test PostgreSQL RLS policies.
- [ ] Implement request rate limiting.
- [ ] Implement payload size limits.
- [ ] Review token storage and revocation.
- [ ] Review sensitive data redaction.
- [ ] Implement audit logging for critical actions.
- [ ] Implement database backup procedures.
- [ ] Test database restore procedures.
- [ ] Add worker failure recovery.
- [ ] Add ingestion monitoring.
- [ ] Add application error monitoring.
- [ ] Perform dependency vulnerability scanning.

### Deployment

- [ ] Create production Docker images.
- [ ] Create production Docker Compose configuration.
- [ ] Configure environment-based secrets.
- [ ] Configure PostgreSQL persistence.
- [ ] Configure object storage.
- [ ] Configure reverse proxy and TLS.
- [ ] Configure health checks.
- [ ] Document database migrations.
- [ ] Document installation.
- [ ] Document upgrades.
- [ ] Document backup and restore.
- [ ] Test a clean self-hosted installation.

### End-to-end testing

- [ ] Create a dedicated test organization.
- [ ] Create a test project and API service.
- [ ] Publish a test OpenAPI specification.
- [ ] Run API Workbench CLI against a test API.
- [ ] Upload specification from CI.
- [ ] Upload execution results from CI.
- [ ] Verify execution persistence.
- [ ] Verify contract violation processing.
- [ ] Verify recurring violation detection.
- [ ] Verify dashboard metrics.
- [ ] Verify idempotent re-upload.
- [ ] Verify tenant isolation.
- [ ] Verify behavior during temporary server failure.
- [ ] Verify local report recovery.

### Release readiness

- [ ] Freeze MVP scope.
- [ ] Complete critical bug fixes.
- [ ] Complete API documentation.
- [ ] Complete CLI integration documentation.
- [ ] Complete deployment documentation.
- [ ] Prepare demo environment.
- [ ] Prepare sample organization and API data.
- [ ] Conduct internal acceptance testing.
- [ ] Select initial design partners.
- [ ] Release MVP.

**Phase completion criteria:**

A customer can deploy or access the enterprise platform, configure the CLI, collect API execution results, and investigate contract violations through the web application.

---

# 11. Acceptance Criteria

The MVP is considered functionally complete when the following end-to-end workflow succeeds.

## Primary acceptance scenario

1. An organization is created.
2. An administrator creates a project.
3. An administrator registers an API service.
4. An API token is generated.
5. A developer configures the API Workbench CLI.
6. CI executes API scenarios.
7. The CLI validates API responses against the OpenAPI specification.
8. The CLI uploads the specification.
9. The CLI uploads the execution report.
10. The server accepts and processes the execution.
11. The server identifies contract violations.
12. The server associates findings with the exact specification version.
13. The organization dashboard displays the execution.
14. The service dashboard displays contract quality metrics.
15. A developer can inspect an individual violation.
16. A subsequent execution containing the same violation increments its occurrence count rather than creating an unrelated finding.
17. Re-uploading the same logical execution does not create duplicates.
18. A different organization cannot access any of these resources.

## Secondary acceptance scenario: Dogfooding

API Workbench Enterprise must use API Workbench to test its own API.

Workflow:

1. Publish the enterprise server's OpenAPI contract in the public repository.
2. Run the CLI against a local enterprise server.
3. Validate request and response schemas.
4. Execute scenarios for authentication, project creation, specification upload, and execution ingestion.
5. Validate idempotency and error handling.
6. Upload the test execution to a dedicated test organization.
7. Display the enterprise server's own API quality results in its dashboard.

This provides a continuous conformance test for the product's own public API.

---

# 12. Testing Strategy

Use multiple complementary testing layers.

| Layer | Responsibility | Primary Tool |
|---|---|---|
| Unit tests | Business logic and validation | pytest |
| Backend integration | API, database, and worker behavior | pytest |
| Contract tests | OpenAPI request/response conformance | API Workbench CLI |
| Scenario tests | End-to-end API workflows | API Workbench CLI |
| Frontend tests | UI behavior | Vitest / React Testing Library |
| E2E tests | Browser workflows | Playwright |
| Security tests | Authorization and tenant isolation | Automated integration tests |

Important distinction:

OpenAPI schema validation does not prove business semantics.

The test suite must explicitly cover:

- Authentication.
- Authorization.
- Tenant isolation.
- Idempotency.
- Persistence.
- Background processing.
- Retry behavior.
- Error handling.
- Execution lifecycle.

---

# 13. Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Product looks like another API testing tool | Weak differentiation | Focus on organization-wide API quality intelligence |
| Insufficient customer demand | Commercial risk | Validate with design partners before expanding scope |
| CLI/server contract changes | Compatibility issues | Public, versioned OpenAPI contract |
| Large execution payloads | Performance and storage costs | Payload limits and object storage |
| Duplicate execution uploads | Incorrect analytics | Idempotency keys |
| Unstable violation identity | Misleading trends | Deterministic fingerprints |
| Sensitive test data uploaded | Security risk | Redaction and data minimization |
| Cross-tenant data exposure | Critical security risk | Tenant-aware constraints, authorization and RLS |
| Self-hosted complexity | Slow customer onboarding | Docker Compose first |
| Premature infrastructure complexity | Increased cost and development time | Modular monolith and PostgreSQL initially |

---

# 14. Future Product Roadmap

After the MVP is validated with real customers:

## Phase 2 — Advanced API Quality Intelligence

- Specification diff visualization.
- Breaking-change detection.
- API quality regression analysis.
- Team-level quality metrics.
- Release-to-release comparison.
- Violation trends across environments.
- API quality policies and thresholds.

## Phase 3 — Enterprise Governance

- OIDC and SAML SSO.
- Advanced RBAC.
- Organization-wide API standards.
- API ownership and lifecycle governance.
- Approval workflows.
- Audit and compliance reporting.
- Enterprise retention policies.

## Phase 4 — Advanced Intelligence

- AI-assisted violation explanations.
- Root-cause suggestions.
- Suggested specification corrections.
- Cross-service quality patterns.
- Risk-based release insights.
- API dependency intelligence.

These capabilities should be prioritized based on actual customer feedback rather than implemented speculatively.

---

# 15. Open Decisions

The following decisions should be resolved before or during implementation.

| Decision | Initial Recommendation | Status |
|---|---|---|
| Commercial server stack | FastAPI + React + PostgreSQL | Proposed |
| Repository separation | Separate private enterprise repository | Selected |
| Public integration contract | OpenAPI in public repository | Recommended |
| Deployment | SaaS + self-hosted | Selected |
| Specification storage | Git source of truth + immutable server copies | Selected |
| Initial intelligence | Contract violations and specification drift | Selected |
| Initial ingestion client | CLI only | Selected |
| Processing architecture | Modular monolith + PostgreSQL outbox | Recommended |
| Initial authentication | Organization API tokens | Recommended |
| Initial deployment | Docker Compose | Recommended |
| OpenAPI support | OpenAPI 3.x | Proposed |
| Pricing model | SaaS subscription + self-hosted licensing | To validate |
| Customer data retention | Configurable policy | To define |
| Maximum upload size | Configurable limit | To define |
| First customer segment | Enterprise engineering teams | To validate |

---

# 16. Recommended Immediate Next Steps

The most important next step is not building the dashboard. It is establishing a stable integration contract between the existing CLI and the commercial server.

Recommended sequence:

1. Finalize the public OpenAPI ingestion contract.
2. Define the exact execution report schema produced by the CLI.
3. Create the private enterprise repository.
4. Implement organization, project, and service management.
5. Implement specification and execution ingestion.
6. Validate the complete workflow using the CLI.
7. Implement violation tracking and analytics.
8. Build the dashboard around real ingestion data.

**The first meaningful MVP milestone:** A CI pipeline runs API Workbench, uploads an execution to API Workbench Enterprise, and the resulting contract violations are visible in the enterprise dashboard.

This milestone proves the core product value before investing heavily in UI, analytics, and enterprise administration features.
