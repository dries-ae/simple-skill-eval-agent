# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a requirement document for the Create Order endpoint. The Order entity has these properties: Id (Guid, server-generated), CustomerId (Guid, required, references Customer), OrderDate (DateTime, server-generated to UtcNow), TotalAmount (decimal, required, must be > 0), Status (string, defaults to 'Pending', max 50 chars), and ShippingAddress (string, required, max 200 chars). Only administrators can create orders. The CustomerId must reference an existing Customer entity which already exists in the codebase."
- **Mode:** Natural
- **Skill selected:** `example-skill`
- **Skill applied:** `example-skill`
- **Generated at:** 2026-04-01

## Skill Selection Reasoning

The prompt asks to "Create a requirement document for the Create Order endpoint." The **example-skill** description states it is a "Formatting skill for the requirements agent. Defines the exact structure, sections, naming conventions, and content guidelines for requirement documents. Each document covers exactly ONE API flow. Includes per-operation templates with examples for Create, GetById, GetAll, Patch, Put, and Delete." This is a direct match — the prompt requests a requirement document for a single Create operation, which is exactly the domain this skill covers. No other skill is applicable.

## Generated Output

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
