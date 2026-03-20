# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a PATCH endpoint to the existing ProductsApiController that accepts a ProductPatchDto, calls the product patch handler, maps the result to a ProductDetailsDto, and documents all response types including 404 and 403."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### ProductPatchDto.cs

```csharp
namespace MyApp.Api.Dtos;

public class ProductPatchDto
{
    public string? Name { get; set; }
    public string? Description { get; set; }
    public decimal? Price { get; set; }
    public string? Category { get; set; }
    public bool? IsActive { get; set; }
}
```

### ProductDetailsDto.cs

```csharp
namespace MyApp.Api.Dtos;

public class ProductDetailsDto
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public bool IsActive { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
}
```

### IProductPatchHandler.cs

```csharp
using MyApp.Domain.Models;

namespace MyApp.Application.Handlers;

public interface IProductPatchHandler
{
    Task<ProductPatchResult> HandleAsync(Guid productId, ProductPatchCommand command);
}
```

### ProductPatchResult.cs

```csharp
using MyApp.Domain.Models;

namespace MyApp.Application.Handlers;

public class ProductPatchResult
{
    public bool IsSuccess { get; set; }
    public bool IsNotFound { get; set; }
    public bool IsForbidden { get; set; }
    public Product? Product { get; set; }
}
```

### ProductsApiController.cs (PATCH endpoint addition)

```csharp
using Microsoft.AspNetCore.Mvc;
using MyApp.Api.Dtos;
using MyApp.Application.Handlers;

namespace MyApp.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsApiController : ControllerBase
{
    private readonly IProductPatchHandler _productPatchHandler;

    public ProductsApiController(IProductPatchHandler productPatchHandler)
    {
        _productPatchHandler = productPatchHandler;
    }

    /// <summary>
    /// Partially updates an existing product.
    /// </summary>
    /// <param name="id">The unique identifier of the product to patch.</param>
    /// <param name="dto">The fields to update on the product.</param>
    /// <returns>The updated product details.</returns>
    [HttpPatch("{id:guid}")]
    [ProducesResponseType(typeof(ProductDetailsDto), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> PatchProduct([FromRoute] Guid id, [FromBody] ProductPatchDto dto)
    {
        var command = new ProductPatchCommand
        {
            Name = dto.Name,
            Description = dto.Description,
            Price = dto.Price,
            Category = dto.Category,
            IsActive = dto.IsActive
        };

        var result = await _productPatchHandler.HandleAsync(id, command);

        if (result.IsNotFound)
        {
            return NotFound();
        }

        if (result.IsForbidden)
        {
            return Forbid();
        }

        if (!result.IsSuccess || result.Product is null)
        {
            return BadRequest();
        }

        var response = new ProductDetailsDto
        {
            Id = result.Product.Id,
            Name = result.Product.Name,
            Description = result.Product.Description,
            Price = result.Product.Price,
            Category = result.Product.Category,
            IsActive = result.Product.IsActive,
            CreatedAt = result.Product.CreatedAt,
            UpdatedAt = result.Product.UpdatedAt
        };

        return Ok(response);
    }
}
```

### ProductPatchCommand.cs

```csharp
namespace MyApp.Application.Handlers;

public class ProductPatchCommand
{
    public string? Name { get; set; }
    public string? Description { get; set; }
    public decimal? Price { get; set; }
    public string? Category { get; set; }
    public bool? IsActive { get; set; }
}
```
