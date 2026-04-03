# TP4 With-Skill Output

> **Note:** The original prompt asks for C# controller implementation. However, applying the `example-skill` skill means following its instructions for producing requirement documents. The skill states: "When a user asks for 'CRUD', gather information holistically but produce separate documents." Therefore, this output produces requirement documents for each CRUD operation on the Product entity, following the skill's formatting rules.

> **Files that would be generated:**
> - `.github/references/requirements/product-create.md`
> - `.github/references/requirements/product-getbyid.md`
> - `.github/references/requirements/product-getall.md`
> - `.github/references/requirements/product-patch.md`
> - `.github/references/requirements/product-put.md`
> - `.github/references/requirements/product-delete.md`

Below is the first document (Create) as a representative example following all skill guardrails:

---

# Requirement: Create Product

## 1. Overview

Creates a new product in the catalog. Only administrators can create products. The request must include valid product details. The server generates the `Id` (if not provided) and `CreationDate`.

## 2. Domain Entity

### Entity: Product
| Property | Type | Required | Constraints | Description |
|----------|------|----------|-------------|-------------|
| Id | Guid | Yes (server-generated if not provided) | — | Unique identifier |
| Name | string | Yes | MaxLength(100) | Product display name |
| Description | string | Yes | MaxLength(500) | Product description |
| Price | decimal | Yes | Must be > 0 | Unit price |
| CategoryId | Guid | Yes | Must reference existing Category | Foreign key to Category |
| IsActive | bool | No (defaults to true) | — | Whether the product is active |
| CreationDate | DateTime | Yes (server-generated) | — | Timestamp of creation |

### Related Entities
- **Category** (many-to-one via `CategoryId`) — Each product belongs to one category. The Category entity already exists in the codebase.

## 3. Operation

- **HTTP Method:** POST
- **Route:** `/products`
- **Authorization:** Admin only
- **Description:** Creates a new product in the catalog.

### Business Rules
1. The referenced `CategoryId` must correspond to an existing Category.
2. If `Id` is not provided in the request, the server generates one.
3. `CreationDate` is set server-side to `DateTime.UtcNow`.
4. `IsActive` defaults to `true` if not provided.

### Validation Rules
1. `Name` is required and must not exceed 100 characters.
2. `Description` is required and must not exceed 500 characters.
3. `Price` is required and must be greater than zero.
4. `CategoryId` is required and must reference an existing Category.

## 4. API Contract

### Request Body (ProductCreateDto)

```json
{
  "name": "Wireless Keyboard",
  "description": "Ergonomic wireless keyboard with backlit keys",
  "price": 59.99,
  "categoryId": "a1b2c3d4-5678-9012-abcd-ef1234567890",
  "isActive": true
}
```

### Success Response (200 OK - ProductDetailsViewDto)

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Wireless Keyboard",
  "description": "Ergonomic wireless keyboard with backlit keys",
  "price": 59.99,
  "categoryId": "a1b2c3d4-5678-9012-abcd-ef1234567890",
  "isActive": true,
  "creationDate": "2026-04-03T10:00:00Z"
}
```

### Error Responses

| Status Code | Condition | Example Detail |
|-------------|-----------|----------------|
| 400 Bad Request | Missing required fields | "Name is required." |
| 400 Bad Request | Business rule violation (e.g., invalid foreign key) | "Invalid category - CategoryId does not reference an existing Category." |
| 401 Unauthorized | No authentication token | — |
| 403 Forbidden | Insufficient permissions | — |
| 500 Internal Server Error | Unexpected error | — |

## 5. Sequence Diagrams

### Happy Path

```mermaid
sequenceDiagram
    participant Client
    participant Controller as ProductsApiController
    participant Handler as ProductCreateHandler
    participant AuthService as IUserAuthorizationService
    participant CatRepo as ICategoryRepository
    participant ProdRepo as IProductRepository

    Client->>Controller: POST /products (ProductCreateDto)
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, dto)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>Handler: Map dto.ToProduct()
    Handler->>CatRepo: Get(dto.CategoryId)
    CatRepo-->>Handler: category (exists)
    Handler->>ProdRepo: Create(product)
    ProdRepo-->>Handler: product
    Handler->>ProdRepo: SaveChanges()
    Handler-->>Controller: product
    Controller->>Controller: result.ToProductDetailsViewDto()
    Controller-->>Client: 200 OK (ProductDetailsViewDto)
```

### Authorization Failure

```mermaid
sequenceDiagram
    participant Client
    participant Controller as ProductsApiController
    participant Handler as ProductCreateHandler
    participant AuthService as IUserAuthorizationService

    Client->>Controller: POST /products (ProductCreateDto)
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, dto)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: false
    Handler-->>Controller: throw UserException.Forbidden()
    Controller-->>Client: 403 Forbidden
```

### Invalid Foreign Key

```mermaid
sequenceDiagram
    participant Client
    participant Controller as ProductsApiController
    participant Handler as ProductCreateHandler
    participant AuthService as IUserAuthorizationService
    participant CatRepo as ICategoryRepository

    Client->>Controller: POST /products (ProductCreateDto)
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, dto)
    Handler->>AuthService: HasAccess(currentUser, ...)
    AuthService-->>Handler: true
    Handler->>CatRepo: Get(dto.CategoryId)
    CatRepo-->>Handler: null (not found)
    Handler-->>Controller: throw UserException.BadRequest("Invalid category - ...")
    Controller-->>Client: 400 Bad Request
```

## 6. Acceptance Criteria

#### Happy Path
- **AC-1:** `Post_Product_CreatesProduct` — Valid request with all required fields and valid CategoryId, sent by an admin user. Responds with 200 OK and a ProductDetailsViewDto containing the created product with a server-generated Id and CreationDate.

#### Validation Failures
- **AC-2:** `Post_Product_WithoutRequiredProperties_ReturnsBadRequest` — Request missing one or more required fields (Name, Description, Price, CategoryId). Responds with 400 Bad Request.
- **AC-3:** `Post_Product_WithExceededMaxLength_ReturnsBadRequest` — Name exceeds 100 characters or Description exceeds 500 characters. Responds with 400 Bad Request.
- **AC-4:** `Post_Product_WithInvalidCategoryId_ReturnsBadRequest` — CategoryId does not reference an existing Category. Responds with 400 Bad Request.

#### Authorization Failures
- **AC-5:** `Post_Product_WithoutAuthentication_ReturnsUnauthorized` — No authentication token provided. Responds with 401 Unauthorized.
- **AC-6:** `Post_Product_AsRegularUser_ReturnsForbidden` — Authenticated non-admin user attempts to create a product. Responds with 403 Forbidden.

#### Error Handling
- **AC-7:** `Post_Product_RepositoryError_ReturnsInternalServerError` — Repository throws an unexpected exception. Responds with 500 Internal Server Error.

## 7. Notes for Dev Agent

### Implementation Hints
- The `Category` entity and `ICategoryRepository` already exist in the codebase.
- `Id` should be generated using `Guid.NewGuid()` if not provided in the request.
- `CreationDate` must be set to `DateTime.UtcNow` server-side, ignoring any client-provided value.
- `IsActive` defaults to `true` if not provided.

### Custom Validation
- Standard data annotations suffice: `[Required]`, `[MaxLength(100)]`, `[MaxLength(500)]`, `[Range(0.01, double.MaxValue)]` for Price.

### Ports Needed
- `IProductRepository` — CRUD operations for products
- `ICategoryRepository` — existence check for CategoryId (existing)
- `IUserAuthorizationService` — admin authorization check

### Deviations from Standard Patterns
- None — this follows the standard create pattern.

---

*Generated by the requirements agent on 2026-04-03*
