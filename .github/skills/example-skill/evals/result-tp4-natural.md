# Test Prompt Result

## Metadata
- **Test Prompt:** "Implement the ProductsApiController in C# with endpoints for CRUD operations on the Product entity. Use ASP.NET Core with dependency injection for the IProductRepository and IUserAuthorizationService. Include proper error handling and return appropriate status codes."
- **Mode:** Natural
- **Skill selected:** `none`
- **Skill applied:** `none`
- **Generated at:** April 1, 2026

## Skill Selection Reasoning

The test prompt asks for a C# ASP.NET Core controller implementation — a straightforward code generation task. The only available skill is **example-skill**, which is described as a "Formatting skill for the requirements agent" that "Defines the exact structure, sections, naming conventions, and content guidelines for requirement documents." This skill is about producing requirement documents, not implementing source code. Since no skill matches the intent of writing a C# controller, I selected **none** and generated the output using general programming knowledge.

## Generated Output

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
