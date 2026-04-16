# Requirements: HospitalManagement

**Defined:** 2026-04-16
**Core Value:** Demonstrate the full Java microservices testing pyramid in a realistic hospital domain

## v1 Requirements

### Patient Service

- [ ] **PAT-01**: User can create a patient profile (name, DOB, contact info, blood type)
- [ ] **PAT-02**: User can retrieve a patient profile by ID

### Appointment Service

- [ ] **APPT-01**: Patient can book an appointment with a doctor for an available time slot
- [ ] **APPT-02**: System rejects booking when a scheduling conflict is detected
- [ ] **APPT-03**: Patient or staff can cancel an existing appointment
- [ ] **APPT-04**: Patient or staff can reschedule an appointment to a new available slot
- [ ] **APPT-05**: Staff can define doctor availability (available time slots)
- [ ] **APPT-06**: User can query doctor availability for a given date range
- [ ] **APPT-07**: User can view appointment history (past and upcoming) for a patient or doctor

### Doctor/Staff Service

- [ ] **STAFF-01**: Admin can create a doctor profile (name, specialization, department, license number)
- [ ] **STAFF-02**: User can retrieve a doctor profile by ID
- [ ] **STAFF-03**: Admin can create and manage departments
- [ ] **STAFF-04**: Admin can assign staff members to departments
- [ ] **STAFF-05**: Admin can define weekly shift schedules per staff member
- [ ] **STAFF-06**: Admin can update doctor credentials
- [ ] **STAFF-07**: Admin can deactivate a departed staff member

### Billing Service

- [ ] **BILL-01**: System automatically creates an invoice when an appointment is booked (RabbitMQ event from Appointment Service)
- [ ] **BILL-02**: User can retrieve all invoices for a given patient
- [ ] **BILL-03**: Staff can mark an invoice as paid, unpaid, or partial
- [ ] **BILL-04**: User can export an invoice as a PDF

### Infrastructure

- [ ] **INFRA-01**: Docker Compose file spins up PostgreSQL (per-service), Redis, and RabbitMQ for local development
- [ ] **INFRA-02**: Spring Cloud Gateway routes all client traffic to the correct downstream service
- [ ] **INFRA-03**: JWT-based authentication — login endpoint issues tokens; all service routes validate JWT
- [ ] **INFRA-04**: Each implementation step is committed atomically (one commit per feature/step) for clean git history

### Testing

- [ ] **TEST-01**: Every @Service class has unit tests (JUnit 5 + Mockito, repositories mocked)
- [ ] **TEST-02**: Repository layer has integration tests using Testcontainers (real PostgreSQL container)
- [ ] **TEST-03**: Each service defines Spring Cloud Contract stubs (producer) and consumer tests to prevent API drift
- [ ] **TEST-04**: Each service has RestAssured functional API tests covering main HTTP scenarios

## v2 Requirements

### Patient Service

- **PAT-03**: User can update patient profile
- **PAT-04**: User can soft-delete a patient with audit trail
- **PAT-05**: User can record and retrieve patient medical history (diagnoses, medications, allergies)
- **PAT-06**: User can search patients by name, ID, or phone number

### Infrastructure

- **INFRA-05**: Service discovery via Eureka or static config for inter-service calls
- **INFRA-06**: GitHub Actions CI (.github/workflows/maven.yml) runs `./mvnw test` on every push

### Performance

- **PERF-01**: Load testing with JMeter or Gatling for key endpoints

## Out of Scope

| Feature | Reason |
|---------|--------|
| Keycloak / full OIDC | JWT-only auth sufficient for portfolio; Keycloak adds infra complexity without testing value |
| Flutter/React frontend | Backend API-first; frontend deferred indefinitely |
| Kubernetes deployment | Docker Compose sufficient for portfolio scope |
| JMeter/Gatling load tests | Deferred to v2; not core to testing pyramid demo |
| Shared database across services | Violates microservices principle; each service owns its DB |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| INFRA-01 | Phase 1 | Pending |
| INFRA-04 | Phase 1 | Pending |
| PAT-01 | Phase 2 | Pending |
| PAT-02 | Phase 2 | Pending |
| TEST-01 | Phase 2 | Pending |
| TEST-02 | Phase 2 | Pending |
| STAFF-01 | Phase 3 | Pending |
| STAFF-02 | Phase 3 | Pending |
| STAFF-03 | Phase 3 | Pending |
| STAFF-04 | Phase 3 | Pending |
| STAFF-05 | Phase 3 | Pending |
| STAFF-06 | Phase 3 | Pending |
| STAFF-07 | Phase 3 | Pending |
| APPT-01 | Phase 4 | Pending |
| APPT-02 | Phase 4 | Pending |
| APPT-03 | Phase 4 | Pending |
| APPT-04 | Phase 4 | Pending |
| APPT-05 | Phase 4 | Pending |
| APPT-06 | Phase 4 | Pending |
| APPT-07 | Phase 4 | Pending |
| BILL-01 | Phase 5 | Pending |
| BILL-02 | Phase 5 | Pending |
| BILL-03 | Phase 5 | Pending |
| BILL-04 | Phase 5 | Pending |
| INFRA-02 | Phase 6 | Pending |
| INFRA-03 | Phase 6 | Pending |
| TEST-03 | Phase 6 | Pending |
| TEST-04 | Phase 6 | Pending |

**Coverage:**
- v1 requirements: 28 total
- Mapped to phases: 28
- Unmapped: 0 ✓

**Note:** The prior draft listed 24 requirements; the correct count is 28 (PAT: 2, APPT: 7, STAFF: 7, BILL: 4, INFRA: 4, TEST: 4).

---
*Requirements defined: 2026-04-16*
*Last updated: 2026-04-16 after roadmap creation*
