# Test Prompt Result

## Metadata
- **Test Prompt:** "I already have the Employee entity and its create and getbyid requirements done. Now I need the delete requirement for Employee. Deleting should be blocked if the employee has related Timesheets. Only admins can delete. The Employee has Id, FirstName, LastName, Email, Department, and HireDate."
- **Mode:** Natural
- **Skill selected:** `example-skill`
- **Skill applied:** `example-skill`
- **Generated at:** 2026-04-01

## Skill Selection Reasoning

The prompt asks for a **requirement document** for a **Delete** operation on the Employee entity. The `example-skill` skill is described as: "Formatting skill for the requirements agent. Defines the exact structure, sections, naming conventions, and content guidelines for requirement documents. Each document covers exactly ONE API flow. Includes per-operation templates with examples for Create, GetById, GetAll, Patch, Put, and Delete." This is a direct and unambiguous match — the user wants a single-operation requirement document for a Delete flow, which is exactly what this skill governs. No other skill is relevant.

## Generated Output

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
