# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I write the requirement doc for fetching all Appointments? Appointments belong to a Patient (many-to-one via PatientId) and a Doctor (many-to-one via DoctorId). Key properties include Id, PatientId, DoctorId, AppointmentDate, DurationMinutes, and Notes. Any authenticated user can list appointments."
- **Mode:** Natural
- **Skill selected:** `example-skill`
- **Skill applied:** `example-skill`
- **Generated at:** 2026-04-01

## Skill Selection Reasoning

The prompt asks how to write a **requirement document** for a **GetAll** API flow (fetching all Appointments). The `example-skill` is described as: *"Formatting skill for the requirements agent. Defines the exact structure, sections, naming conventions, and content guidelines for requirement documents. Each document covers exactly ONE API flow. Includes per-operation templates with examples for Create, GetById, GetAll, Patch, Put, and Delete."* This is an exact match — the prompt is about producing a requirement document for a GetAll operation, and this skill defines the precise structure, naming, sections, and templates for exactly that kind of document. No other skill was available or relevant.

## Generated Output

# Requirement: Get All Appointments

## 1. Overview

Retrieves a list of all appointments in the system. Any authenticated user can access this endpoint. The response includes appointment details along with references to the associated patient and doctor.

## 2. Domain Entity

### Entity: Appointment
| Property | Type | Required | Constraints | Description |
|----------|------|----------|-------------|-------------|
| Id | Guid | Yes (server-generated if not provided) | — | Unique identifier |
| PatientId | Guid | Yes | Must reference existing Patient | The patient this appointment belongs to |
| DoctorId | Guid | Yes | Must reference existing Doctor | The doctor this appointment is with |
| AppointmentDate | DateTime | Yes | — | Date and time of the appointment |
| DurationMinutes | int | Yes | Must be > 0 | Duration of the appointment in minutes |
| Notes | string | No | — | Optional notes about the appointment |

### Related Entities
- **Patient** (many-to-one via `PatientId`) — Each appointment belongs to one patient. The Patient entity already exists in the codebase.
- **Doctor** (many-to-one via `DoctorId`) — Each appointment is assigned to one doctor. The Doctor entity already exists in the codebase.

## 3. Operation

- **HTTP Method:** GET
- **Route:** `/appointments`
- **Authorization:** Any authenticated user
- **Description:** Retrieves all appointments in the system.

### Business Rules
1. All appointments are returned regardless of which patient or doctor they belong to.
2. The response includes the full details of each appointment.

## 4. API Contract

### Success Response (200 OK - IEnumerable&lt;AppointmentDetailsViewDto&gt;)

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "patientId": "a1b2c3d4-5678-9012-abcd-ef1234567890",
    "doctorId": "b2c3d4e5-6789-0123-bcde-f12345678901",
    "appointmentDate": "2026-04-15T09:30:00Z",
    "durationMinutes": 30,
    "notes": "Follow-up consultation for blood work results"
  }
]
```

### Error Responses

| Status Code | Condition | Example Detail |
|-------------|-----------|----------------|
| 401 Unauthorized | No authentication token | — |
| 403 Forbidden | Insufficient permissions | — |
| 500 Internal Server Error | Unexpected error | — |

## 5. Sequence Diagrams

### Happy Path

```mermaid
sequenceDiagram
    participant Client
    participant Controller as AppointmentsApiController
    participant Handler as AppointmentGetAllHandler
    participant AuthService as IUserAuthorizationService
    participant ApptRepo as IAppointmentRepository

    Client->>Controller: GET /appointments
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>ApptRepo: GetAll()
    ApptRepo-->>Handler: List of appointments
    Handler-->>Controller: appointments
    Controller->>Controller: result.ToAppointmentDetailsViewDtos()
    Controller-->>Client: 200 OK (List of AppointmentDetailsViewDto)
```

### Authorization Failure — No Authentication Token

```mermaid
sequenceDiagram
    participant Client
    participant Controller as AppointmentsApiController

    Client->>Controller: GET /appointments (no token)
    Controller-->>Client: 401 Unauthorized
```

### Authorization Failure — Insufficient Permissions

```mermaid
sequenceDiagram
    participant Client
    participant Controller as AppointmentsApiController
    participant Handler as AppointmentGetAllHandler
    participant AuthService as IUserAuthorizationService

    Client->>Controller: GET /appointments
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: false
    Handler-->>Controller: throw UserException.Forbidden()
    Controller-->>Client: 403 Forbidden
```

## 6. Acceptance Criteria

#### Happy Path
- **AC-1:** `GetAll_Appointments_ReturnsAppointments` — When appointments exist and the user is authenticated, the endpoint returns a 200 OK response with a list of all appointments. Each appointment in the response includes Id, PatientId, DoctorId, AppointmentDate, DurationMinutes, and Notes.
- **AC-2:** `GetAll_Appointments_WithoutAppointments_ReturnsEmptyList` — When no appointments exist in the system, the endpoint returns a 200 OK response with an empty list.

#### Authorization Failures
- **AC-3:** `GetAll_Appointments_WithoutAuthentication_ReturnsUnauthorized` — When the request has no authentication token, the endpoint returns 401 Unauthorized.

#### Error Handling
- **AC-4:** `GetAll_Appointments_ThrowsInternalServerError` — When the repository throws an unexpected exception, the endpoint returns 500 Internal Server Error.

## 7. Notes for Dev Agent

### Implementation Hints
- The Patient and Doctor entities already exist in the codebase. No new related entities need to be created.
- This is a read-only operation — no mapping from DTO to entity is needed, only entity to view DTO.

### Custom Validation
- No input validation is required for GetAll operations.

### Ports Needed
- `IAppointmentRepository` — retrieves all appointments from the data store
- `IUserAuthorizationService` — verifies the user is authenticated and authorized

### Deviations from Standard Patterns
- None — this follows the standard GetAll pattern.

---

*Generated by the requirements agent on 2026-04-01*
