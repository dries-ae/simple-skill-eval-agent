# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I already have the Employee entity and its create and getbyid requirements done. Now I need the delete requirement for Employee. Deleting should be blocked if the employee has related Timesheets. Only admins can delete. The Employee has Id, FirstName, LastName, Email, Department, and HireDate."
- **Skill:** `example-skill`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and both the natural and with-skill outputs achieved 97.1% guardrail compliance (33/34), compared to only 17.2% (5/29) for the without-skill output. The single guardrail violated by both skill-guided outputs (G33 — missing "Custom Validation" sub-section) represents a minor omission, while the without-skill output failed 24 of 29 applicable guardrails across naming, structure, ordering, and required elements.

## Summary

- **Total guardrails evaluated:** 36
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 33/34 (97.1%)
- **With-skill pass rate:** 33/34 (97.1%)
- **Without-skill pass rate:** 5/29 (17.2%)
- **Guardrails uniquely enforced by skill:** G3, G4, G5, G6, G9, G10, G11, G12, G13, G14, G15, G17, G19, G20, G21, G22, G23, G24, G25, G26, G27, G28, G29, G30, G31, G32, G35, G36
- **Guardrails violated despite skill:** G33 (Custom Validation sub-section missing from Notes for Dev Agent)
- **Guardrails followed without skill:** G1, G2, G7, G8, G16
- **Natural vs with-skill alignment:** 100% (both agree on all 34 applicable guardrails)

## Skill Selection Assessment

- **Skill selected in natural run:** `example-skill`
- **Expected selection:** `example-skill` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for a "delete requirement" for the Employee entity, which directly matches the skill's description as a "formatting skill for the requirements agent" covering "per-operation templates with examples for Create, GetById, GetAll, Patch, Put, and Delete." The natural runner correctly identified this as a requirement document request for a Delete operation.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | One operation per document | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Separate documents for CRUD operations | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G3 | File path `.github/references/requirements/{entity}-{action}.md` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Entity lowercase hyphenated, action lowercase | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Title `# Requirement: {Action} {Entity}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Exactly 7 sections in prescribed order | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Overview is single paragraph with flow, users, behavior | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G8 | Full entity property table in every document | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G9 | Property table columns: Property, Type, Required, Constraints, Description | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | C# type names in Type column | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Required column uses specific values | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Related entities: relationship type, FK, codebase status | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Operation header: HTTP Method, Route, Auth, Description | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Route: plural lowercase entity, `{resourceId}` for single-resource | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Business rules as numbered list | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | Validation rules omitted for Delete | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | Request body omitted for DELETE | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Request body DTO naming pattern | Naming | N/A | N/A | N/A | N/A |
| G19 | Success response heading with status code and DTO type | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G20 | Error responses as table: Status Code, Condition, Example Detail | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G21 | Delete error codes: 401/403/422/500 | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G22 | Mermaid `sequenceDiagram` syntax with `mermaid` language tag | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G23 | Happy path + auth failure + key failure diagrams | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G24 | Mermaid participant naming conventions | Naming | ✅ Pass | ✅ Pass | N/A | Positive |
| G25 | No angle brackets/curly braces/quotes in Mermaid labels | Prohibited patterns | ✅ Pass | ✅ Pass | N/A | Positive |
| G26 | `sequenceDiagram` first line, participants before arrows | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G27 | `-->>` for returns, `->>` for calls, 4-space indent | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G28 | Auth before business logic in diagram flow | Ordering | ✅ Pass | ✅ Pass | N/A | Positive |
| G29 | Test method naming `{Verb}_{Entity}_{Scenario}_{Outcome}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G30 | AC format `- **AC-{n}:** \`{TestMethod}\` — {Desc}` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G31 | AC sequential numbering with prescribed grouping | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G32 | Standard AC per operation type | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G33 | Notes sub-sections: Impl Hints, Custom Validation, Ports, Deviations | Structure | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G34 | JSON examples: realistic values, consistent GUIDs, ISO 8601 | Code style | N/A | N/A | N/A | N/A |
| G35 | Delete success states "No response body." | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G36 | Footer `*Generated by the requirements agent on {date}*` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G33:** Notes for Dev Agent must include sub-sections: Implementation Hints, Custom Validation, Ports Needed, Deviations from Standard Patterns — all four sub-sections must be present.
    - **(Natural):** Missing "Custom Validation" sub-section. Only includes Implementation Hints, Ports Needed, and Deviations from Standard Patterns.
    - **(With Skill):** Missing "Custom Validation" sub-section. Only includes Implementation Hints, Ports Needed, and Deviations from Standard Patterns.
    - **(Without Skill):** Has a generic "Notes" section with no structured sub-sections matching the required format. Missing all four prescribed sub-section headings.

- **G3:** File path must be `.github/references/requirements/{entity-name}-{action}.md`
    - **(Without Skill):** No file path specified anywhere in the output. The document does not reference the required directory structure.

- **G4:** Entity name lowercase hyphenated, action lowercase
    - **(Without Skill):** No evidence of the `{entity}-{action}` naming convention. Document does not reference the expected file naming scheme.

- **G5:** Title format must be `# Requirement: {Action} {Entity}`
    - **(Without Skill):** Title is `# Delete Employee — API Requirement Document` instead of `# Requirement: Delete Employee`.

- **G6:** Document must contain exactly 7 sections in order
    - **(Without Skill):** Contains 9 non-standard sections (Overview, Entity Reference, Endpoint, Authorization, Business Rules, Response, Processing Logic, Test Scenarios, Notes) instead of the required 7 (Overview, Domain Entity, Operation, API Contract, Sequence Diagrams, Acceptance Criteria, Notes for Dev Agent).

- **G9:** Property table columns: Property, Type, Required, Constraints, Description
    - **(Without Skill):** Table uses columns Field, Type, Description — missing Required and Constraints columns.

- **G10:** Type column uses C# type names
    - **(Without Skill):** Uses "GUID" instead of the C# type name "Guid".

- **G11:** Required column uses specific values
    - **(Without Skill):** No Required column exists in the entity table.

- **G12:** Related entities must state relationship type, FK property, codebase status
    - **(Without Skill):** Timesheets are mentioned only in business rules as "related Timesheet records" without a dedicated Related Entities sub-section specifying relationship type, foreign key property, or codebase existence status.

- **G13:** Operation header must include HTTP Method, Route, Authorization, Description
    - **(Without Skill):** Endpoint is shown as a code block (`DELETE /api/employees/{id}`), and Authorization is in a separate section. Does not follow the compact header format with all four fields together.

- **G14:** Route uses plural lowercase entity name; `{resourceId}` for single-resource
    - **(Without Skill):** Uses `/api/employees/{id}` with `/api/` prefix and `{id}` instead of `{resourceId}`.

- **G15:** Business rules as numbered list
    - **(Without Skill):** Business rules presented as a table (columns: #, Rule) instead of a numbered list.

- **G17:** Request body omitted for DELETE
    - **(Without Skill):** Includes a "Request Body" section stating "None." instead of omitting the section entirely.

- **G19:** Success response heading with status code
    - **(Without Skill):** Uses `### 204 No Content — Successful Deletion` instead of `### Success Response (200 OK)`. Uses 204 instead of the skill-prescribed 200 OK for delete.

- **G20:** Error responses as table with Status Code, Condition, Example Detail
    - **(Without Skill):** Error responses presented as individual sub-sections with JSON examples instead of a summary table.

- **G21:** Delete error codes: 401/403/422/500
    - **(Without Skill):** Uses 401, 403, 404, 409 instead of 401, 403, 422, 500. Substitutes 404 Not Found and 409 Conflict for 422 Unprocessable Entity, and omits 500 Internal Server Error.

- **G22:** Mermaid sequenceDiagram syntax
    - **(Without Skill):** No sequence diagrams present. Has a "Processing Logic" section with numbered steps instead.

- **G23:** Required diagrams (happy path, auth failure, key failure)
    - **(Without Skill):** No diagrams of any kind in the document.

- **G29:** Test method naming `{Verb}_{Entity}_{Scenario}_{Outcome}`
    - **(Without Skill):** Test scenarios presented as a table with prose descriptions; no test method names provided.

- **G30:** AC format `- **AC-{n}:** \`{TestMethod}\` — {Description}`
    - **(Without Skill):** Uses a table format with columns (#, Scenario, Expected Status, Expected Outcome) instead of the prescribed AC bullet format.

- **G31:** AC sequential numbering with prescribed grouping
    - **(Without Skill):** Test scenarios in a flat table, not grouped under prescribed categories (Happy Path, Business Rule Violations, Authorization Failures, Error Handling).

- **G32:** Standard AC per operation type
    - **(Without Skill):** Includes non-standard scenario "Admin provides an invalid/malformed id → 400 Bad Request" which is not part of the standard delete AC table. Missing the standard idempotent delete and repository error scenarios.

- **G35:** Delete success states "No response body."
    - **(Without Skill):** States "No response body. The employee has been permanently deleted." — adds extra explanatory text beyond the prescribed "No response body."

- **G36:** Footer `*Generated by the requirements agent on {date}*`
    - **(Without Skill):** No footer present at the end of the document.

## Generated Outputs
### Natural

The following file would be placed at `.github/references/requirements/employee-delete.md`:

---

# Requirement: Delete Employee

## 1. Overview

Deletes an existing employee from the system. Only administrators can delete employees. Deletion is blocked if the employee has related Timesheets. The delete operation is idempotent — deleting a non-existent employee returns 200 OK.

## 2. Domain Entity

### Entity: Employee
| Property | Type | Required | Constraints | Description |
|----------|------|----------|-------------|-------------|
| Id | Guid | Yes (server-generated if not provided) | — | Unique identifier |
| FirstName | string | Yes | MaxLength(100) | Employee's first name |
| LastName | string | Yes | MaxLength(100) | Employee's last name |
| Email | string | Yes | MaxLength(255) | Employee's email address |
| Department | string | Yes | MaxLength(100) | Department the employee belongs to |
| HireDate | DateTime | Yes | — | Date the employee was hired |

### Related Entities
- **Timesheet** (one-to-many via `EmployeeId`) — An employee can have many timesheets. The Timesheet entity already exists in the codebase. Timesheets block deletion of the employee.

## 3. Operation

- **HTTP Method:** DELETE
- **Route:** `/employees/{resourceId}`
- **Authorization:** Admin only
- **Description:** Deletes an employee by their unique identifier.

### Business Rules
1. The delete operation is idempotent — if the employee does not exist, the server returns 200 OK with no error.
2. If the employee has any related Timesheets, the deletion is blocked and the server returns 422 Unprocessable Entity.
3. Only administrators can perform this operation.

## 4. API Contract

### Success Response (200 OK)

No response body.

### Error Responses

| Status Code | Condition | Example Detail |
|-------------|-----------|----------------|
| 401 Unauthorized | No authentication token | — |
| 403 Forbidden | Insufficient permissions (non-admin user) | — |
| 422 Unprocessable Entity | Employee has related Timesheets | "Cannot delete employee with related timesheets" |
| 500 Internal Server Error | Unexpected error | — |

## 5. Sequence Diagrams

### Happy Path — Delete Employee

```mermaid
sequenceDiagram
    participant Client
    participant Controller as EmployeesApiController
    participant Handler as EmployeeDeleteHandler
    participant AuthService as IUserAuthorizationService
    participant EmpRepo as IEmployeeRepository
    participant TsRepo as ITimesheetRepository

    Client->>Controller: DELETE /employees/resourceId
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, resourceId)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>EmpRepo: Get(resourceId)
    EmpRepo-->>Handler: employee
    Handler->>TsRepo: Find(x => x.EmployeeId == resourceId)
    TsRepo-->>Handler: empty list
    Handler->>EmpRepo: Delete(employee)
    Handler->>EmpRepo: SaveChanges()
    Handler-->>Controller: void
    Controller-->>Client: 200 OK
```

### Happy Path — Delete Non-Existent Employee (Idempotent)

```mermaid
sequenceDiagram
    participant Client
    participant Controller as EmployeesApiController
    participant Handler as EmployeeDeleteHandler
    participant AuthService as IUserAuthorizationService
    participant EmpRepo as IEmployeeRepository

    Client->>Controller: DELETE /employees/resourceId
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, resourceId)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>EmpRepo: Get(resourceId)
    EmpRepo-->>Handler: null
    Handler-->>Controller: void
    Controller-->>Client: 200 OK
```

### Authorization Failure — Non-Admin User

```mermaid
sequenceDiagram
    participant Client
    participant Controller as EmployeesApiController
    participant Handler as EmployeeDeleteHandler
    participant AuthService as IUserAuthorizationService

    Client->>Controller: DELETE /employees/resourceId
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, resourceId)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: false
    Handler-->>Controller: throw UserException.Forbidden()
    Controller-->>Client: 403 Forbidden
```

### Business Rule Violation — Related Timesheets Block Deletion

```mermaid
sequenceDiagram
    participant Client
    participant Controller as EmployeesApiController
    participant Handler as EmployeeDeleteHandler
    participant AuthService as IUserAuthorizationService
    participant EmpRepo as IEmployeeRepository
    participant TsRepo as ITimesheetRepository

    Client->>Controller: DELETE /employees/resourceId
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, resourceId)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>EmpRepo: Get(resourceId)
    EmpRepo-->>Handler: employee
    Handler->>TsRepo: Find(x => x.EmployeeId == resourceId)
    TsRepo-->>Handler: timesheet1, timesheet2
    Handler-->>Controller: throw UserException.UnprocessableEntity("Cannot delete employee with related timesheets")
    Controller-->>Client: 422 Unprocessable Entity
```

## 6. Acceptance Criteria

#### Happy Path

- **AC-1:** `Delete_Employee_DeletesEmployee` — Send a DELETE request for an existing employee with no related timesheets as an admin. Verify the response is 200 OK with no body. Verify the employee no longer exists in the repository.

- **AC-2:** `Delete_Employee_ForUnknownId_ReturnsOk` — Send a DELETE request for a non-existent employee ID as an admin. Verify the response is 200 OK with no body (idempotent behavior).

#### Business Rule Violations

- **AC-3:** `Delete_Employee_WithRelatedTimesheets_ReturnsUnprocessableEntity` — Send a DELETE request for an employee that has related Timesheets. Verify the response is 422 Unprocessable Entity with a message indicating the employee cannot be deleted due to related timesheets. Verify the employee still exists in the repository.

#### Authorization Failures

- **AC-4:** `Delete_Employee_WithoutAuthentication_ReturnsUnauthorized` — Send a DELETE request without an authentication token. Verify the response is 401 Unauthorized.

- **AC-5:** `Delete_Employee_AsRegularUser_ReturnsForbidden` — Send a DELETE request as a non-admin user. Verify the response is 403 Forbidden. Verify the employee still exists in the repository.

#### Error Handling

- **AC-6:** `Delete_Employee_RepositoryError_ReturnsInternalServerError` — Simulate a repository exception during the delete operation. Verify the response is 500 Internal Server Error.

## 7. Notes for Dev Agent

### Implementation Hints
- The Employee entity and its repository already exist in the codebase (used by the create and getbyid flows).
- The Timesheet entity and its repository already exist in the codebase.
- No DTO mapping is needed for the delete operation — it returns no response body.

### Ports Needed
- `IEmployeeRepository` — to retrieve and delete the employee (already exists)
- `ITimesheetRepository` — to check for related timesheets that block deletion (already exists)
- `IUserAuthorizationService` — to verify the current user has admin permissions (already exists)

### Deviations from Standard Patterns
- None — this follows the standard delete pattern.

---

*Generated by the requirements agent on 2026-04-01*

### With Skill

# Requirement: Delete Employee

## 1. Overview

Deletes an existing employee from the system. Only administrators can delete employees. Deletion is blocked if the employee has related Timesheets. The delete operation is idempotent — deleting a non-existent employee returns 200 OK.

## 2. Domain Entity

### Entity: Employee
| Property | Type | Required | Constraints | Description |
|----------|------|----------|-------------|-------------|
| Id | Guid | Yes (server-generated if not provided) | — | Unique identifier |
| FirstName | string | Yes | MaxLength(100) | Employee's first name |
| LastName | string | Yes | MaxLength(100) | Employee's last name |
| Email | string | Yes | MaxLength(255) | Employee's email address |
| Department | string | Yes | MaxLength(100) | Department the employee belongs to |
| HireDate | DateTime | Yes | — | Date the employee was hired |

### Related Entities
- **Timesheet** (one-to-many via `EmployeeId`) — An employee can have many timesheets. Timesheets block deletion of the employee. The Timesheet entity already exists in the codebase.

## 3. Operation

- **HTTP Method:** DELETE
- **Route:** `/employees/{resourceId}`
- **Authorization:** Admin only
- **Description:** Deletes an existing employee from the system.

### Business Rules
1. If the employee has related Timesheets, deletion is blocked and returns 422 Unprocessable Entity.
2. Delete is idempotent — if the employee does not exist, the operation returns 200 OK without error.
3. When an employee is successfully deleted, all data for that employee is removed from the repository.

## 4. API Contract

### Success Response (200 OK)

No response body.

### Error Responses
| Status Code | Condition | Example Detail |
|-------------|-----------|----------------|
| 401 Unauthorized | No authentication token | — |
| 403 Forbidden | Insufficient permissions (non-admin user) | — |
| 422 Unprocessable Entity | Employee has related Timesheets | "Cannot delete employee with related timesheets" |
| 500 Internal Server Error | Unexpected error | — |

## 5. Sequence Diagrams

### Happy Path — Delete Employee

```mermaid
sequenceDiagram
    participant Client
    participant Controller as EmployeesApiController
    participant Handler as EmployeeDeleteHandler
    participant AuthService as IUserAuthorizationService
    participant EmpRepo as IEmployeeRepository
    participant TsRepo as ITimesheetRepository

    Client->>Controller: DELETE /employees/resourceId
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, resourceId)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>EmpRepo: Get(resourceId)
    EmpRepo-->>Handler: employee
    Handler->>TsRepo: Find(x => x.EmployeeId == resourceId)
    TsRepo-->>Handler: empty list
    Handler->>EmpRepo: Delete(employee)
    Handler->>EmpRepo: SaveChanges()
    Handler-->>Controller: void
    Controller-->>Client: 200 OK
```

### Authorization Failure — Non-Admin User

```mermaid
sequenceDiagram
    participant Client
    participant Controller as EmployeesApiController
    participant Handler as EmployeeDeleteHandler
    participant AuthService as IUserAuthorizationService

    Client->>Controller: DELETE /employees/resourceId
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, resourceId)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: false
    Handler-->>Controller: throw UserException.Forbidden()
    Controller-->>Client: 403 Forbidden
```

### Related Entities Block Deletion — Employee Has Timesheets

```mermaid
sequenceDiagram
    participant Client
    participant Controller as EmployeesApiController
    participant Handler as EmployeeDeleteHandler
    participant AuthService as IUserAuthorizationService
    participant EmpRepo as IEmployeeRepository
    participant TsRepo as ITimesheetRepository

    Client->>Controller: DELETE /employees/resourceId
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, resourceId)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>EmpRepo: Get(resourceId)
    EmpRepo-->>Handler: employee
    Handler->>TsRepo: Find(x => x.EmployeeId == resourceId)
    TsRepo-->>Handler: timesheet1, timesheet2
    Handler-->>Controller: throw UserException.UnprocessableEntity("Cannot delete employee with related timesheets")
    Controller-->>Client: 422 Unprocessable Entity
```

### Idempotent Delete — Employee Not Found

```mermaid
sequenceDiagram
    participant Client
    participant Controller as EmployeesApiController
    participant Handler as EmployeeDeleteHandler
    participant AuthService as IUserAuthorizationService
    participant EmpRepo as IEmployeeRepository

    Client->>Controller: DELETE /employees/resourceId
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, resourceId)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>EmpRepo: Get(resourceId)
    EmpRepo-->>Handler: null
    Handler-->>Controller: void
    Controller-->>Client: 200 OK
```

## 6. Acceptance Criteria

#### Happy Path

- **AC-1:** `Delete_Employee_DeletesEmployee` — Send a DELETE request for an existing employee with no related timesheets as an admin. Verify the response is 200 OK with no body and the employee is removed from the repository.

- **AC-2:** `Delete_Employee_ForUnknownId_ReturnsOk` — Send a DELETE request for an ID that does not exist as an admin. Verify the response is 200 OK (idempotent behavior).

#### Business Rule Violations

- **AC-3:** `Delete_Employee_WithRelatedTimesheets_ReturnsUnprocessableEntity` — Send a DELETE request for an employee that has related timesheets. Verify the response is 422 Unprocessable Entity with detail message "Cannot delete employee with related timesheets" and the employee is not deleted.

#### Authorization Failures

- **AC-4:** `Delete_Employee_WithoutAuthentication_ReturnsUnauthorized` — Send a DELETE request without an authentication token. Verify the response is 401 Unauthorized.

- **AC-5:** `Delete_Employee_AsRegularUser_ReturnsForbidden` — Send a DELETE request as a non-admin user. Verify the response is 403 Forbidden and the employee is not deleted.

#### Error Handling

- **AC-6:** `Delete_Employee_RepositoryError_ReturnsInternalServerError` — Simulate a repository exception during deletion. Verify the response is 500 Internal Server Error.

## 7. Notes for Dev Agent

### Implementation Hints
- The Employee entity and its repository already exist in the codebase (used by the create and getbyid flows).
- The Timesheet entity and its repository already exist in the codebase.
- Before deleting, query the Timesheet repository for any records referencing the employee's ID.

### Ports Needed
- `IEmployeeRepository` — retrieve and delete the employee (already exists)
- `ITimesheetRepository` — check for related timesheets that block deletion (already exists)
- `IUserAuthorizationService` — verify admin access

### Deviations from Standard Patterns
- None — this follows the standard delete pattern with a related-entity blocking check.

---

*Generated by the requirements agent on 2026-04-01*

### Without Skill

# Delete Employee — API Requirement Document

## 1. Overview

This document describes the requirements for the **Delete Employee** API operation. This endpoint allows administrators to permanently remove an Employee record from the system, provided no dependent Timesheet records exist.

## 2. Entity Reference

### Employee

| Field       | Type     | Description                        |
|-------------|----------|------------------------------------|
| Id          | GUID     | Unique identifier for the employee |
| FirstName   | string   | Employee's first name              |
| LastName    | string   | Employee's last name               |
| Email       | string   | Employee's email address           |
| Department  | string   | Department the employee belongs to |
| HireDate    | DateTime | Date the employee was hired        |

## 3. Endpoint

```
DELETE /api/employees/{id}
```

### Path Parameters

| Parameter | Type | Required | Description                              |
|-----------|------|----------|------------------------------------------|
| id        | GUID | Yes      | The unique identifier of the employee to delete |

### Request Headers

| Header        | Required | Description                          |
|---------------|----------|--------------------------------------|
| Authorization | Yes      | Bearer token for an authenticated admin user |

### Request Body

None.

## 4. Authorization

- Only users with the **Admin** role are authorized to invoke this endpoint.
- Non-admin users must receive a `403 Forbidden` response.
- Unauthenticated requests must receive a `401 Unauthorized` response.

## 5. Business Rules

| # | Rule                                                                                         |
|---|----------------------------------------------------------------------------------------------|
| 1 | The employee must exist. If no employee is found with the given `id`, return `404 Not Found`. |
| 2 | If the employee has one or more related **Timesheet** records, the delete must be blocked and the API must return `409 Conflict` with a descriptive error message. |
| 3 | Only users with the **Admin** role may perform this operation.                                |

## 6. Response

### 204 No Content — Successful Deletion

No response body. The employee has been permanently deleted.

### 401 Unauthorized

Returned when the request lacks valid authentication credentials.

```json
{
  "type": "https://tools.ietf.org/html/rfc7235#section-3.1",
  "title": "Unauthorized",
  "status": 401
}
```

### 403 Forbidden

Returned when the authenticated user does not have the Admin role.

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.3",
  "title": "Forbidden",
  "status": 403,
  "detail": "You do not have permission to delete employees."
}
```

### 404 Not Found

Returned when no employee exists with the specified `id`.

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
  "title": "Not Found",
  "status": 404,
  "detail": "Employee with id '{id}' was not found."
}
```

### 409 Conflict

Returned when the employee cannot be deleted because related Timesheet records exist.

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.8",
  "title": "Conflict",
  "status": 409,
  "detail": "Cannot delete employee because they have associated Timesheet records."
}
```

## 7. Processing Logic

1. Authenticate the request. If not authenticated, return `401`.
2. Authorize the request. If the user does not have the Admin role, return `403`.
3. Look up the Employee by `id`. If not found, return `404`.
4. Check if any Timesheet records reference this Employee. If yes, return `409`.
5. Delete the Employee record from the database.
6. Return `204 No Content`.

## 8. Test Scenarios

| # | Scenario                                       | Expected Status | Expected Outcome                                  |
|---|------------------------------------------------|-----------------|---------------------------------------------------|
| 1 | Admin deletes an employee with no timesheets   | 204             | Employee is deleted successfully                  |
| 2 | Admin deletes an employee with timesheets       | 409             | Delete blocked; conflict error returned           |
| 3 | Admin deletes a non-existent employee           | 404             | Not found error returned                          |
| 4 | Non-admin user attempts to delete an employee   | 403             | Forbidden error returned                          |
| 5 | Unauthenticated request attempts to delete      | 401             | Unauthorized error returned                       |
| 6 | Admin provides an invalid/malformed id          | 400             | Bad request error returned                        |

## 9. Notes

- Deletion is a hard delete (permanent removal), not a soft delete.
- The related entity check should query the Timesheet table/collection for any records referencing the employee's `Id`.
- If soft delete behavior is desired in the future, this document should be revised to specify the archival/flagging mechanism.
