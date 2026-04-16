# Phase 1: Infrastructure Foundation - Context

**Gathered:** 2026-04-16
**Status:** Ready for planning

<domain>
## Phase Boundary

Set up the complete local development environment: one docker-compose.yml that starts PostgreSQL (one instance per service), Redis, and RabbitMQ with health checks. Establish the mono-repo Maven multi-module project structure. No application code in this phase — just infra and project scaffolding.

</domain>

<decisions>
## Implementation Decisions

### Maven Structure
- Multi-module Maven project: one root `pom.xml` lists all services as modules
- Root POM acts as parent — manages Spring Boot version, Java 21, and common test dependencies in one place
- No shared library module in v1 — each service defines its own models for true microservice isolation
- Services: `patient-service`, `appointment-service`, `staff-service`, `billing-service`, `api-gateway`

### Port Allocation
- **Postgres** (per-service, sequential from 5433, avoiding conflict with host Postgres at 5432):
  - `patient-db`: 5433
  - `staff-db`: 5434
  - `appointment-db`: 5435
  - `billing-db`: 5436
- **Application services** (sequential, gateway at standard 8080):
  - `api-gateway`: 8080
  - `patient-service`: 8081
  - `staff-service`: 8082
  - `appointment-service`: 8083
  - `billing-service`: 8084
- **Infrastructure** (all defaults):
  - Redis: 6379
  - RabbitMQ (AMQP): 5672
  - RabbitMQ Management UI: 15672

### Docker Compose Layout
- Single `docker-compose.yml` at repo root — `docker compose up` just works
- All containers use health checks: `pg_isready` for Postgres, `redis-cli ping` for Redis, RabbitMQ built-in healthcheck
- Named Docker bridge network: `hospital-network`
- Services reference each other by container name (e.g. `patient-db`, `rabbitmq`, `redis`)

### Atomic Commits
- Every discrete implementation step gets its own commit
- No batching of unrelated changes — verified by git log showing clean history (INFRA-04)

### Claude's Discretion
- Exact Postgres image version (use latest stable postgres:16-alpine)
- RabbitMQ image variant (rabbitmq:3-management for built-in UI)
- Redis image variant (redis:7-alpine)
- Root POM Spring Boot version (use 3.2.x latest)
- Maven wrapper generation approach

</decisions>

<canonical_refs>
## Canonical References

No external specs — requirements are fully captured in decisions above.

### Project requirements
- `.planning/REQUIREMENTS.md` — INFRA-01 (Docker Compose), INFRA-04 (atomic commits)
- `.planning/PROJECT.md` — Stack constraints (Java 21, Spring Boot 3.x, Maven)

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- None — greenfield project, no existing code

### Established Patterns
- None yet — this phase establishes the foundational patterns for all subsequent phases

### Integration Points
- Root `pom.xml` will be the entry point for all subsequent service phases
- `docker-compose.yml` health checks will be the dependency contract for all services

</code_context>

<specifics>
## Specific Ideas

- User wants atomic commits per step — this is a hard requirement (INFRA-04), not a preference
- Portfolio-first: `docker compose up` should "just work" for anyone cloning the repo

</specifics>

<deferred>
## Deferred Ideas

- None — discussion stayed within phase scope

</deferred>

---

*Phase: 01-infrastructure-foundation*
*Context gathered: 2026-04-16*
