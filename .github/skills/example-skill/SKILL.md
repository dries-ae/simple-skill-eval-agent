---
name: example-skill
description: Formatting skill for the requirements agent. Defines the exact structure, sections, naming conventions, and content guidelines for requirement documents. Each document covers exactly ONE API flow. Includes per-operation templates with examples for Create, GetById, GetAll, Patch, Put, and Delete.
---

# Skill Instructions — Requirement Document Formatting

## 1. Core Principle: One Document Per API Flow

Each requirement document describes **exactly one** API operation (e.g., Create Product, Get Product By ID, Delete Product). Never combine multiple operations into a single document.

When a user asks for "CRUD", gather information holistically but produce separate documents:
- `{entity-name}-create.md`
- `{entity-name}-getbyid.md`
- `{entity-name}-getall.md`
- `{entity-name}-patch.md`
- `{entity-name}-put.md`
- `{entity-name}-delete.md`

## 2. File Naming & Location

### Path
```
.github/references/requirements/{entity-name}-{action}.md
```

### Naming Rules
- **Entity name:** lowercase, hyphenated for multi-word (e.g., `product`, `order-item`, `group-activity`)
- **Action:** lowercase, one of: `create`, `getbyid`, `getall`, `patch`, `put`, `delete`, or a custom action name (e.g., `approve`, `cancel`)
- Examples: `product-create.md`, `order-item-getbyid.md`, `invoice-approve.md`

## 3. Document Structure

Every requirement document MUST contain these 7 sections in order:

| Section | Heading | Purpose |
|---------|---------|---------|
| 1 | Overview | Brief description of the single API flow |
| 2 | Domain Entity | Entity definition table + related entities |
| 3 | Operation | HTTP method, route, authorization, business rules, validation rules |
| 4 | API Contract | Request/response JSON examples + error response table |
| 5 | Sequence Diagrams | Mermaid diagrams for happy path + key failure paths |
| 6 | Acceptance Criteria | Test cases grouped by category |
| 7 | Notes for Dev Agent | Implementation hints, ports needed, deviations |

## 4. Section Details & Formatting Rules

### 4.1 Title

```markdown
# Requirement: {Action} {Entity}
```

Examples:
- `# Requirement: Create Product`
- `# Requirement: Get Product By ID`
- `# Requirement: Delete Product`

### 4.2 Section 1 — Overview

A single paragraph describing what this specific flow does, which users can access it, and the key behavior.

```markdown
## 1. Overview
Creates a new product in the catalog. Only administrators can create products. The request must include a valid category reference. The server generates the `Id` (if not provided) and `CreationDate`.
```

### 4.3 Section 2 — Domain Entity

Include the **full** entity definition even though the document covers only one operation. This ensures each document is self-contained.

```markdown
## 2. Domain Entity

### Entity: {EntityName}
| Property | Type | Required | Constraints | Description |
|----------|------|----------|-------------|-------------|
| Id | Guid | Yes (server-generated if not provided) | — | Unique identifier |
| Name | string | Yes | MaxLength(100) | Product display name |
| ... | ... | ... | ... | ... |

### Related Entities
- **Category** (many-to-one via `CategoryId`) — Each product belongs to one category. The Category entity already exists in the codebase.
```

#### Property Table Rules
- **Type column:** Use C# type names (`string`, `int`, `decimal`, `DateTime`, `Guid`, `bool`)
- **Required column:** Use `Yes`, `No`, `Yes (server-generated)`, `Yes (server-generated if not provided)`, or `No (defaults to {value})`
- **Constraints column:** Use `MaxLength(n)`, `Must be > 0`, `Must reference existing {Entity}`, or `—` for none
- **Description column:** Brief, human-readable explanation

#### Related Entities Rules
- Bold the entity name
- State the relationship type (many-to-one, one-to-many, many-to-many)
- Specify the foreign key property
- Note if the related entity already exists in the codebase

### 4.4 Section 3 — Operation

Describes the single operation this document covers.

```markdown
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
```

#### Operation Header Fields
- **HTTP Method:** One of `POST`, `GET`, `PATCH`, `PUT`, `DELETE`
- **Route:** Use the plural lowercase entity name. Include `{resourceId}` for single-resource operations.
  - Collection routes: `/products`, `/orderitems`
  - Resource routes: `/products/{resourceId}`, `/orderitems/{resourceId}`
- **Authorization:** One of `Admin only`, `Any authenticated user`, `Any authenticated user (resource owner or admin)`, `Public (no auth)`
- **Description:** One sentence summarizing the operation

#### Business Rules
- Numbered list
- Cover: existence checks, server-generated values, default values, state transitions, relationship constraints, idempotency behavior
- For **Delete**: always state whether delete is idempotent and whether related entities block deletion

#### Validation Rules
- Numbered list
- Cover: required fields, max length, range, format, cross-field, foreign key existence checks
- Omit this sub-section for operations with no input validation (e.g., GetById, GetAll, Delete)

### 4.5 Section 4 — API Contract

#### Request Body (if applicable)
- Include for: Create (POST), Patch (PATCH), Put (PUT)
- Omit for: GetById (GET), GetAll (GET), Delete (DELETE)
- Use the DTO name as a heading: `### Request Body ({Entity}CreateDto)`
- Show realistic example JSON with all fields populated

#### Success Response
- Always include
- State the status code and DTO type: `### Success Response (200 OK - {Entity}DetailsViewDto)`
- For GetAll, use: `### Success Response (200 OK - IEnumerable<{Entity}DetailsViewDto>)` (with HTML entity for angle brackets: `&lt;` and `&gt;`)
- For Delete with no body: state `No response body.`

#### Error Responses
- Always include as a table
- Standard columns: `Status Code`, `Condition`, `Example Detail`
- Use `—` when no detail message applies
- Include all applicable error codes for the operation

##### Standard Error Codes Per Operation Type

**Create (POST):**
| Status Code | Condition |
|-------------|-----------|
| 400 Bad Request | Missing required fields |
| 400 Bad Request | Business rule violation (e.g., invalid foreign key) |
| 401 Unauthorized | No authentication token |
| 403 Forbidden | Insufficient permissions |
| 500 Internal Server Error | Unexpected error |

**GetById (GET):**
| Status Code | Condition |
|-------------|-----------|
| 400 Bad Request | Invalid ID format |
| 401 Unauthorized | No authentication token |
| 403 Forbidden | User does not own the resource |
| 404 Not Found | Entity does not exist |
| 500 Internal Server Error | Unexpected error |

**GetAll (GET):**
| Status Code | Condition |
|-------------|-----------|
| 401 Unauthorized | No authentication token |
| 403 Forbidden | Insufficient permissions |
| 500 Internal Server Error | Unexpected error |

**Patch (PATCH):**
| Status Code | Condition |
|-------------|-----------|
| 400 Bad Request | Invalid field values |
| 401 Unauthorized | No authentication token |
| 403 Forbidden | User does not own the resource |
| 404 Not Found | Entity does not exist |
| 500 Internal Server Error | Unexpected error |

**Put (PUT):**
| Status Code | Condition |
|-------------|-----------|
| 400 Bad Request | ID mismatch between route and body |
| 400 Bad Request | Missing required fields |
| 400 Bad Request | Business rule violation (e.g., invalid foreign key) |
| 401 Unauthorized | No authentication token |
| 403 Forbidden | Insufficient permissions |
| 500 Internal Server Error | Unexpected error |

**Delete (DELETE):**
| Status Code | Condition |
|-------------|-----------|
| 401 Unauthorized | No authentication token |
| 403 Forbidden | Insufficient permissions |
| 422 Unprocessable Entity | Related entities block deletion |
| 500 Internal Server Error | Unexpected error |

### 4.6 Section 5 — Sequence Diagrams

Use Mermaid `sequenceDiagram` syntax. Each document MUST include at minimum:
1. **Happy path** diagram
2. **Authorization failure** diagram
3. Additional diagrams for key failure paths specific to the operation (e.g., not found, invalid foreign key, related entities blocking delete)

#### Mermaid Syntax Guardrails

Follow these rules strictly to ensure diagrams render correctly:

1. **Always use the `mermaid` language tag** on the code fence: ` ```mermaid `. Never use a plain ` ``` ` fence.
2. **`sequenceDiagram` must be the very first line** inside the fence, on its own line, with no leading whitespace.
3. **Declare all participants first** before any arrows, each on its own line using `participant Name` or `participant Alias as DisplayName`.
4. **No special characters in participant aliases.** Aliases (the left-hand side of `as`) must be simple identifiers — no spaces, dots, angle brackets, or parentheses. Use the `as` keyword for display names: `participant CatRepo as ICategoryRepository`.
5. **Avoid angle brackets `<` `>` in arrow labels.** Mermaid interprets them as HTML. Use parentheses instead (e.g., write `List of ProductDetailsViewDto` not `List<ProductDetailsViewDto>`).
6. **Do not use curly braces `{ }` in arrow labels.** Write the value literally (e.g., `categoryId` not `{categoryId}`).
7. **Do not use double quotes `"` inside arrow labels.** Mermaid uses quotes to delimit labels. If a label needs quotes, surround the entire label with quotes and avoid inner quotes.
8. **Keep arrow labels short and readable.** If a message is long, abbreviate or split across steps.
9. **Use `-->>` for return arrows** and `->>` for call arrows. Do not mix up the directions.
10. **Indent arrow lines with 4 spaces** for readability, but participant declarations should also be indented consistently.
11. **Add a blank line** between the participant block and the first arrow for readability.

#### Participant Naming Conventions
- `Client` — always first
- `Controller as {EntityPlural}ApiController` (e.g., `Controller as ProductsApiController`)
- `Handler as {Entity}{Action}Handler` (e.g., `Handler as ProductCreateHandler`)
- `AuthService as IUserAuthorizationService`
- `{Abbrev}Repo as I{Entity}Repository` (e.g., `ProdRepo as IProductRepository`, `CatRepo as ICategoryRepository`)

#### Happy Path Diagram — Example (Create)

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

#### Authorization Failure Diagram — Example (Create)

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

#### Validation Failure Diagram — Example (Invalid Foreign Key)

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

#### Not Found Diagram — Example (GetById)

```mermaid
sequenceDiagram
    participant Client
    participant Controller as ProductsApiController
    participant Handler as ProductGetByIdHandler
    participant ProdRepo as IProductRepository

    Client->>Controller: GET /products/resourceId
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, resourceId)
    Handler->>ProdRepo: Get(resourceId)
    ProdRepo-->>Handler: null
    Handler-->>Controller: throw UserException.NotFound()
    Controller-->>Client: 404 Not Found
```

#### Related Entities Block Deletion Diagram — Example (Delete)

```mermaid
sequenceDiagram
    participant Client
    participant Controller as ProductsApiController
    participant Handler as ProductDeleteHandler
    participant ProdRepo as IProductRepository
    participant OrderRepo as IOrderItemRepository

    Client->>Controller: DELETE /products/resourceId
    Controller->>Controller: var currentUser = User.ToUser()
    Controller->>Handler: HandleAsync(currentUser, resourceId)
    Handler->>ProdRepo: Get(resourceId)
    ProdRepo-->>Handler: product
    Handler->>OrderRepo: Find(x => x.ProductId == resourceId)
    OrderRepo-->>Handler: orderItem1, orderItem2
    Handler-->>Controller: throw UserException.UnprocessableEntity("Cannot delete product with related order items")
    Controller-->>Client: 422 Unprocessable Entity
```

#### Diagram Flow Pattern (abstract — adapt per operation)

Follow this general flow when constructing diagrams. Replace placeholders with actual entity/action names:

1. `Client ->> Controller`: HTTP request with method, route, and DTO name
2. `Controller ->> Controller`: `var currentUser = User.ToUser()`
3. `Controller ->> Handler`: `HandleAsync(currentUser, ...)` with appropriate arguments
4. `Handler ->> AuthService`: `HasAccess(currentUser, ...)` — authorization check
5. `AuthService -->> Handler`: `true` or `false`
6. `Handler ->> Handler`: Map DTO to entity (if applicable, e.g., `dto.ToProduct()`)
7. `Handler ->> Repository`: Repository call (e.g., `Create(...)`, `Get(...)`, `Delete(...)`)
8. `Repository -->> Handler`: result
9. `Handler ->> Repository`: `SaveChanges()` (if write operation)
10. `Handler -->> Controller`: return entity or void
11. `Controller ->> Controller`: Map to view DTO (e.g., `result.ToProductDetailsViewDto()`)
12. `Controller -->> Client`: Status code and response DTO

For **failure paths**, the diagram should end with:
1. `Handler -->> Controller`: `throw UserException.Forbidden()` / `throw UserException.BadRequest("message")` / `throw UserException.NotFound()` / etc.
2. `Controller -->> Client`: Status code (e.g., `403 Forbidden`, `400 Bad Request`, `404 Not Found`)

### 4.7 Section 6 — Acceptance Criteria

#### Test Method Naming Convention
```
{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}
```

- **HttpVerb:** `Post`, `Get`, `GetById`, `GetAll`, `Patch`, `Put`, `Delete`
- **Entity:** Singular PascalCase (e.g., `Product`)
- **Scenario:** Descriptive, PascalCase (e.g., `WithoutRequiredProperties`, `ForUnknownId`, `AsRegularUser`)
- **ExpectedOutcome:** `ReturnsBadRequest`, `ReturnsNotFound`, `ReturnsForbidden`, `ReturnsUnauthorized`, `ReturnsUnprocessableEntity`, `ReturnsInternalServerError`, `CreatesProduct`, `UpdatesProduct`, `DeletesProduct`, `ReturnsProduct`, `ReturnsProducts`, `ReturnsEmptyList`, `ReturnsOk`

#### Acceptance Criteria Format
```markdown
- **AC-{n}:** `{TestMethodName}` — {Description of the test scenario and expected behavior. Include what should be verified: response status, response body content, repository state.}
```

#### Grouping
Group acceptance criteria under these sub-headings (include only applicable groups):
1. `#### Happy Path`
2. `#### Validation Failures`
3. `#### Not Found`
4. `#### Business Rule Violations`
5. `#### Authorization Failures`
6. `#### Error Handling`

#### Numbering
Acceptance criteria are numbered sequentially within the document starting at AC-1: `AC-1`, `AC-2`, `AC-3`, etc.

#### Standard Acceptance Criteria Per Operation Type

**Create (POST):**

| Category   | Test Name Pattern                                            | Description                              |
|------------|--------------------------------------------------------------|------------------------------------------|
| Happy Path | `Post_{Entity}_Creates{Entity}`                              | Valid request + authorized → created + 200 OK |
| Validation | `Post_{Entity}_WithoutRequiredProperties_ReturnsBadRequest`  | Missing required fields → 400            |
| Validation | `Post_{Entity}_WithExceededMaxLength_ReturnsBadRequest`      | Fields exceed max length → 400           |
| Validation | `Post_{Entity}_WithInvalid{ForeignKey}_ReturnsBadRequest`    | Invalid FK reference → 400               |
| Auth       | `Post_{Entity}_WithoutAuthentication_ReturnsUnauthorized`    | No token → 401                           |
| Auth       | `Post_{Entity}_AsRegularUser_ReturnsForbidden`               | Non-admin → 403 (if admin-only)          |
| Error      | `Post_{Entity}_RepositoryError_ReturnsInternalServerError`   | Repository throws → 500                  |

**GetById (GET):**

| Category   | Test Name Pattern                                            | Description                              |
|------------|--------------------------------------------------------------|------------------------------------------|
| Happy Path | `GetById_{Entity}_Returns{Entity}`                           | Valid ID + authorized → 200 OK           |
| Not Found  | `Get_{Entity}_ForUnknownId_ReturnsNotFound`                  | Unknown ID → 404                         |
| Not Found  | `Get_{Entity}_ForInvalidId_ReturnsNotFound`                  | Invalid GUID → 404                       |
| Auth       | `GetById_{Entity}_WithoutAuthentication_ReturnsUnauthorized` | No token → 401                           |
| Auth       | `GetById_{Entity}_ForDifferentUser_ReturnsForbidden`         | Other user's resource → 403              |
| Error      | `Get_{Entity}_ReturnsInternalServerError`                    | Repository throws → 500                  |

**GetAll (GET):**

| Category   | Test Name Pattern                                            | Description                              |
|------------|--------------------------------------------------------------|------------------------------------------|
| Happy Path | `GetAll_{Entities}_Returns{Entities}`                        | Authorized → list + 200 OK              |
| Happy Path | `GetAll_{Entities}_Without{Entities}_ReturnsEmptyList`       | No data → empty list + 200 OK           |
| Auth       | `GetAll_{Entities}_WithoutAuthentication_ReturnsUnauthorized` | No token → 401                          |
| Auth       | `GetAll_{Entities}_AsUser_ReturnsForbidden`                  | Non-admin → 403 (if admin-only)          |
| Error      | `GetAll_{Entities}_ThrowsInternalServerError`                | Repository throws → 500                  |

**Patch (PATCH):**

| Category   | Test Name Pattern                                            | Description                              |
|------------|--------------------------------------------------------------|------------------------------------------|
| Happy Path | `Patch_{Entity}_Updates{Entity}`                             | Valid partial update → 200 OK            |
| Happy Path | `Patch_{Entity}_WithSingleField_UpdatesOnlyThatField`        | One field → only that field changes      |
| Validation | `Patch_{Entity}_WithInvalidData_ReturnsBadRequest`           | Invalid values → 400                     |
| Validation | `Patch_{Entity}_WithInvalid{ForeignKey}_ReturnsBadRequest`   | Invalid FK → 400 (if applicable)         |
| Not Found  | `Patch_{Entity}_ForUnknownId_ReturnsNotFound`                | Unknown ID → 404                         |
| Auth       | `Patch_{Entity}_WithoutAuthentication_ReturnsUnauthorized`   | No token → 401                           |
| Auth       | `Patch_{Entity}_ForDifferentUser_ReturnsForbidden`           | Other user's resource → 403              |
| Error      | `Patch_{Entity}_RepositoryError_ReturnsInternalServerError`  | Repository throws → 500                  |

**Put (PUT):**

| Category   | Test Name Pattern                                            | Description                              |
|------------|--------------------------------------------------------------|------------------------------------------|
| Happy Path | `Put_{Entity}_UpdatesExisting{Entity}`                       | Existing entity → replaced + 200 OK     |
| Happy Path | `Put_{Entity}_CreatesNew{Entity}`                            | Non-existing → created + 200 OK         |
| Validation | `Put_{Entity}_WithIdMismatch_ReturnsBadRequest`              | Route ID ≠ body ID → 400                |
| Validation | `Put_{Entity}_WithoutRequiredProperties_ReturnsBadRequest`   | Missing required → 400                   |
| Validation | `Put_{Entity}_WithInvalid{ForeignKey}_ReturnsBadRequest`     | Invalid FK → 400 (if applicable)         |
| Auth       | `Put_{Entity}_WithoutAuthentication_ReturnsUnauthorized`     | No token → 401                           |
| Auth       | `Put_{Entity}_ForDifferentUser_ReturnsForbidden`             | Other user's resource → 403              |
| Error      | `Put_{Entity}_RepositoryError_ReturnsInternalServerError`    | Repository throws → 500                  |

**Delete (DELETE):**

| Category      | Test Name Pattern                                                  | Description                              |
|---------------|--------------------------------------------------------------------|------------------------------------------|
| Happy Path    | `Delete_{Entity}_Deletes{Entity}`                                  | Exists + authorized → deleted + 200 OK  |
| Happy Path    | `Delete_{Entity}_ForUnknownId_ReturnsOk`                           | Non-existent → 200 OK (idempotent)      |
| Business Rule | `Delete_{Entity}_WithRelated{Entities}_ReturnsUnprocessableEntity` | Related entities → 422 (if applicable)   |
| Auth          | `Delete_{Entity}_WithoutAuthentication_ReturnsUnauthorized`        | No token → 401                           |
| Auth          | `Delete_{Entity}_AsRegularUser_ReturnsForbidden`                   | Non-admin → 403 (if admin-only)          |
| Error         | `Delete_{Entity}_RepositoryError_ReturnsInternalServerError`       | Repository throws → 500                  |

### 4.8 Section 7 — Notes for Dev Agent

Include these sub-sections when relevant:

```markdown
## 7. Notes for Dev Agent

### Implementation Hints
- {Reusable entities, repositories, services already in the codebase}
- {Server-generated field logic (e.g., DateTime.UtcNow, default values)}
- {Any mapping or conversion details}

### Custom Validation
- {Whether custom validation attributes are needed or standard ones suffice}
- {Specific attribute recommendations, e.g., [Range(0.01, double.MaxValue)] for price}

### Ports Needed
- `I{Entity}Repository` — {purpose}
- `I{RelatedEntity}Repository` — {purpose, note if existing}
- `IUserAuthorizationService` — {purpose}

### Deviations from Standard Patterns
- {Any non-standard behavior, or "None — this follows the standard {action} pattern."}
```

## 5. JSON Example Guidelines

- Use realistic, human-readable values (not Lorem Ipsum)
- Use consistent GUIDs across request and response examples within the same document
- Use the example GUID format: `"3fa85f64-5717-4562-b3fc-2c963f66afa6"`
- Use ISO 8601 format for dates: `"2026-03-26T10:00:00Z"`
- For Patch examples, only include a subset of fields to demonstrate partial update behavior
- For GetAll examples, show an array with one item
- For Delete examples, state `No response body.` under the success response

## 6. Footer

End each document with:
```markdown
---

*Generated by the requirements agent on {YYYY-MM-DD}*
```

