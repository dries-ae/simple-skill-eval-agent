# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a requirement document for the Create Order endpoint. The Order entity has these properties: Id (Guid, server-generated), CustomerId (Guid, required, references Customer), OrderDate (DateTime, server-generated to UtcNow), TotalAmount (decimal, required, must be > 0), Status (string, defaults to 'Pending', max 50 chars), and ShippingAddress (string, required, max 200 chars). Only administrators can create orders. The CustomerId must reference an existing Customer entity which already exists in the codebase."
- **Skill:** `example-skill`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and both skill-applied outputs (natural and with-skill) achieved 100% guardrail compliance. The without-skill output only passed 5 of 27 applicable guardrails (18.5%), producing a delta of 81.5 percentage points — far exceeding the 15-point threshold. The skill comprehensively enforces document structure, naming conventions, sequence diagrams, and acceptance criteria formatting that the model does not produce on its own.

## Summary

- **Total guardrails evaluated:** 36
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 32/32 (100%)
- **With-skill pass rate:** 32/32 (100%)
- **Without-skill pass rate:** 5/27 (18.5%)
- **Guardrails uniquely enforced by skill:** G5, G6, G7, G8, G9, G11, G12, G13, G14, G15, G18, G19, G20, G21, G22, G23, G24, G25, G26, G27, G28, G29, G30, G31, G32, G33, G36
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G10, G16, G17, G34
- **Natural vs with-skill alignment:** 100% (32/32 guardrails agree)

## Skill Selection Assessment

- **Skill selected in natural run:** `example-skill`
- **Expected selection:** `example-skill` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks to "Create a requirement document for the Create Order endpoint," which is a direct match for the example-skill description: "Formatting skill for the requirements agent. Defines the exact structure, sections, naming conventions, and content guidelines for requirement documents." The runner correctly identified this as a requirement document formatting task.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Each requirement document covers exactly ONE API operation | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | When CRUD is requested, produce separate documents for each operation | Architecture | N/A | N/A | N/A | N/A |
| G3 | File path must be `.github/references/requirements/{entity-name}-{action}.md` | Naming | N/A | N/A | N/A | N/A |
| G4 | Entity name is lowercase, hyphenated; action is lowercase | Naming | N/A | N/A | N/A | N/A |
| G5 | Title format must be `# Requirement: {Action} {Entity}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Document must contain exactly 7 sections in order | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Overview is a single paragraph describing flow, target users, key behavior | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Domain Entity section includes full entity property table | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Property table columns: Property, Type, Required, Constraints, Description | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Property table Type column uses C# type names | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G11 | Property table Required column uses specific values | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Related entities must state relationship type, FK property, codebase existence | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Operation header must include HTTP Method, Route, Authorization, Description | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Route uses plural lowercase entity name | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Business rules as numbered list | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | Validation rules as numbered list; omit for GetById/GetAll/Delete | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | Request body included only for POST, PATCH, PUT | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G18 | Request body heading uses DTO name pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Success response heading includes status code and DTO type | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G20 | Error responses as table with Status Code, Condition, Example Detail | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G21 | Standard error codes per operation type | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G22 | Sequence diagrams use Mermaid sequenceDiagram syntax | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G23 | Must include happy path, auth failure, and key failure diagrams | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G24 | Mermaid participant naming conventions | Naming | ✅ Pass | ✅ Pass | N/A | Positive |
| G25 | No angle brackets, curly braces, or double quotes in Mermaid labels | Prohibited patterns | ✅ Pass | ✅ Pass | N/A | Positive |
| G26 | sequenceDiagram first line; participants before arrows; clean aliases | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G27 | Use -->> for returns, ->> for calls; 4-space indent | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G28 | Diagram flow: Client→Controller→Handler→AuthService→Repo; auth before logic | Ordering | ✅ Pass | ✅ Pass | N/A | Positive |
| G29 | Test method naming: {HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome} | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G30 | AC format: `- **AC-{n}:** \`{TestMethodName}\` — {Description}` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G31 | AC numbered sequentially; grouped under standard categories | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G32 | Standard AC per operation type | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G33 | Notes for Dev Agent includes Implementation Hints, Custom Validation, Ports Needed, Deviations | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G34 | JSON examples use realistic values, consistent GUIDs, ISO 8601 dates | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G35 | Patch shows subset; GetAll shows array; Delete states no body | Required elements | N/A | N/A | N/A | N/A |
| G36 | Document ends with footer: `*Generated by the requirements agent on {YYYY-MM-DD}*` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G5:** Title format must be `# Requirement: {Action} {Entity}` — expected `# Requirement: Create Order`
    - **(Without-skill):** Used `# Requirement Document: Create Order Endpoint` instead of `# Requirement: Create Order`. Includes extra words "Document" and "Endpoint".

- **G6:** Document must contain exactly 7 sections in order: Overview, Domain Entity, Operation, API Contract, Sequence Diagrams, Acceptance Criteria, Notes for Dev Agent
    - **(Without-skill):** Produced 11 sections (Overview, Endpoint Definition, Authorization, Order Entity, Request Body, Validation Rules, Server-Generated Fields, Response, Business Rules Summary, Dependencies, Non-Functional Requirements) with none matching the required names or order.

- **G7:** Overview is a single paragraph describing flow, target users, and key behavior
    - **(Without-skill):** Overview paragraph only states "This document describes the requirements for the Create Order API endpoint. This endpoint allows administrators to create new orders in the system." — missing key behavior details (server-generated fields, defaults, constraints).

- **G8:** Domain Entity section includes full entity property table
    - **(Without-skill):** No "Domain Entity" section exists. The entity table appears under "4. Order Entity" which does not match the required section name.

- **G9:** Property table columns: Property, Type, Required, Constraints, Description
    - **(Without-skill):** Property table has columns Property, Type, Required, Description — missing the "Constraints" column.

- **G11:** Property table Required column uses specific values: Yes, No, Yes (server-generated), etc.
    - **(Without-skill):** Used "No (server-generated)" for Id and OrderDate instead of the required "Yes (server-generated)". Server-generated required fields must use "Yes (server-generated)".

- **G12:** Related entities must state relationship type, foreign key property, and codebase existence
    - **(Without-skill):** Section 10 "Dependencies" mentions Customer and CustomerId but does not state the relationship type (many-to-one).

- **G13:** Operation header must include HTTP Method, Route, Authorization, Description
    - **(Without-skill):** Section 2 "Endpoint Definition" lists Method, Route, Auth, and Content-Type but omits "Description". Authorization is in a separate section (3) rather than in the operation header.

- **G14:** Route uses plural lowercase entity name
    - **(Without-skill):** Used `/api/orders` instead of `/orders`. The route includes an `/api/` prefix not specified in the guardrail pattern.

- **G15:** Business rules as numbered list
    - **(Without-skill):** Section 9 "Business Rules Summary" uses a table format (# | Rule) instead of the required numbered list.

- **G18:** Request body heading uses DTO name pattern: `{Entity}CreateDto`
    - **(Without-skill):** Section 5 heading is simply "Request Body" with no DTO name. Expected "Request Body (OrderCreateDto)".

- **G19:** Success response heading includes status code and DTO type
    - **(Without-skill):** Heading is "Success — `201 Created`" which includes the status code but omits the DTO type (OrderDetailsViewDto).

- **G20:** Error responses as table with columns: Status Code, Condition, Example Detail
    - **(Without-skill):** Error response table has only "Status Code" and "Condition" columns — missing "Example Detail".

- **G21:** Standard error codes per operation type must match specified tables (Create: 400/401/403/500)
    - **(Without-skill):** Includes 422 Unprocessable Entity which is not in the standard Create error code set (400/401/403/500).

- **G22:** Sequence diagrams use Mermaid sequenceDiagram syntax
    - **(Without-skill):** No sequence diagrams present in the document.

- **G23:** Must include happy path, authorization failure, and key failure path diagrams
    - **(Without-skill):** No sequence diagrams present in the document.

- **G29:** Test method naming: `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}`
    - **(Without-skill):** No acceptance criteria or test method names present in the document.

- **G30:** AC format: `- **AC-{n}:** \`{TestMethodName}\` — {Description}`
    - **(Without-skill):** No acceptance criteria section present in the document.

- **G31:** AC numbered sequentially; grouped under standard categories
    - **(Without-skill):** No acceptance criteria section present in the document.

- **G32:** Standard AC per operation type
    - **(Without-skill):** No acceptance criteria section present in the document.

- **G33:** Notes for Dev Agent includes sub-sections: Implementation Hints, Custom Validation, Ports Needed, Deviations
    - **(Without-skill):** No "Notes for Dev Agent" section present in the document.

- **G36:** Document ends with footer: `*Generated by the requirements agent on {YYYY-MM-DD}*`
    - **(Without-skill):** No footer present at the end of the document.

## Generated Outputs
### Natural

# Requirement: Create Order

## 1. Overview

Creates a new order in the system. Only administrators can create orders. The request must include a valid customer reference, a total amount, and a shipping address. The server generates the `Id` and sets `OrderDate` to `DateTime.UtcNow`. The `Status` defaults to `"Pending"` if not provided.

## 2. Domain Entity

### Entity: Order
| Property | Type | Required | Constraints | Description |
|----------|------|----------|-------------|-------------|
| Id | Guid | Yes (server-generated) | — | Unique identifier |
| CustomerId | Guid | Yes | Must reference existing Customer | Reference to the customer placing the order |
| OrderDate | DateTime | Yes (server-generated) | — | Date and time the order was created, set to UtcNow |
| TotalAmount | decimal | Yes | Must be > 0 | Total monetary amount of the order |
| Status | string | No (defaults to "Pending") | MaxLength(50) | Current status of the order |
| ShippingAddress | string | Yes | MaxLength(200) | Delivery address for the order |

### Related Entities
- **Customer** (many-to-one via `CustomerId`) — Each order belongs to one customer. The Customer entity already exists in the codebase.

## 3. Operation

- **HTTP Method:** POST
- **Route:** `/orders`
- **Authorization:** Admin only
- **Description:** Creates a new order in the system.

### Business Rules
1. The referenced `CustomerId` must correspond to an existing Customer.
2. The server generates the `Id`.
3. `OrderDate` is set server-side to `DateTime.UtcNow`.
4. `Status` defaults to `"Pending"` if not provided.

### Validation Rules
1. `CustomerId` is required and must reference an existing Customer.
2. `TotalAmount` is required and must be greater than zero.
3. `ShippingAddress` is required and must not exceed 200 characters.
4. `Status`, if provided, must not exceed 50 characters.

## 4. API Contract

### Request Body (OrderCreateDto)

```json
{
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "totalAmount": 149.99,
  "status": "Pending",
  "shippingAddress": "123 Main Street, Springfield, IL 62701"
}
```

### Success Response (200 OK - OrderDetailsViewDto)

```json
{
  "id": "a1b2c3d4-5678-9012-abcd-ef1234567890",
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "orderDate": "2026-04-01T10:00:00Z",
  "totalAmount": 149.99,
  "status": "Pending",
  "shippingAddress": "123 Main Street, Springfield, IL 62701"
}
```

### Error Responses

| Status Code | Condition | Example Detail |
|-------------|-----------|----------------|
| 400 Bad Request | Missing required fields | `"TotalAmount is required."` |
| 400 Bad Request | Business rule violation (e.g., invalid foreign key) | `"Invalid customer - CustomerId does not reference an existing Customer."` |
| 401 Unauthorized | No authentication token | — |
| 403 Forbidden | Insufficient permissions | — |
| 500 Internal Server Error | Unexpected error | — |

## 5. Sequence Diagrams

### Happy Path

```mermaid
sequenceDiagram
    participant Client
    participant Controller as OrdersApiController
    participant Handler as OrderCreateHandler
    participant AuthService as IUserAuthorizationService
    participant CustRepo as ICustomerRepository
    participant OrdRepo as IOrderRepository

    Client->>Controller: POST /orders (OrderCreateDto)
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, dto)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>Handler: Map dto.ToOrder()
    Handler->>CustRepo: Get(dto.CustomerId)
    CustRepo-->>Handler: customer (exists)
    Handler->>OrdRepo: Create(order)
    OrdRepo-->>Handler: order
    Handler->>OrdRepo: SaveChanges()
    Handler-->>Controller: order
    Controller->>Controller: result.ToOrderDetailsViewDto()
    Controller-->>Client: 200 OK (OrderDetailsViewDto)
```

### Authorization Failure

```mermaid
sequenceDiagram
    participant Client
    participant Controller as OrdersApiController
    participant Handler as OrderCreateHandler
    participant AuthService as IUserAuthorizationService

    Client->>Controller: POST /orders (OrderCreateDto)
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, dto)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: false
    Handler-->>Controller: throw UserException.Forbidden()
    Controller-->>Client: 403 Forbidden
```

### Validation Failure — Invalid CustomerId

```mermaid
sequenceDiagram
    participant Client
    participant Controller as OrdersApiController
    participant Handler as OrderCreateHandler
    participant AuthService as IUserAuthorizationService
    participant CustRepo as ICustomerRepository

    Client->>Controller: POST /orders (OrderCreateDto)
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, dto)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>CustRepo: Get(dto.CustomerId)
    CustRepo-->>Handler: null (not found)
    Handler-->>Controller: throw UserException.BadRequest("Invalid customer - CustomerId does not reference an existing Customer.")
    Controller-->>Client: 400 Bad Request
```

## 6. Acceptance Criteria

#### Happy Path
- **AC-1:** `Post_Order_CreatesOrder` — Send a valid OrderCreateDto as an admin. Verify the response is 200 OK, the response body contains all fields including server-generated `Id` and `OrderDate`, `Status` is `"Pending"`, and the order is persisted in the repository.

#### Validation Failures
- **AC-2:** `Post_Order_WithoutRequiredProperties_ReturnsBadRequest` — Send an OrderCreateDto missing required fields (`CustomerId`, `TotalAmount`, or `ShippingAddress`). Verify the response is 400 Bad Request with a descriptive error message.
- **AC-3:** `Post_Order_WithExceededMaxLength_ReturnsBadRequest` — Send an OrderCreateDto where `ShippingAddress` exceeds 200 characters or `Status` exceeds 50 characters. Verify the response is 400 Bad Request.
- **AC-4:** `Post_Order_WithInvalidCustomerId_ReturnsBadRequest` — Send an OrderCreateDto with a `CustomerId` that does not reference an existing Customer. Verify the response is 400 Bad Request with a message indicating the invalid customer reference.
- **AC-5:** `Post_Order_WithZeroTotalAmount_ReturnsBadRequest` — Send an OrderCreateDto with `TotalAmount` set to 0 or a negative value. Verify the response is 400 Bad Request.

#### Authorization Failures
- **AC-6:** `Post_Order_WithoutAuthentication_ReturnsUnauthorized` — Send a request without an authentication token. Verify the response is 401 Unauthorized.
- **AC-7:** `Post_Order_AsRegularUser_ReturnsForbidden` — Send a valid OrderCreateDto as a non-admin user. Verify the response is 403 Forbidden.

#### Error Handling
- **AC-8:** `Post_Order_RepositoryError_ReturnsInternalServerError` — Simulate a repository failure during order creation. Verify the response is 500 Internal Server Error.

## 7. Notes for Dev Agent

### Implementation Hints
- The Customer entity and `ICustomerRepository` already exist in the codebase — reuse them for the foreign key lookup.
- `Id` should be generated server-side (e.g., `Guid.NewGuid()`).
- `OrderDate` must be set server-side to `DateTime.UtcNow` — do not accept it from the client.
- `Status` defaults to `"Pending"` if not provided in the request.

### Custom Validation
- Use `[Range(0.01, double.MaxValue)]` or equivalent for `TotalAmount` to enforce the greater-than-zero constraint.
- Use `[MaxLength(200)]` for `ShippingAddress` and `[MaxLength(50)]` for `Status`.
- Standard validation attributes should suffice; no custom validation attributes are needed.

### Ports Needed
- `IOrderRepository` — Create and persist orders.
- `ICustomerRepository` — Verify that the referenced CustomerId exists. Already exists in the codebase.
- `IUserAuthorizationService` — Verify the current user has admin access.

### Deviations from Standard Patterns
- None — this follows the standard create pattern.

---

*Generated by the requirements agent on 2026-04-01*

### With Skill

# Requirement: Create Order

## 1. Overview

Creates a new order in the system. Only administrators can create orders. The request must include a valid customer reference. The server generates the `Id` and `OrderDate`, and `Status` defaults to `"Pending"` if not provided.

## 2. Domain Entity

### Entity: Order
| Property | Type | Required | Constraints | Description |
|----------|------|----------|-------------|-------------|
| Id | Guid | Yes (server-generated) | — | Unique identifier |
| CustomerId | Guid | Yes | Must reference existing Customer | Reference to the customer placing the order |
| OrderDate | DateTime | Yes (server-generated) | — | Date and time the order was created, set to UtcNow |
| TotalAmount | decimal | Yes | Must be > 0 | Total monetary amount of the order |
| Status | string | No (defaults to "Pending") | MaxLength(50) | Current status of the order |
| ShippingAddress | string | Yes | MaxLength(200) | Delivery address for the order |

### Related Entities
- **Customer** (many-to-one via `CustomerId`) — Each order belongs to one customer. The Customer entity already exists in the codebase.

## 3. Operation

- **HTTP Method:** POST
- **Route:** `/orders`
- **Authorization:** Admin only
- **Description:** Creates a new order in the system.

### Business Rules
1. The referenced `CustomerId` must correspond to an existing Customer.
2. The server generates the `Id` for the new order.
3. `OrderDate` is set server-side to `DateTime.UtcNow`.
4. `Status` defaults to `"Pending"` if not provided.

### Validation Rules
1. `CustomerId` is required and must reference an existing Customer.
2. `TotalAmount` is required and must be greater than zero.
3. `ShippingAddress` is required and must not exceed 200 characters.
4. `Status`, if provided, must not exceed 50 characters.

## 4. API Contract

### Request Body (OrderCreateDto)

```json
{
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "totalAmount": 249.99,
  "status": "Pending",
  "shippingAddress": "123 Main Street, Springfield, IL 62704"
}
```

### Success Response (200 OK - OrderDetailsViewDto)

```json
{
  "id": "a1b2c3d4-5678-9012-abcd-ef3456789012",
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "orderDate": "2026-04-01T10:00:00Z",
  "totalAmount": 249.99,
  "status": "Pending",
  "shippingAddress": "123 Main Street, Springfield, IL 62704"
}
```

### Error Responses

| Status Code | Condition | Example Detail |
|-------------|-----------|----------------|
| 400 Bad Request | Missing required fields | "TotalAmount is required." |
| 400 Bad Request | Business rule violation (e.g., invalid foreign key) | "Invalid customer - CustomerId does not reference an existing Customer." |
| 400 Bad Request | TotalAmount is not greater than zero | "TotalAmount must be greater than zero." |
| 401 Unauthorized | No authentication token | — |
| 403 Forbidden | Insufficient permissions | — |
| 500 Internal Server Error | Unexpected error | — |

## 5. Sequence Diagrams

### Happy Path

```mermaid
sequenceDiagram
    participant Client
    participant Controller as OrdersApiController
    participant Handler as OrderCreateHandler
    participant AuthService as IUserAuthorizationService
    participant CustRepo as ICustomerRepository
    participant OrdRepo as IOrderRepository

    Client->>Controller: POST /orders (OrderCreateDto)
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, dto)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>Handler: Map dto.ToOrder()
    Handler->>CustRepo: Get(dto.CustomerId)
    CustRepo-->>Handler: customer (exists)
    Handler->>OrdRepo: Create(order)
    OrdRepo-->>Handler: order
    Handler->>OrdRepo: SaveChanges()
    Handler-->>Controller: order
    Controller->>Controller: result.ToOrderDetailsViewDto()
    Controller-->>Client: 200 OK (OrderDetailsViewDto)
```

### Authorization Failure

```mermaid
sequenceDiagram
    participant Client
    participant Controller as OrdersApiController
    participant Handler as OrderCreateHandler
    participant AuthService as IUserAuthorizationService

    Client->>Controller: POST /orders (OrderCreateDto)
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, dto)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: false
    Handler-->>Controller: throw UserException.Forbidden()
    Controller-->>Client: 403 Forbidden
```

### Validation Failure — Invalid CustomerId

```mermaid
sequenceDiagram
    participant Client
    participant Controller as OrdersApiController
    participant Handler as OrderCreateHandler
    participant AuthService as IUserAuthorizationService
    participant CustRepo as ICustomerRepository

    Client->>Controller: POST /orders (OrderCreateDto)
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, dto)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>CustRepo: Get(dto.CustomerId)
    CustRepo-->>Handler: null (not found)
    Handler-->>Controller: throw UserException.BadRequest("Invalid customer - ...")
    Controller-->>Client: 400 Bad Request
```

## 6. Acceptance Criteria

#### Happy Path
- **AC-1:** `Post_Order_CreatesOrder` — Send a valid OrderCreateDto as an admin user. Verify the response is 200 OK with an OrderDetailsViewDto containing a server-generated Id, OrderDate set to UtcNow, the provided TotalAmount, CustomerId, ShippingAddress, and Status defaulting to "Pending". Verify the order is persisted in the repository.

#### Validation Failures
- **AC-2:** `Post_Order_WithoutRequiredProperties_ReturnsBadRequest` — Send an OrderCreateDto missing required fields (CustomerId, TotalAmount, or ShippingAddress). Verify the response is 400 Bad Request with an appropriate validation message.
- **AC-3:** `Post_Order_WithExceededMaxLength_ReturnsBadRequest` — Send an OrderCreateDto where ShippingAddress exceeds 200 characters or Status exceeds 50 characters. Verify the response is 400 Bad Request.
- **AC-4:** `Post_Order_WithInvalidCustomerId_ReturnsBadRequest` — Send an OrderCreateDto with a CustomerId that does not reference an existing Customer. Verify the response is 400 Bad Request with a message indicating the invalid customer reference.
- **AC-5:** `Post_Order_WithNegativeTotalAmount_ReturnsBadRequest` — Send an OrderCreateDto with a TotalAmount of zero or a negative value. Verify the response is 400 Bad Request.

#### Authorization Failures
- **AC-6:** `Post_Order_WithoutAuthentication_ReturnsUnauthorized` — Send a request without an authentication token. Verify the response is 401 Unauthorized.
- **AC-7:** `Post_Order_AsRegularUser_ReturnsForbidden` — Send a valid OrderCreateDto as a non-admin user. Verify the response is 403 Forbidden.

#### Error Handling
- **AC-8:** `Post_Order_RepositoryError_ReturnsInternalServerError` — Simulate a repository failure during order creation. Verify the response is 500 Internal Server Error.

## 7. Notes for Dev Agent

### Implementation Hints
- The Customer entity and its repository already exist in the codebase — reuse `ICustomerRepository` for the foreign key existence check.
- `Id` must be server-generated (e.g., `Guid.NewGuid()`).
- `OrderDate` must be set server-side to `DateTime.UtcNow`.
- `Status` must default to `"Pending"` if not provided in the request.

### Custom Validation
- Use `[Range(0.01, (double)decimal.MaxValue)]` or equivalent for `TotalAmount` to enforce greater-than-zero.
- Use `[MaxLength(200)]` for `ShippingAddress` and `[MaxLength(50)]` for `Status`.
- Standard required attributes suffice for `CustomerId`, `TotalAmount`, and `ShippingAddress`.

### Ports Needed
- `IOrderRepository` — persist and retrieve Order entities
- `ICustomerRepository` — verify CustomerId references an existing Customer (already exists in codebase)
- `IUserAuthorizationService` — verify the current user has admin permissions

### Deviations from Standard Patterns
- None — this follows the standard create pattern.

---

*Generated by the requirements agent on 2026-04-01*

### Without Skill

# Requirement Document: Create Order Endpoint

## 1. Overview

This document describes the requirements for the **Create Order** API endpoint. This endpoint allows administrators to create new orders in the system.

## 2. Endpoint Definition

| Property       | Value                  |
|----------------|------------------------|
| **Method**     | POST                   |
| **Route**      | `/api/orders`          |
| **Auth**       | Required (Administrator role) |
| **Content-Type** | `application/json`   |

## 3. Authorization

- Only users with the **Administrator** role are permitted to invoke this endpoint.
- Unauthenticated requests must receive a `401 Unauthorized` response.
- Authenticated users without the Administrator role must receive a `403 Forbidden` response.

## 4. Order Entity

| Property          | Type       | Required | Description                                                            |
|-------------------|------------|----------|------------------------------------------------------------------------|
| `Id`              | `Guid`    | No (server-generated) | Unique identifier for the order. Generated server-side on creation. |
| `CustomerId`      | `Guid`    | Yes      | References an existing `Customer` entity. Must be a valid, existing Customer ID. |
| `OrderDate`       | `DateTime`| No (server-generated) | Timestamp of order creation. Set server-side to `DateTime.UtcNow`.  |
| `TotalAmount`     | `decimal`  | Yes      | Total monetary amount of the order. Must be greater than 0.           |
| `Status`          | `string`   | No (defaults to `"Pending"`) | Current status of the order. Maximum length: 50 characters. |
| `ShippingAddress` | `string`   | Yes      | Delivery address for the order. Maximum length: 200 characters.       |

## 5. Request Body

The client sends a JSON object with the following writable fields:

```json
{
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "totalAmount": 149.99,
  "status": "Pending",
  "shippingAddress": "123 Main Street, Springfield, IL 62704"
}
```

### Field Rules

| Field              | Rule                                                                 |
|--------------------|----------------------------------------------------------------------|
| `customerId`       | Required. Must be a valid GUID referencing an existing Customer.     |
| `totalAmount`      | Required. Must be a decimal value greater than 0.                    |
| `status`           | Optional. Defaults to `"Pending"` if not provided. Max 50 characters.|
| `shippingAddress`  | Required. Non-empty string. Max 200 characters.                      |

> **Note:** `id` and `orderDate` must NOT be provided in the request body. They are generated server-side. If provided, they should be ignored or the request should be rejected.

## 6. Validation Rules

The following validations must be performed before persisting the order:

1. **CustomerId is required** — return `400 Bad Request` if missing or empty GUID.
2. **CustomerId must reference an existing Customer** — return `400 Bad Request` (or `422 Unprocessable Entity`) if the referenced Customer does not exist.
3. **TotalAmount is required** — return `400 Bad Request` if missing.
4. **TotalAmount must be greater than 0** — return `400 Bad Request` if value is ≤ 0.
5. **ShippingAddress is required** — return `400 Bad Request` if missing or empty.
6. **ShippingAddress max length** — return `400 Bad Request` if longer than 200 characters.
7. **Status max length** — return `400 Bad Request` if provided and longer than 50 characters.

## 7. Server-Generated Fields

Upon successful validation, the server must:

1. Generate a new `Guid` for the `Id` field.
2. Set `OrderDate` to `DateTime.UtcNow`.
3. Set `Status` to `"Pending"` if not provided in the request.

## 8. Response

### 8.1 Success — `201 Created`

On successful creation, the endpoint returns:

- **Status Code:** `201 Created`
- **Location Header:** `/api/orders/{id}` (URI of the newly created resource)
- **Body:** The full Order object including server-generated fields.

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "orderDate": "2026-04-01T12:00:00Z",
  "totalAmount": 149.99,
  "status": "Pending",
  "shippingAddress": "123 Main Street, Springfield, IL 62704"
}
```

### 8.2 Error Responses

| Status Code | Condition                                                  |
|-------------|-------------------------------------------------------------|
| `400`       | Validation failure (missing/invalid fields)                 |
| `401`       | Request is not authenticated                                |
| `403`       | Authenticated user does not have the Administrator role     |
| `422`       | CustomerId does not reference an existing Customer (alternative to 400) |
| `500`       | Unexpected server error                                     |

### 8.3 Error Response Body Format

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "Bad Request",
  "status": 400,
  "errors": {
    "TotalAmount": ["TotalAmount must be greater than 0."],
    "ShippingAddress": ["ShippingAddress is required."]
  }
}
```

## 9. Business Rules Summary

| # | Rule                                                                 |
|---|----------------------------------------------------------------------|
| 1 | Only administrators can create orders.                               |
| 2 | `Id` is server-generated (new GUID).                                 |
| 3 | `OrderDate` is server-generated (`DateTime.UtcNow`).                |
| 4 | `CustomerId` must reference an existing Customer entity.             |
| 5 | `TotalAmount` must be greater than 0.                                |
| 6 | `Status` defaults to `"Pending"` if not provided.                   |
| 7 | `Status` has a maximum length of 50 characters.                     |
| 8 | `ShippingAddress` is required and has a maximum length of 200 chars. |

## 10. Dependencies

- **Customer entity** — must already exist in the system. The `CustomerId` foreign key references the `Customer` table/entity.

## 11. Non-Functional Requirements

- The endpoint should return responses within acceptable latency thresholds (< 500ms under normal load).
- All inputs must be sanitized to prevent injection attacks.
- The operation should be idempotent-safe: repeated calls with the same payload create separate orders (POST is not idempotent by nature).
