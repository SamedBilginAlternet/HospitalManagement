# Roadmap: HospitalManagement

## Overview

This roadmap builds a Java 21 microservices hospital management system from foundation to full portfolio-ready state. Phases follow the natural dependency order of the domain: infrastructure first, then the core Patient entity, then Staff (needed before appointments), then Appointments (which need both patients and doctors), then Billing (event-driven off appointments), and finally the API Gateway and Security layer that stitches all services together behind a single authenticated entry point. The testing pyramid — unit, integration, contract, and E2E — is established as a pattern in Phase 2 and maintained through every subsequent service phase.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Infrastructure Foundation** - Docker Compose dev environment and atomic commit discipline established
- [ ] **Phase 2: Patient Service** - Core patient CRUD with full testing pyramid pattern established
- [ ] **Phase 3: Doctor/Staff Service** - Staff profiles, departments, and shift management with tests
- [ ] **Phase 4: Appointment Service** - Booking, conflict detection, availability, and history with tests
- [ ] **Phase 5: Billing Service** - Event-driven invoicing via RabbitMQ and invoice management with tests
- [ ] **Phase 6: API Gateway and Security** - JWT auth, Spring Cloud Gateway routing, and cross-service contract/E2E tests

## Phase Details

### Phase 1: Infrastructure Foundation
**Goal**: The local development environment runs all backing services and the project commits follow a clean, atomic history discipline
**Depends on**: Nothing (first phase)
**Requirements**: INFRA-01, INFRA-04
**Success Criteria** (what must be TRUE):
  1. Running `docker compose up` starts PostgreSQL instances (one per service), Redis, and RabbitMQ with no manual steps
  2. All containers pass health checks and are reachable from the host machine
  3. Each discrete feature or step results in one atomic git commit (verified by git log showing clean history)
**Plans**: 3 plans
Plans:
- [ ] 01-01-PLAN.md — Repo hygiene and atomic-commit discipline documentation (.gitignore, .gitattributes, README.md, COMMIT_DISCIPLINE.md)
- [ ] 01-02-PLAN.md — Maven multi-module mono-repo with parent POM, wrapper, and 5 Spring Boot service skeletons
- [ ] 01-03-PLAN.md — docker-compose.yml for 4 PostgreSQL + Redis + RabbitMQ with health checks, volumes, and hospital-network

### Phase 2: Patient Service
**Goal**: A working Patient Service that handles patient profile CRUD and establishes the full testing pyramid pattern for all subsequent services
**Depends on**: Phase 1
**Requirements**: PAT-01, PAT-02, TEST-01, TEST-02
**Success Criteria** (what must be TRUE):
  1. A caller can POST to create a patient profile (name, DOB, contact info, blood type) and receive a 201 with the created resource
  2. A caller can GET a patient by ID and receive the full profile, or 404 if not found
  3. Every @Service class in Patient Service has passing JUnit 5 + Mockito unit tests with repositories mocked
  4. The Patient repository layer has passing Testcontainers integration tests running against a real PostgreSQL container
**Plans**: TBD

### Phase 3: Doctor/Staff Service
**Goal**: Staff profiles, departments, and shift schedules are fully manageable by admins, with the same testing pattern applied
**Depends on**: Phase 1
**Requirements**: STAFF-01, STAFF-02, STAFF-03, STAFF-04, STAFF-05, STAFF-06, STAFF-07
**Success Criteria** (what must be TRUE):
  1. An admin can create a doctor profile with name, specialization, department, and license number
  2. Any caller can retrieve a doctor profile by ID
  3. An admin can create departments, assign staff to them, and define weekly shift schedules per staff member
  4. An admin can update doctor credentials and deactivate a departed staff member
  5. Staff Service has passing unit tests for all @Service classes and Testcontainers integration tests for the repository layer
**Plans**: TBD

### Phase 4: Appointment Service
**Goal**: Patients and staff can book, cancel, reschedule, and query appointments with conflict detection enforced
**Depends on**: Phase 2, Phase 3
**Requirements**: APPT-01, APPT-02, APPT-03, APPT-04, APPT-05, APPT-06, APPT-07
**Success Criteria** (what must be TRUE):
  1. A patient can book an appointment with a doctor for an available time slot and receive a confirmation
  2. A booking attempt for a conflicting time slot is rejected with a meaningful error response
  3. A patient or staff member can cancel an existing appointment
  4. A patient or staff member can reschedule an appointment to a new available slot
  5. Staff can define doctor availability slots and any caller can query availability for a date range
  6. Appointment Service has passing unit tests for all @Service classes and Testcontainers integration tests for the repository layer
**Plans**: TBD

### Phase 5: Billing Service
**Goal**: Invoices are automatically created from appointment booking events and staff can manage invoice payment status
**Depends on**: Phase 4
**Requirements**: BILL-01, BILL-02, BILL-03, BILL-04
**Success Criteria** (what must be TRUE):
  1. When an appointment is booked, a RabbitMQ event triggers automatic invoice creation in the Billing Service without manual intervention
  2. A caller can retrieve all invoices for a given patient
  3. Staff can update an invoice status to paid, unpaid, or partial
  4. A caller can export an invoice as a PDF download
  5. Billing Service has passing unit tests for all @Service classes and Testcontainers integration tests for the repository layer
**Plans**: TBD

### Phase 6: API Gateway and Security
**Goal**: All services are accessible through a single authenticated entry point with JWT validation, and the full cross-service contract and E2E test suite passes
**Depends on**: Phase 5
**Requirements**: INFRA-02, INFRA-03, TEST-03, TEST-04
**Success Criteria** (what must be TRUE):
  1. All client traffic routes through Spring Cloud Gateway to the correct downstream service with no direct service exposure required
  2. A login endpoint issues a JWT token; all service routes reject requests without a valid JWT with 401
  3. Each service has Spring Cloud Contract stubs (producer side) and consumer tests that fail when the API contract is violated
  4. Each service has RestAssured functional API tests covering main HTTP scenarios (happy path, error cases, auth failure)
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 → 6

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Infrastructure Foundation | 0/3 | Not started | - |
| 2. Patient Service | 0/TBD | Not started | - |
| 3. Doctor/Staff Service | 0/TBD | Not started | - |
| 4. Appointment Service | 0/TBD | Not started | - |
| 5. Billing Service | 0/TBD | Not started | - |
| 6. API Gateway and Security | 0/TBD | Not started | - |
