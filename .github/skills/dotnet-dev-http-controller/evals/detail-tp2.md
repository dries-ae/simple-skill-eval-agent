## Detail: TP2 — `PATCH endpoint for Products`

### Test Prompt

"Add a PATCH endpoint to the existing ProductsApiController that accepts a ProductPatchDto, calls the product patch handler, maps the result to a ProductDetailsDto, and documents all response types including 404 and 403."

### Generated Output (With Skill)

### Updated `ProductsApiController` with PATCH Endpoint

The PATCH endpoint is added to the existing `ProductsApiController` located at `Adapters/HttpControllers/Products/ProductsApiController.cs`. The controller already inherits from `ControllerBase`, uses `[ApiController]`, `[Authorize]`, `[Route("products")]`, and `[Produces("application/json")]` attributes, and injects handler interfaces via primary constructor.

#### Updated Controller

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using TodoApi.Core.Auth;
using TodoApi.Core.Auth.Mapping;
using TodoApi.Core.Products.Handlers;
using TodoApi.Core.Products.Mapping;

namespace TodoApi.Adapters.HttpControllers.Products;

[ApiController]
[Authorize]
[Route("products")]
[Produces("application/json")]
public class ProductsApiController(
    IProductPatchHandler patchHandler)
    : ControllerBase
{
    [HttpPatch("{resourceId:Guid}")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public async Task<ActionResult<ProductDetailsDto>> Patch(Guid resourceId, ProductPatchDto body)
    {
        var currentUser = User.ToUser();
        var result = await patchHandler.HandleAsync(currentUser, resourceId, body);
        var response = result.ToProductDetailsDto();
        return Ok(response);
    }
}
```

#### Handler Interface

Located at `Core/Products/Handlers/IProductPatchHandler.cs`:

```csharp
namespace TodoApi.Core.Products.Handlers;

public interface IProductPatchHandler
{
    Task<Product> HandleAsync(User currentUser, Guid resourceId, ProductPatchDto body);
}
```

#### DTOs

Located at `Core/Products/ProductPatchDto.cs`:

```csharp
namespace TodoApi.Core.Products;

public class ProductPatchDto
{
    public string? Name { get; set; }
    public string? Description { get; set; }
    public decimal? Price { get; set; }
}
```

Located at `Core/Products/ProductDetailsDto.cs`:

```csharp
namespace TodoApi.Core.Products;

public class ProductDetailsDto
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

#### Mapping Extension

Located at `Core/Products/Mapping/ProductMappingExtensions.cs`:

```csharp
namespace TodoApi.Core.Products.Mapping;

public static class ProductMappingExtensions
{
    public static ProductDetailsDto ToProductDetailsDto(this Product product)
    {
        return new ProductDetailsDto
        {
            Id = product.Id,
            Name = product.Name,
            Description = product.Description,
            Price = product.Price
        };
    }
}
```

### Key Design Decisions (per Skill Guidelines)

- **Controller name**: `ProductsApiController` — follows `{Domain}ApiController` convention.
- **Route**: `[Route("products")]` — lowercase domain name.
- **Primary constructor injection**: `IProductPatchHandler patchHandler` injected via primary constructor.
- **Route constraint**: `[HttpPatch("{resourceId:Guid}")]` — type-safe `Guid` route parameter.
- **DTO naming**: `ProductPatchDto` for input, `ProductDetailsDto` for response — follows `{Domain}{Purpose}Dto` convention.
- **Handler naming**: `IProductPatchHandler` — follows `I{Domain}{Action}Handler` convention.
- **Mapping**: `result.ToProductDetailsDto()` — extension method following `To{Domain}DetailsDto()` convention.
- **User context**: Extracted via `User.ToUser()` and passed to handler for authorization.
- **No business logic in controller**: Controller only extracts user, calls handler, maps result, returns response.
- **Response types documented**: All six status codes (`200`, `400`, `401`, `403`, `404`, `500`) documented with `[ProducesResponseType]`, including the explicitly requested `404 NotFound` and `403 Forbidden`.
- **DTO passed directly**: `ProductPatchDto` is passed directly to the handler without mapping to a command.
- **Folder structure**: Controller in `Adapters/HttpControllers/Products/`, handler interface in `Core/Products/Handlers/`, DTOs in `Core/Products/`, mapping in `Core/Products/Mapping/`.

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 27/27 (100%)
- **Without-skill pass rate:** 7/27 (26%)
- **Guardrails uniquely enforced by the skill:** G2 (route lowercase domain), G3 (folder placement), G6 (class-level Authorize), G7 (Produces attribute), G8 (primary constructor injection), G9 (concise primary constructor syntax), G10 (handler namespace), G13 (DTOs in Core layer), G14 (extension method mapping), G17 (route constraint resourceId:Guid), G18 (ProducesResponseType for all status codes), G19 (ActionResult<T>), G20 (no business logic), G21 (controller flow), G22 (User.ToUser()), G23 (currentUser to handler), G24 (mapping extension method naming), G25 (mapping namespace), G26 (DTO passed directly to handler), G27 (full folder structure)
- **Guardrails violated despite the skill:** None
