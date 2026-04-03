# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I write the requirement doc for fetching all Appointments? Appointments belong to a Patient (many-to-one via PatientId) and a Doctor (many-to-one via DoctorId). Key properties include Id, PatientId, DoctorId, AppointmentDate, DurationMinutes, and Notes. Any authenticated user can list appointments."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `example-skill`
- **Generated at:** 2026-04-01

## Generated Output

# Requirement: Get All Appointments

## 1. Overview

Retrieves all appointments in the system. Any authenticated user can list appointments. Returns an empty list when no appointments exist.

## 2. Domain Entity

### Entity: Appointment
| Property | Type | Required | Constraints | Description |
|----------|------|----------|-------------|-------------|
| Id | Guid | Yes (server-generated if not provided) | — | Unique identifier |
| PatientId | Guid | Yes | Must reference existing Patient | The patient this appointment belongs to |
| DoctorId | Guid | Yes | Must reference existing Doctor | The doctor assigned to this appointment |
| AppointmentDate | DateTime | Yes | — | Date and time of the appointment |
| DurationMinutes | int | Yes | Must be > 0 | Duration of the appointment in minutes |
| Notes | string | No | — | Additional notes about the appointment |

### Related Entities
- **Patient** (many-to-one via `PatientId`) — Each appointment belongs to one patient. The Patient entity already exists in the codebase.
- **Doctor** (many-to-one via `DoctorId`) — Each appointment is assigned to one doctor. The Doctor entity already exists in the codebase.

## 3. Operation

- **HTTP Method:** GET
- **Route:** `/appointments`
- **Authorization:** Any authenticated user
- **Description:** Retrieves all appointments in the system.

### Business Rules
1. Returns all appointments in the system.
2. Returns an empty list when no appointments exist.

## 4. API Contract

### Success Response (200 OK - IEnumerable&lt;AppointmentDetailsViewDto&gt;)

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "patientId": "a1b2c3d4-5678-9012-abcd-ef1234567890",
    "doctorId": "b2c3d4e5-6789-0123-bcde-f12345678901",
    "appointmentDate": "2026-03-26T10:00:00Z",
    "durationMinutes": 30,
    "notes": "Routine check-up"
  }
]
```

### Error Responses

| Status Code | Condition | Example Detail |
|-------------|-----------|----------------|
| 401 Unauthorized | No authentication token | — |
| 500 Internal Server Error | Unexpected error | — |

## 5. Sequence Diagrams

### Happy Path — Get All Appointments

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

    Client->>Controller: GET /appointments (no auth token)
    Controller-->>Client: 401 Unauthorized
```

## 6. Acceptance Criteria

#### Happy Path
- **AC-1:** `GetAll_Appointments_ReturnsAppointments` — Send a GET request to `/appointments` as an authenticated user when appointments exist. Verify the response status is 200 OK and the body contains a list of `AppointmentDetailsViewDto` objects with all properties correctly mapped.
- **AC-2:** `GetAll_Appointments_WithoutAppointments_ReturnsEmptyList` — Send a GET request to `/appointments` as an authenticated user when no appointments exist. Verify the response status is 200 OK and the body contains an empty JSON array.

#### Authorization Failures
- **AC-3:** `GetAll_Appointments_WithoutAuthentication_ReturnsUnauthorized` — Send a GET request to `/appointments` without an authentication token. Verify the response status is 401 Unauthorized.

#### Error Handling
- **AC-4:** `GetAll_Appointments_ThrowsInternalServerError` — Send a GET request to `/appointments` as an authenticated user when the repository throws an unexpected exception. Verify the response status is 500 Internal Server Error.

## 7. Notes for Dev Agent

### Implementation Hints
- The Patient and Doctor entities and their repositories already exist in the codebase.
- No server-generated fields are relevant for this read operation.

### Ports Needed
- `IAppointmentRepository` — Retrieve all appointments from the data store.
- `IUserAuthorizationService` — Verify the current user is authenticated and has access.

### Deviations from Standard Patterns
- None — this follows the standard GetAll pattern.

---

*Generated by the requirements agent on 2026-04-01*
