# HospitalManagement

## What This Is

A Java 21 microservices portfolio project demonstrating production-grade architecture for a hospital management system. Built with Spring Boot 3.x and Spring Cloud, it covers patient records, appointment scheduling, staff management, and billing — connected via RabbitMQ events. The primary audience is employers and peers evaluating Java microservices skills.

## Core Value

Demonstrate the full Java microservices testing pyramid — unit, integration, contract, and E2E — in a realistic domain, so every architectural decision can be defended with tests.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Patient Service: CRUD for patient profiles, medical history, and records
- [ ] Appointment Service: booking logic, doctor availability, and scheduling conflict detection
- [ ] Doctor/Staff Service: staff credentials, departments, and shift management
- [ ] Billing Service: event-driven payment processing and invoice generation (triggered by RabbitMQ)
- [ ] API Gateway: Spring Cloud Gateway as single entry point for all client traffic
- [ ] Unit Tests: JUnit 5 + Mockito for all @Service classes (mock repositories)
- [ ] Integration Tests: Testcontainers spinning real PostgreSQL for data layer validation
- [ ] Contract Tests: Spring Cloud Contract to prevent consumer/producer API drift between services
- [ ] Functional API Tests: RestAssured for end-to-end HTTP-level test scenarios
- [ ] Docker Compose: Postgres, Redis, RabbitMQ all containerized for local dev
- [ ] Security: Spring Security with JWT-based authentication on all service endpoints
- [ ] Inter-service messaging: RabbitMQ for async events (appointment booked → billing notified)

### Out of Scope

- Keycloak / full OIDC setup — JWT-only auth is sufficient for portfolio demonstration
- GitHub Actions CI — deferred until core services are working
- Flutter/React frontend — backend-only for now; API-first design
- Performance/load testing (JMeter/Gatling) — deferred to v2
- Kubernetes deployment — Docker Compose is sufficient for portfolio scope

## Context

- **Target stack:** Java 21 (LTS), Spring Boot 3.x, Spring Cloud Gateway, Spring Data JPA, Spring Security
- **Database:** PostgreSQL per service (relational data), Redis for caching availability/sessions
- **Messaging:** RabbitMQ for async communication between services
- **Testing tools:** JUnit 5, Mockito, Testcontainers, Spring Cloud Contract, RestAssured
- **Build:** Maven (mvnw wrapper per service)
- **Repository:** Mono-repo with one directory per service under the root
- **Build order:** Patient Service first (core domain referenced by all other services)

## Constraints

- **Tech Stack**: Java 21 + Spring Boot 3.x — no version downgrade
- **Testing**: Every service must have unit + integration tests before considered "done"
- **Database**: One PostgreSQL database per service (no shared DB between services)
- **Messaging**: RabbitMQ only (not Kafka) — simpler setup for portfolio dev environment
- **Auth**: JWT tokens, no external auth server required to run locally

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| RabbitMQ over Kafka | Simpler local setup; easier to demo without Kafka cluster overhead | — Pending |
| JWT over Keycloak | Reduces infrastructure complexity; auth behavior still fully testable | — Pending |
| Patient Service first | Core entity referenced by Appointment and Billing; unblocks other services | — Pending |
| Spring Cloud Contract | Prevents inter-service API drift without running all services simultaneously | — Pending |
| Mono-repo structure | Easier to demonstrate full system in one GitHub repo; standard for portfolios | — Pending |

---
*Last updated: 2026-04-16 after initialization*
