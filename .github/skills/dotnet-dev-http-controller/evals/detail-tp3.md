## Detail: TP3 — `Invoices GET controller with authorization`

### Test Prompt

"Generate an API controller for the Invoices domain that injects IInvoiceGetHandler and IInvoiceGetByIdHandler via primary constructor. The GET list endpoint should be admin-only, and the GET by ID endpoint should be available to any authenticated user. Place it in the correct folder following the ports and adapters architecture."

### Generated Output (With Skill)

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 22/22 (100%)
- **Without-skill pass rate:** 4/22 (18%)
- **Guardrails uniquely enforced by the skill:** G1 (controller naming {Domain}ApiController), G3 (DTO naming), G4 (mapping extension naming), G8 (folder placement), G9 (handler namespace), G10 (class-level Authorize), G11 (Produces attribute), G12 (ProducesResponseType for all status codes), G13 (ActionResult<T>), G14 (User.ToUser()), G15 (currentUser to handler), G16 (route base path), G17 (route constraint resourceId:Guid), G18 (nameof(UserRole.Admin) for admin roles), G19 (no business logic), G20 (extension method mapping), G21 (LINQ .Select() for collections), G22 (never expose domain models directly)
- **Guardrails violated despite the skill:** None
