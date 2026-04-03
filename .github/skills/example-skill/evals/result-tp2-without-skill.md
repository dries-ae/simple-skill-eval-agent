# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I write the requirement doc for fetching all Appointments? Appointments belong to a Patient (many-to-one via PatientId) and a Doctor (many-to-one via DoctorId). Key properties include Id, PatientId, DoctorId, AppointmentDate, DurationMinutes, and Notes. Any authenticated user can list appointments."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** April 1, 2026

## Generated Output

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
