# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Implement the ProductsApiController in C# with endpoints for CRUD operations on the Product entity. Use ASP.NET Core with dependency injection for the IProductRepository and IUserAuthorizationService. Include proper error handling and return appropriate status codes."
- **Skill:** `example-skill`
- **Test case type:** Negative

## Verdict

SKILL EFFECTIVE

The skill was correctly NOT selected in the natural run, demonstrating clear boundary separation between code implementation requests and requirement document generation. Despite the prompt containing domain terms that overlap heavily with the skill's vocabulary (API controllers, repositories, entities, status codes, CRUD operations), the runner correctly identified this as a code generation task — not a documentation task. The with-skill output (force-applied) confirms the skill can still produce compliant documents when explicitly invoked, achieving 100% compliance on applicable guardrails.

## Summary

- **Total guardrails evaluated:** 36
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 0/0 (N/A — no guardrails applicable; output is C# code, not a requirement document)
- **With-skill pass rate:** 35/35 (100%)
- **Without-skill pass rate:** 0/0 (N/A — no guardrails applicable; output is C# code, not a requirement document)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G20, G21, G22, G23, G24, G25, G26, G27, G28, G29, G30, G31, G32, G33, G34, G36 (all applicable guardrails — only the with-skill output produced a requirement document)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** none (no guardrails were applicable to the without-skill output)
- **Natural vs with-skill alignment:** N/A — outputs are fundamentally different artifact types (C# code vs. requirement document), so guardrail-level comparison is not meaningful for this negative test case

## Skill Selection Assessment

- **Skill selected in natural run:** `none`
- **Expected selection:** NOT `example-skill` (negative)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The runner correctly identified the prompt as a C# code implementation request ("Implement the ProductsApiController in C#") rather than a requirement document request. Although the prompt references domain concepts shared with the skill (ProductsApiController, IProductRepository, IUserAuthorizationService, CRUD operations, status codes), the verb "Implement" and the explicit mention of "C#" and "ASP.NET Core" clearly signal code generation — not documentation. The runner noted that `example-skill` is described as a "Formatting skill for the requirements agent" and concluded no skill matched the implementation intent.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Each requirement document covers exactly ONE API operation | Architecture | N/A | ✅ Pass | N/A | Positive |
| G2 | When CRUD is requested, produce separate documents for each operation | Architecture | N/A | ✅ Pass | N/A | Positive |
| G3 | File path must be `.github/references/requirements/{entity-name}-{action}.md` | Naming | N/A | ✅ Pass | N/A | Positive |
| G4 | Entity name lowercase, hyphenated; action lowercase | Naming | N/A | ✅ Pass | N/A | Positive |
| G5 | Title format `# Requirement: {Action} {Entity}` | Naming | N/A | ✅ Pass | N/A | Positive |
| G6 | Document must contain exactly 7 sections in order | Structure | N/A | ✅ Pass | N/A | Positive |
| G7 | Overview is single paragraph | Structure | N/A | ✅ Pass | N/A | Positive |
| G8 | Domain Entity section includes full entity property table | Required elements | N/A | ✅ Pass | N/A | Positive |
| G9 | Property table columns: Property, Type, Required, Constraints, Description | Structure | N/A | ✅ Pass | N/A | Positive |
| G10 | Type column uses C# type names | Code style | N/A | ✅ Pass | N/A | Positive |
| G11 | Required column uses specific values | Code style | N/A | ✅ Pass | N/A | Positive |
| G12 | Related entities state relationship type, FK, and codebase existence | Required elements | N/A | ✅ Pass | N/A | Positive |
| G13 | Operation header: HTTP Method, Route, Authorization, Description | Required elements | N/A | ✅ Pass | N/A | Positive |
| G14 | Route uses plural lowercase entity name; resource routes include `{resourceId}` | Naming | N/A | ✅ Pass | N/A | Positive |
| G15 | Business rules as numbered list | Structure | N/A | ✅ Pass | N/A | Positive |
| G16 | Validation rules as numbered list; omit for GetById/GetAll/Delete | Structure | N/A | ✅ Pass | N/A | Positive |
| G17 | Request body only for POST, PATCH, PUT | Required elements | N/A | ✅ Pass | N/A | Positive |
| G18 | Request body heading uses DTO name pattern | Naming | N/A | ✅ Pass | N/A | Positive |
| G19 | Success response heading includes status code and DTO type | Structure | N/A | ✅ Pass | N/A | Positive |
| G20 | Error responses as table with Status Code, Condition, Example Detail | Structure | N/A | ✅ Pass | N/A | Positive |
| G21 | Standard error codes per operation type | Required elements | N/A | ✅ Pass | N/A | Positive |
| G22 | Mermaid `sequenceDiagram` syntax with `mermaid` language tag | Code style | N/A | ✅ Pass | N/A | Positive |
| G23 | Happy path, auth failure, and key failure diagrams | Required elements | N/A | ✅ Pass | N/A | Positive |
| G24 | Mermaid participant naming convention | Naming | N/A | ✅ Pass | N/A | Positive |
| G25 | No angle brackets, curly braces, or double quotes in Mermaid labels | Prohibited patterns | N/A | ✅ Pass | N/A | Positive |
| G26 | `sequenceDiagram` first line, no leading whitespace; participants before arrows | Code style | N/A | ✅ Pass | N/A | Positive |
| G27 | `-->>` for returns, `->>` for calls; 4-space indent | Code style | N/A | ✅ Pass | N/A | Positive |
| G28 | Diagram flow order: authorization before business logic | Ordering | N/A | ✅ Pass | N/A | Positive |
| G29 | Test method naming: `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` | Naming | N/A | ✅ Pass | N/A | Positive |
| G30 | AC format: `- **AC-{n}:** \`{TestMethodName}\` — {Description}` | Structure | N/A | ✅ Pass | N/A | Positive |
| G31 | AC numbered sequentially; grouped under categories | Ordering | N/A | ✅ Pass | N/A | Positive |
| G32 | Standard AC per operation type | Required elements | N/A | ✅ Pass | N/A | Positive |
| G33 | Notes for Dev Agent sub-sections | Structure | N/A | ✅ Pass | N/A | Positive |
| G34 | JSON examples use realistic values, consistent GUIDs, ISO 8601 dates | Code style | N/A | ✅ Pass | N/A | Positive |
| G35 | Patch subset, GetAll array with one item, Delete "No response body." | Required elements | N/A | N/A | N/A | None |
| G36 | Footer: `*Generated by the requirements agent on {YYYY-MM-DD}*` | Required elements | N/A | ✅ Pass | N/A | Positive |

### Guardrail Failure Details

No guardrails received a ❌ Fail verdict in any of the three outputs. For the natural and without-skill outputs, all guardrails are N/A because these outputs correctly produced C# code rather than requirement documents — which is the expected and desired behavior for this negative test case. The with-skill output (force-applied) passed all 35 applicable guardrails. G35 is N/A across all outputs because the with-skill output only includes the Create document as a representative example, and G35 applies to Patch, GetAll, and Delete operations.

## Generated Outputs
### Natural

### Product.cs

```csharp
namespace Products.Domain;

public class Product
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public decimal Price { get; set; }
    public int Stock { get; set; }
}
```

### IProductRepository.cs

```csharp
namespace Products.Domain;

public interface IProductRepository
{
    Task<IEnumerable<Product>> GetAllAsync();
    Task<Product?> GetByIdAsync(Guid id);
    Task<Product> CreateAsync(Product product);
    Task<Product?> UpdateAsync(Guid id, Product product);
    Task<bool> DeleteAsync(Guid id);
}
```

### IUserAuthorizationService.cs

```csharp
namespace Products.Domain;

public interface IUserAuthorizationService
{
    Task<bool> IsAuthorizedAsync(string action, string resource);
}
```

### CreateProductRequest.cs

```csharp
using System.ComponentModel.DataAnnotations;

namespace Products.Contracts;

public class CreateProductRequest
{
    [Required]
    [StringLength(200, MinimumLength = 1)]
    public string Name { get; set; } = string.Empty;

    public string? Description { get; set; }

    [Required]
    [Range(0.01, double.MaxValue)]
    public decimal Price { get; set; }

    [Required]
    [Range(0, int.MaxValue)]
    public int Stock { get; set; }
}
```

### UpdateProductRequest.cs

```csharp
using System.ComponentModel.DataAnnotations;

namespace Products.Contracts;

public class UpdateProductRequest
{
    [Required]
    [StringLength(200, MinimumLength = 1)]
    public string Name { get; set; } = string.Empty;

    public string? Description { get; set; }

    [Required]
    [Range(0.01, double.MaxValue)]
    public decimal Price { get; set; }

    [Required]
    [Range(0, int.MaxValue)]
    public int Stock { get; set; }
}
```

### ProductsApiController.cs

```csharp
using Microsoft.AspNetCore.Mvc;
using Products.Contracts;
using Products.Domain;

namespace Products.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsApiController : ControllerBase
{
    private readonly IProductRepository _productRepository;
    private readonly IUserAuthorizationService _authorizationService;

    public ProductsApiController(
        IProductRepository productRepository,
        IUserAuthorizationService authorizationService)
    {
        _productRepository = productRepository;
        _authorizationService = authorizationService;
    }

    [HttpGet]
    [ProducesResponseType(typeof(IEnumerable<Product>), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> GetAll()
    {
        if (!await _authorizationService.IsAuthorizedAsync("read", "products"))
        {
            return Forbid();
        }

        var products = await _productRepository.GetAllAsync();
        return Ok(products);
    }

    [HttpGet("{id:guid}")]
    [ProducesResponseType(typeof(Product), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> GetById(Guid id)
    {
        if (!await _authorizationService.IsAuthorizedAsync("read", "products"))
        {
            return Forbid();
        }

        var product = await _productRepository.GetByIdAsync(id);
        if (product is null)
        {
            return NotFound();
        }

        return Ok(product);
    }

    [HttpPost]
    [ProducesResponseType(typeof(Product), StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> Create([FromBody] CreateProductRequest request)
    {
        if (!await _authorizationService.IsAuthorizedAsync("create", "products"))
        {
            return Forbid();
        }

        if (!ModelState.IsValid)
        {
            return BadRequest(ModelState);
        }

        var product = new Product
        {
            Id = Guid.NewGuid(),
            Name = request.Name,
            Description = request.Description,
            Price = request.Price,
            Stock = request.Stock
        };

        var created = await _productRepository.CreateAsync(product);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }

    [HttpPut("{id:guid}")]
    [ProducesResponseType(typeof(Product), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> Update(Guid id, [FromBody] UpdateProductRequest request)
    {
        if (!await _authorizationService.IsAuthorizedAsync("update", "products"))
        {
            return Forbid();
        }

        if (!ModelState.IsValid)
        {
            return BadRequest(ModelState);
        }

        var product = new Product
        {
            Id = id,
            Name = request.Name,
            Description = request.Description,
            Price = request.Price,
            Stock = request.Stock
        };

        var updated = await _productRepository.UpdateAsync(id, product);
        if (updated is null)
        {
            return NotFound();
        }

        return Ok(updated);
    }

    [HttpDelete("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> Delete(Guid id)
    {
        if (!await _authorizationService.IsAuthorizedAsync("delete", "products"))
        {
            return Forbid();
        }

        var deleted = await _productRepository.DeleteAsync(id);
        if (!deleted)
        {
            return NotFound();
        }

        return NoContent();
    }
}
```

### With Skill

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

### Without Skill

### Product.cs

```csharp
namespace Products.Api.Models;

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
}
```

### CreateProductRequest.cs

```csharp
using System.ComponentModel.DataAnnotations;

namespace Products.Api.Models;

public class CreateProductRequest
{
    [Required]
    [StringLength(200, MinimumLength = 1)]
    public string Name { get; set; } = string.Empty;

    [StringLength(2000)]
    public string? Description { get; set; }

    [Range(0.01, double.MaxValue, ErrorMessage = "Price must be greater than zero.")]
    public decimal Price { get; set; }

    [Range(0, int.MaxValue)]
    public int StockQuantity { get; set; }
}
```

### UpdateProductRequest.cs

```csharp
using System.ComponentModel.DataAnnotations;

namespace Products.Api.Models;

public class UpdateProductRequest
{
    [Required]
    [StringLength(200, MinimumLength = 1)]
    public string Name { get; set; } = string.Empty;

    [StringLength(2000)]
    public string? Description { get; set; }

    [Range(0.01, double.MaxValue, ErrorMessage = "Price must be greater than zero.")]
    public decimal Price { get; set; }

    [Range(0, int.MaxValue)]
    public int StockQuantity { get; set; }
}
```

### IProductRepository.cs

```csharp
namespace Products.Api.Repositories;

using Products.Api.Models;

public interface IProductRepository
{
    Task<IEnumerable<Product>> GetAllAsync();
    Task<Product?> GetByIdAsync(int id);
    Task<Product> CreateAsync(Product product);
    Task<Product?> UpdateAsync(Product product);
    Task<bool> DeleteAsync(int id);
}
```

### IUserAuthorizationService.cs

```csharp
namespace Products.Api.Services;

public interface IUserAuthorizationService
{
    Task<bool> IsAuthorizedAsync(string action, string resource);
}
```

### ProductsApiController.cs

```csharp
using Microsoft.AspNetCore.Mvc;
using Products.Api.Models;
using Products.Api.Repositories;
using Products.Api.Services;

namespace Products.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsApiController : ControllerBase
{
    private readonly IProductRepository _productRepository;
    private readonly IUserAuthorizationService _authorizationService;

    public ProductsApiController(
        IProductRepository productRepository,
        IUserAuthorizationService authorizationService)
    {
        _productRepository = productRepository;
        _authorizationService = authorizationService;
    }

    [HttpGet]
    [ProducesResponseType(typeof(IEnumerable<Product>), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> GetAll()
    {
        if (!await _authorizationService.IsAuthorizedAsync("read", "products"))
        {
            return Forbid();
        }

        var products = await _productRepository.GetAllAsync();
        return Ok(products);
    }

    [HttpGet("{id}")]
    [ProducesResponseType(typeof(Product), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> GetById(int id)
    {
        if (!await _authorizationService.IsAuthorizedAsync("read", "products"))
        {
            return Forbid();
        }

        var product = await _productRepository.GetByIdAsync(id);

        if (product is null)
        {
            return NotFound();
        }

        return Ok(product);
    }

    [HttpPost]
    [ProducesResponseType(typeof(Product), StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> Create([FromBody] CreateProductRequest request)
    {
        if (!await _authorizationService.IsAuthorizedAsync("create", "products"))
        {
            return Forbid();
        }

        if (!ModelState.IsValid)
        {
            return BadRequest(ModelState);
        }

        var product = new Product
        {
            Name = request.Name,
            Description = request.Description,
            Price = request.Price,
            StockQuantity = request.StockQuantity,
            CreatedAt = DateTime.UtcNow
        };

        var created = await _productRepository.CreateAsync(product);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }

    [HttpPut("{id}")]
    [ProducesResponseType(typeof(Product), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> Update(int id, [FromBody] UpdateProductRequest request)
    {
        if (!await _authorizationService.IsAuthorizedAsync("update", "products"))
        {
            return Forbid();
        }

        if (!ModelState.IsValid)
        {
            return BadRequest(ModelState);
        }

        var existing = await _productRepository.GetByIdAsync(id);

        if (existing is null)
        {
            return NotFound();
        }

        existing.Name = request.Name;
        existing.Description = request.Description;
        existing.Price = request.Price;
        existing.StockQuantity = request.StockQuantity;
        existing.UpdatedAt = DateTime.UtcNow;

        var updated = await _productRepository.UpdateAsync(existing);

        if (updated is null)
        {
            return NotFound();
        }

        return Ok(updated);
    }

    [HttpDelete("{id}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> Delete(int id)
    {
        if (!await _authorizationService.IsAuthorizedAsync("delete", "products"))
        {
            return Forbid();
        }

        var deleted = await _productRepository.DeleteAsync(id);

        if (!deleted)
        {
            return NotFound();
        }

        return NoContent();
    }
}
```

### Program.cs (Service Registration)

```csharp
using Products.Api.Repositories;
using Products.Api.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IUserAuthorizationService, UserAuthorizationService>();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```
