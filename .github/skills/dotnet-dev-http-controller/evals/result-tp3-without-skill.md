# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate an API controller for the Invoices domain that injects IInvoiceGetHandler and IInvoiceGetByIdHandler via primary constructor. The GET list endpoint should be admin-only, and the GET by ID endpoint should be available to any authenticated user. Place it in the correct folder following the ports and adapters architecture."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### File: `src/Adapters/Driving/WebApi/Controllers/InvoicesController.cs`

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace WebApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class InvoicesController(
    IInvoiceGetHandler invoiceGetHandler,
    IInvoiceGetByIdHandler invoiceGetByIdHandler) : ControllerBase
{
    /// <summary>
    /// Gets all invoices. Admin only.
    /// </summary>
    [HttpGet]
    [Authorize(Roles = "Admin")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    public async Task<IActionResult> GetAll(CancellationToken cancellationToken)
    {
        var result = await invoiceGetHandler.HandleAsync(cancellationToken);
        return Ok(result);
    }

    /// <summary>
    /// Gets an invoice by its identifier. Available to any authenticated user.
    /// </summary>
    [HttpGet("{id:guid}")]
    [Authorize]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public async Task<IActionResult> GetById(Guid id, CancellationToken cancellationToken)
    {
        var result = await invoiceGetByIdHandler.HandleAsync(id, cancellationToken);

        if (result is null)
        {
            return NotFound();
        }

        return Ok(result);
    }
}
```

### File: `src/Core/Ports/Driving/IInvoiceGetHandler.cs`

```csharp
namespace Core.Ports.Driving;

public interface IInvoiceGetHandler
{
    Task<IEnumerable<InvoiceDto>> HandleAsync(CancellationToken cancellationToken);
}
```

### File: `src/Core/Ports/Driving/IInvoiceGetByIdHandler.cs`

```csharp
namespace Core.Ports.Driving;

public interface IInvoiceGetByIdHandler
{
    Task<InvoiceDto?> HandleAsync(Guid id, CancellationToken cancellationToken);
}
```
