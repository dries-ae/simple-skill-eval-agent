# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate an API controller for the Invoices domain that injects IInvoiceGetHandler and IInvoiceGetByIdHandler via primary constructor. The GET list endpoint should be admin-only, and the GET by ID endpoint should be available to any authenticated user. Place it in the correct folder following the ports and adapters architecture."
- **Mode:** With Skill
- **Skill:** `dotnet-dev-http-controller`
- **Generated at:** March 20, 2026

## Generated Output

### File: `Adapters/HttpControllers/Invoices/InvoicesApiController.cs`

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using TodoApi.Core.Auth;
using TodoApi.Core.Auth.Mapping;
using TodoApi.Core.Invoices.Handlers;
using TodoApi.Core.Invoices.Mapping;

namespace TodoApi.Adapters.HttpControllers.Invoices;

[ApiController]
[Authorize]
[Route("invoices")]
[Produces("application/json")]
public class InvoicesApiController(
    IInvoiceGetHandler getHandler,
    IInvoiceGetByIdHandler getByIdHandler)
    : ControllerBase
{
    [HttpGet]
    [Authorize(Roles = nameof(UserRole.Admin))]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public async Task<ActionResult<IEnumerable<InvoiceDetailsDto>>> Get()
    {
        var result = await getHandler.HandleAsync();
        var response = result.Select(x => x.ToInvoiceDetailsDto());
        return Ok(response);
    }

    [HttpGet("{resourceId:Guid}")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public async Task<ActionResult<InvoiceDetailsDto>> GetById(Guid resourceId)
    {
        var currentUser = User.ToUser();
        var result = await getByIdHandler.HandleAsync(currentUser, resourceId);
        var response = result.ToInvoiceDetailsDto();
        return Ok(response);
    }
}
```
