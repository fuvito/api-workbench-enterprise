# API Workbench Enterprise — Claude Context

## Project

Commercial API quality intelligence platform. Collects API test and contract-validation results from CI/CD pipelines and surfaces organization-wide visibility into API quality, specification compliance, and contract drift over time.

This is the **private enterprise repository**. The companion open-source CLI/desktop project (`api-workbench`) is a separate public repository.

Current state: **Phase 0 — foundation setup**. No application code exists yet.

## The two purposes of Clear Signal

- **Contract Validation**: making sure a working agreement is not broken, in both directions. **Using** endpoints (also third-party ones): can I still use them as before? **Serving** endpoints: will a change break a consumer? **A spec is not required.** It helps, but tests run against a non-production environment catch problems early without one.
- **Spec Conformance**: does the implementation behave as the spec says, with no drift? **Serving** endpoints: I have a spec and my implementation must match it. **Using** endpoints: does the API I rely on match its published spec, so I catch problems early?

The official names are **Contract Validation** and **Spec Conformance** (owner, 2026-11-30). "API" in front is implied and not needed. Do not write "Spec Conformance Testing" or "Conformance Check" as the name of the purpose; names of pages, commands and buttons are unchanged until the owner decides otherwise.

A missing spec: in Contract Validation (scenarios and requests outside a Spec Conformance check) it is **information**, never a warning or failure. Where a spec is needed or named (a Spec Conformance check, or a spec that was asked for) and it does not exist, it is a **problem**.

Both purposes are equal. Documentation, UI text, the website, courses and proposals must not shrink the product to spec conformance, and must not present a spec as a requirement for Contract Validation. Say honestly how far a check reaches: without a spec, only what the tests assert is checked, and only the consumer needs those tests cover are protected. Do not use "contract testing" alone (it suggests Pact-style consumer-driven testing); use the two terms above.

## Architecture

**Modular monolith.** Do not propose microservices for MVP scope.

| Layer | Technology |
|---|---|
| Backend | Python 3.12+ · FastAPI |
| ORM / Migrations | SQLAlchemy · Alembic |
| Database | PostgreSQL |
| Object storage | S3-compatible (MinIO locally) |
| Frontend | React · TypeScript · Vite · TanStack Query |
| Deployment | Docker · Docker Compose |
| CI | GitHub Actions |

## Repository layout (target)

```
api-workbench-enterprise/
├── backend/
│   ├── app/
│   │   ├── api/           # FastAPI routers and request/response schemas
│   │   ├── identity/      # Auth, tokens
│   │   ├── organizations/ # Org and membership management
│   │   ├── projects/
│   │   ├── catalog/       # API service catalog
│   │   ├── specifications/# OpenAPI version storage
│   │   ├── ingestion/     # CLI execution ingestion
│   │   ├── executions/    # Execution lifecycle
│   │   ├── conformance/   # Violation normalization and fingerprints
│   │   ├── analytics/     # Quality metrics
│   │   ├── artifacts/     # Report and spec storage
│   │   └── audit/
│   ├── tests/
│   └── migrations/        # Alembic
├── frontend/
├── deployments/           # Docker Compose, configs
├── scripts/
└── docs/
```

## Key design constraints

**Multi-tenancy:** Every resource belongs to an organization. Tenant isolation is enforced at the application layer AND via PostgreSQL Row-Level Security. Never expose one org's data to another — this is a critical security requirement.

**Database:**
- UUID primary keys everywhere.
- Timestamps stored in UTC.
- JSONB for flexible metadata fields.
- Tenant-aware foreign keys (all rows carry `organization_id`).

**Specification storage:**
- Server independently calculates and verifies content hashes (SHA-256).
- Identical content for the same service must not create duplicate versions.
- Specification versions are immutable once created.
- Fingerprint = `organization_id + service_id + canonical_content_hash`.

**Execution ingestion:**
- Idempotency key required. Duplicate uploads must be detected and return the existing execution.
- Ingestion returns HTTP 202. Processing is asynchronous via PostgreSQL outbox pattern.
- Background worker must be idempotent (safe to re-run on same event).

**Contract violations:**
- Stable fingerprint = `service_id + rule_id + operation_identity + normalized_location + expected_type + actual_type`.
- Fingerprint algorithm is versioned.
- Track first-seen, last-seen, and occurrence count.
- Classify findings as: new, recurring, previously observed, resolved.

**API:**
- Base path: `/api/v1`
- Breaking changes require `/api/v2`
- Error format: `{ "error": { "code": "...", "message": "...", "requestId": "...", "details": {} } }`

**Security:**
- API tokens hashed at rest (never stored plaintext).
- Tokens are org-scoped and revocable.
- Sensitive headers and credentials must be redacted before storage.
- Full request/response bodies must not be stored by default.
- Production secrets never committed to source control.

## Testing

| Layer | Tool |
|---|---|
| Backend unit + integration | pytest |
| Contract conformance | API Workbench CLI against local server |
| Frontend | Vitest · React Testing Library |
| E2E | Playwright |

Backend tests must cover: auth, authorization, tenant isolation, idempotency, persistence, background processing, retry behavior, error handling.

## MVP implementation phases

- **Phase 0** — Public integration contract + repo foundation ← current
- **Phase 1** — Backend foundation, multi-tenancy, auth
- **Phase 2** — Specification catalog + CLI ingestion
- **Phase 3** — Contract violation intelligence
- **Phase 4** — Enterprise web application
- **Phase 5** — Security hardening, deployment, MVP release

Full task checklists are in `docs/product requirements 1.0.md`.

## CLI integration

The CLI (`api-workbench`) sends results to this server. The public CLI/server contract lives at:

```
api-workbench/contracts/enterprise/v1/openapi.yaml  (public repo)
```

The enterprise server pins a released version of this contract.

CLI configuration uses environment variables:

```
API_WORKBENCH_SERVER_URL
API_WORKBENCH_TOKEN
API_WORKBENCH_PROJECT
API_WORKBENCH_SERVICE
API_WORKBENCH_ENVIRONMENT
```

## Changelog

Maintain `CHANGELOG.md` at the repo root. Log every major and medium change there — minor fixes and trivial tweaks can be skipped.

Format rules:
- Group entries under a release heading (e.g. `## [0.1.0] — 2026-11-14` or `## [Unreleased]` for work not yet versioned).
- Within each release, use sub-sections as needed (`### Added`, `### Changed`, `### Fixed`, `### Removed`).
- Each entry gets a date if the release heading does not already carry one.
- Keep entries concise — one line per change is enough.

Update `CHANGELOG.md` as part of the same commit that makes the change, not as a separate cleanup step afterward.

## What this product is NOT

- Not an API development client (like Postman/Insomnia).
- Not a generic test reporting platform.
- Not a microservices system (for MVP).
- The CLI does not run inside the enterprise server — it runs in the customer's CI/CD pipeline.
