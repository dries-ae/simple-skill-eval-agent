# Evaluation Conclusion

## Metadata
- **Test Prompt:** "How would I write the requirement doc for fetching all Appointments? Appointments belong to a Patient (many-to-one via PatientId) and a Doctor (many-to-one via DoctorId). Key properties include Id, PatientId, DoctorId, AppointmentDate, DurationMinutes, and Notes. Any authenticated user can list appointments."
- **Skill:** `example-skill`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and both natural and with-skill outputs demonstrate high guardrail compliance (100% and 93.75% respectively), far exceeding the without-skill output (25.93%). The delta of ~68 percentage points between with-skill and without-skill confirms the skill provides substantial value for structuring GetAll requirement documents.

## Summary

- **Total guardrails evaluated:** 36
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 32/32 (100%)
- **With-skill pass rate:** 30/32 (93.75%)
- **Without-skill pass rate:** 7/27 (25.93%)
- **Guardrails uniquely enforced by skill:** G5, G6, G9, G10, G12, G13, G14, G17, G19, G20, G22, G23, G24, G25, G26, G27, G28, G29, G30, G31, G32, G35, G36
- **Guardrails violated despite skill:** G21 (missing 403 error code), G33 (missing Custom Validation sub-section)
- **Guardrails followed without skill:** G1, G7, G8, G11, G15, G16, G34
- **Natural vs with-skill alignment:** 30/32 (93.75%)

## Skill Selection Assessment

- **Skill selected in natural run:** `example-skill`
- **Expected selection:** `example-skill` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks how to write a requirement document for a GetAll API flow. The `example-skill` description directly matches — it defines structure, naming, and templates for requirement documents covering individual API flows including GetAll. The runner correctly identified this as an exact match.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Each requirement document covers exactly ONE API operation | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | When CRUD is requested, produce separate documents for each operation | Architecture | N/A | N/A | N/A | N/A |
| G3 | File path must be `.github/references/requirements/{entity-name}-{action}.md` | Naming | N/A | N/A | N/A | N/A |
| G4 | Entity name is lowercase, hyphenated; action is lowercase | Naming | N/A | N/A | N/A | N/A |
| G5 | Title format must be `# Requirement: {Action} {Entity}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Document must contain exactly 7 sections in order | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Overview is a single paragraph describing flow, users, and key behavior | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G8 | Domain Entity section includes full entity property table | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G9 | Property table columns: Property, Type, Required, Constraints, Description | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Property table Type column uses C# type names | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Property table Required column uses specific values | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G12 | Related entities must state relationship type, FK property, and codebase existence | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Operation header must include HTTP Method, Route, Authorization, Description | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Route uses plural lowercase entity name | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Business rules as numbered list | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G16 | Omit validation rules sub-section for GetAll | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | Request body omitted for GET and DELETE | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Request body heading uses DTO name pattern | Naming | N/A | N/A | N/A | N/A |
| G19 | Success response heading includes status code and DTO type; GetAll uses IEnumerable with HTML entities | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G20 | Error responses as table with columns: Status Code, Condition, Example Detail | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G21 | Standard error codes per operation type (GetAll: 401, 403, 500) | Required elements | ✅ Pass | ❌ Fail | ❌ Fail | None |
| G22 | Sequence diagrams use Mermaid sequenceDiagram syntax with mermaid language tag | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G23 | Each document includes at minimum: happy path, authorization failure, and key failure diagrams | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G24 | Mermaid participant naming conventions | Naming | ✅ Pass | ✅ Pass | N/A | Positive |
| G25 | No angle brackets, curly braces, or double quotes inside Mermaid arrow labels | Prohibited patterns | ✅ Pass | ✅ Pass | N/A | Positive |
| G26 | sequenceDiagram first line, participants before arrows, no special chars in aliases | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G27 | Use -->> for returns and ->> for calls; indent arrows with 4 spaces | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G28 | Flow order: Client→Controller→Handler→AuthService→Repository; auth before business logic | Ordering | ✅ Pass | ✅ Pass | N/A | Positive |
| G29 | Test method naming: {HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome} | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G30 | AC format: `- **AC-{n}:** \`{TestMethodName}\` — {Description}` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G31 | AC numbered sequentially, grouped under standard headings | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G32 | Standard acceptance criteria per operation type (GetAll) | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G33 | Notes for Dev Agent includes: Implementation Hints, Custom Validation, Ports Needed, Deviations | Structure | ✅ Pass | ❌ Fail | ❌ Fail | None |
| G34 | JSON examples use realistic values, consistent GUIDs, ISO 8601 dates | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G35 | GetAll shows array with one item | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G36 | Document ends with footer: `*Generated by the requirements agent on {YYYY-MM-DD}*` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G5:** Title format must be `# Requirement: {Action} {Entity}` — expected `# Requirement: Get All Appointments`
    - **(Without-skill):** Uses `# Requirement Document: Get All Appointments` instead of the required `# Requirement: Get All Appointments` format. Added "Document" to the title.

- **G6:** Document must contain exactly 7 sections in order: Overview, Domain Entity, Operation, API Contract, Sequence Diagrams, Acceptance Criteria, Notes for Dev Agent
    - **(Without-skill):** Contains 8 sections with non-standard names (Endpoint, Domain Model, Request, Response, Authorization, Business Rules, Acceptance Criteria). Missing: Domain Entity, Operation, API Contract, Sequence Diagrams, Notes for Dev Agent.

- **G9:** Property table columns: Property, Type, Required, Constraints, Description
    - **(Without-skill):** Property table has only 4 columns (Property, Type, Required, Description) — missing the Constraints column.

- **G10:** Property table Type column uses C# type names (Guid, int, etc.)
    - **(Without-skill):** Uses `int` for Id, PatientId, and DoctorId instead of the required `Guid` type.

- **G12:** Related entities must state relationship type, foreign key property, and whether entity exists in codebase
    - **(Without-skill):** States relationship type and foreign key but omits whether the Patient and Doctor entities already exist in the codebase.

- **G13:** Operation header must include HTTP Method, Route, Authorization, Description
    - **(Without-skill):** Presents operation details as a table with "Method", "Route", "Auth" columns. Missing the "Description" field entirely. Uses "Auth" instead of "Authorization".

- **G14:** Route uses plural lowercase entity name; no `/api/` prefix
    - **(Without-skill):** Uses `/api/appointments` instead of `/appointments`. The skill specifies routes without an `/api/` prefix.

- **G17:** Request body section omitted for GET and DELETE
    - **(Without-skill):** Includes a "Request Body" sub-section stating "None." instead of omitting the section entirely as required.

- **G19:** Success response heading includes status code and DTO type; GetAll uses `IEnumerable<{Entity}DetailsViewDto>` with HTML entities
    - **(Without-skill):** Uses `Success Response — 200 OK` without a DTO type. Does not use the `IEnumerable<AppointmentDetailsViewDto>` pattern.

- **G20:** Error responses as table with columns: Status Code, Condition, Example Detail
    - **(Without-skill):** Error response table uses columns "Status Code" and "Reason" instead of "Status Code", "Condition", and "Example Detail".

- **G21:** Standard error codes for GetAll must include 401, 403, 500
    - **(With-skill):** Missing 403 Forbidden. Only includes 401 and 500. The skill's standard GetAll error table explicitly lists 403 Forbidden for insufficient permissions.
    - **(Without-skill):** Missing 403 Forbidden. Only includes 401 and 500.

- **G22:** Sequence diagrams use Mermaid sequenceDiagram syntax with the mermaid language tag
    - **(Without-skill):** No sequence diagrams are present in the document at all.

- **G23:** Each document must include at minimum: happy path, authorization failure, and key failure path diagrams
    - **(Without-skill):** No sequence diagrams are present in the document at all.

- **G29:** Test method naming: `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}`
    - **(Without-skill):** Acceptance criteria use plain text descriptions (e.g., "AC1: An authenticated user can call...") without structured test method names.

- **G30:** AC format: `- **AC-{n}:** \`{TestMethodName}\` — {Description}`
    - **(Without-skill):** Uses `- **AC1:**` (no dash in numbering) and omits backtick-wrapped test method names.

- **G31:** AC numbered sequentially starting at AC-1; grouped under standard headings
    - **(Without-skill):** Uses `AC1`–`AC5` numbering (no dash) and presents all ACs in a flat list without any grouping headers.

- **G32:** Standard acceptance criteria per operation type (GetAll)
    - **(Without-skill):** Includes non-standard criteria (e.g., pagination AC) and misses the standard grouping/naming structure for GetAll operations.

- **G33:** Notes for Dev Agent includes sub-sections: Implementation Hints, Custom Validation, Ports Needed, Deviations from Standard Patterns
    - **(With-skill):** Missing the "Custom Validation" sub-section. Only includes Implementation Hints, Ports Needed, and Deviations from Standard Patterns.
    - **(Without-skill):** No "Notes for Dev Agent" section exists in the document.

- **G35:** GetAll shows array with one item
    - **(Without-skill):** JSON example shows an array with two items instead of one.

- **G36:** Document ends with footer: `*Generated by the requirements agent on {YYYY-MM-DD}*`
    - **(Without-skill):** No footer is present at the end of the document.

## Generated Outputs
### Natural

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

### With Skill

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

### Without Skill

# Requirement Document: Get All Appointments

## 1. Overview

This document describes the requirements for the **Get All Appointments** API endpoint. This endpoint allows any authenticated user to retrieve a list of all appointments in the system.

## 2. Endpoint

| Property       | Value                  |
|----------------|------------------------|
| **Method**     | `GET`                  |
| **Route**      | `/api/appointments`    |
| **Auth**       | Required (any authenticated user) |

## 3. Domain Model

### Appointment

| Property          | Type       | Required | Description                                      |
|-------------------|------------|----------|--------------------------------------------------|
| `Id`              | `int`      | Yes      | Unique identifier for the appointment.           |
| `PatientId`       | `int`      | Yes      | Foreign key referencing the Patient entity.       |
| `DoctorId`        | `int`      | Yes      | Foreign key referencing the Doctor entity.        |
| `AppointmentDate` | `DateTime` | Yes      | The date and time of the appointment.            |
| `DurationMinutes` | `int`      | Yes      | Duration of the appointment in minutes.          |
| `Notes`           | `string`   | No       | Optional notes or comments about the appointment.|

### Relationships

- **Patient** — Many-to-one: each Appointment belongs to exactly one Patient (via `PatientId`).
- **Doctor** — Many-to-one: each Appointment belongs to exactly one Doctor (via `DoctorId`).

## 4. Request

### Headers

| Header          | Value              | Required |
|-----------------|--------------------|----------|
| `Authorization` | `Bearer <token>`   | Yes      |
| `Accept`        | `application/json` | No       |

### Query Parameters

| Parameter | Type   | Required | Default | Description                                      |
|-----------|--------|----------|---------|--------------------------------------------------|
| `page`    | `int`  | No       | `1`     | Page number for pagination.                      |
| `size`    | `int`  | No       | `20`    | Number of items per page.                        |
| `sortBy`  | `string` | No     | `AppointmentDate` | Field to sort results by.            |
| `sortDir` | `string` | No     | `asc`   | Sort direction: `asc` or `desc`.                 |

### Request Body

None.

## 5. Response

### Success Response — `200 OK`

Returns a JSON array of appointment objects.

```json
[
  {
    "id": 1,
    "patientId": 42,
    "doctorId": 7,
    "appointmentDate": "2026-04-15T09:00:00Z",
    "durationMinutes": 30,
    "notes": "Initial consultation"
  },
  {
    "id": 2,
    "patientId": 15,
    "doctorId": 7,
    "appointmentDate": "2026-04-15T10:00:00Z",
    "durationMinutes": 45,
    "notes": null
  }
]
```

### Error Responses

| Status Code | Reason                          |
|-------------|---------------------------------|
| `401`       | Unauthorized — missing or invalid authentication token. |
| `500`       | Internal Server Error — unexpected server failure.      |

## 6. Authorization

- Any authenticated user may call this endpoint.
- No role-based restrictions apply.
- Unauthenticated requests must be rejected with `401 Unauthorized`.

## 7. Business Rules

1. The endpoint returns all appointments visible to the caller.
2. Results should be sorted by `AppointmentDate` ascending by default.
3. Pagination should be supported to avoid returning unbounded result sets.
4. Soft-deleted appointments (if applicable) should be excluded from results.

## 8. Acceptance Criteria

- **AC1:** An authenticated user can call `GET /api/appointments` and receive a `200 OK` with a JSON array of appointments.
- **AC2:** Each appointment object in the response contains `id`, `patientId`, `doctorId`, `appointmentDate`, `durationMinutes`, and `notes`.
- **AC3:** An unauthenticated request returns `401 Unauthorized`.
- **AC4:** When no appointments exist, the endpoint returns `200 OK` with an empty array `[]`.
- **AC5:** Pagination query parameters (`page`, `size`) correctly limit and offset the returned results.
