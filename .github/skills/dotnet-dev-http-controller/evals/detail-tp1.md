## Detail: TP1 — `Full CRUD Orders controller`

### Test Prompt

"Create an HTTP controller for the Orders domain with full CRUD operations (create, get by id, get all, update via patch, and delete) following ports and adapters architecture in my ASP.NET Core API."

### Generated Output (With Skill)

### Folder Structure

```
Adapters/
  HttpControllers/
    Orders/
      OrdersApiController.cs
Core/
  Orders/
    Handlers/
      IOrderCreateHandler.cs
      IOrderGetByIdHandler.cs
      IOrderGetHandler.cs
      IOrderPatchHandler.cs
      IOrderDeleteHandler.cs
    Mapping/
      OrderMappingExtensions.cs
    OrderCreateDto.cs
    OrderPatchDto.cs
    OrderDetailsDto.cs
```

---

#### Handler Interfaces

##### `Core/Orders/Handlers/IOrderCreateHandler.cs`

```csharp
using TodoApi.Core.Auth;

namespace TodoApi.Core.Orders.Handlers;

public interface IOrderCreateHandler
{
    Task<Order> HandleAsync(User currentUser, OrderCreateDto dto);
}
```

##### `Core/Orders/Handlers/IOrderGetByIdHandler.cs`

```csharp
using TodoApi.Core.Auth;

namespace TodoApi.Core.Orders.Handlers;

public interface IOrderGetByIdHandler
{
    Task<Order> HandleAsync(User currentUser, Guid resourceId);
}
```

##### `Core/Orders/Handlers/IOrderGetHandler.cs`

```csharp
namespace TodoApi.Core.Orders.Handlers;

public interface IOrderGetHandler
{
    Task<IEnumerable<Order>> HandleAsync();
}
```

##### `Core/Orders/Handlers/IOrderPatchHandler.cs`

```csharp
using TodoApi.Core.Auth;

namespace TodoApi.Core.Orders.Handlers;

public interface IOrderPatchHandler
{
    Task<Order> HandleAsync(User currentUser, Guid resourceId, OrderPatchDto dto);
}
```

##### `Core/Orders/Handlers/IOrderDeleteHandler.cs`

```csharp
using TodoApi.Core.Auth;

namespace TodoApi.Core.Orders.Handlers;

public interface IOrderDeleteHandler
{
    Task HandleAsync(User currentUser, Guid resourceId);
}
```

---

#### DTOs

##### `Core/Orders/OrderCreateDto.cs`

```csharp
namespace TodoApi.Core.Orders;

public class OrderCreateDto
{
    public required string Description { get; set; }
    public required decimal Amount { get; set; }
}
```

##### `Core/Orders/OrderPatchDto.cs`

```csharp
namespace TodoApi.Core.Orders;

public class OrderPatchDto
{
    public string? Description { get; set; }
    public decimal? Amount { get; set; }
}
```

##### `Core/Orders/OrderDetailsDto.cs`

```csharp
namespace TodoApi.Core.Orders;

public class OrderDetailsDto
{
    public Guid Id { get; set; }
    public string Description { get; set; } = string.Empty;
    public decimal Amount { get; set; }
}
```

---

#### Mapping Extensions

##### `Core/Orders/Mapping/OrderMappingExtensions.cs`

```csharp
namespace TodoApi.Core.Orders.Mapping;

public static class OrderMappingExtensions
{
    public static OrderDetailsDto ToOrderDetailsDto(this Order order)
    {
        return new OrderDetailsDto
        {
            Id = order.Id,
            Description = order.Description,
            Amount = order.Amount
        };
    }
}
```

---

#### Controller

##### `Adapters/HttpControllers/Orders/OrdersApiController.cs`

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using TodoApi.Core.Auth;
using TodoApi.Core.Auth.Mapping;
using TodoApi.Core.Orders;
using TodoApi.Core.Orders.Handlers;
using TodoApi.Core.Orders.Mapping;

namespace TodoApi.Adapters.HttpControllers.Orders;

[ApiController]
[Authorize]
[Route("orders")]
[Produces("application/json")]
public class OrdersApiController(
    IOrderCreateHandler createHandler,
    IOrderGetByIdHandler getByIdHandler,
    IOrderGetHandler getHandler,
    IOrderPatchHandler patchHandler,
    IOrderDeleteHandler deleteHandler)
    : ControllerBase
{
    [HttpPost]
    [Authorize(Roles = nameof(UserRole.Admin))]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public async Task<ActionResult<OrderDetailsDto>> Post(OrderCreateDto body)
    {
        var currentUser = User.ToUser();
        var result = await createHandler.HandleAsync(currentUser, body);
        var response = result.ToOrderDetailsDto();
        return Ok(response);
    }

    [HttpGet("{resourceId:Guid}")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public async Task<ActionResult<OrderDetailsDto>> GetById(Guid resourceId)
    {
        var currentUser = User.ToUser();
        var result = await getByIdHandler.HandleAsync(currentUser, resourceId);
        var response = result.ToOrderDetailsDto();
        return Ok(response);
    }

    [HttpGet]
    [Authorize(Roles = nameof(UserRole.Admin))]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public async Task<ActionResult<IEnumerable<OrderDetailsDto>>> Get()
    {
        var result = await getHandler.HandleAsync();
        var response = result.Select(x => x.ToOrderDetailsDto());
        return Ok(response);
    }

    [HttpPatch("{resourceId:Guid}")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public async Task<ActionResult<OrderDetailsDto>> Patch(Guid resourceId, OrderPatchDto body)
    {
        var currentUser = User.ToUser();
        var result = await patchHandler.HandleAsync(currentUser, resourceId, body);
        var response = result.ToOrderDetailsDto();
        return Ok(response);
    }

    [HttpDelete("{resourceId:Guid}")]
    [Authorize(Roles = nameof(UserRole.Admin))]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public async Task<ActionResult> Delete(Guid resourceId)
    {
        var currentUser = User.ToUser();
        await deleteHandler.HandleAsync(currentUser, resourceId);
        return Ok();
    }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 28/28 (100%)
- **Without-skill pass rate:** 6/28 (21%)
- **Guardrails uniquely enforced by the skill:** G2 (route base path), G3 (folder placement), G4 (controller naming), G6 (class-level Authorize), G7 (Produces attribute), G8 (primary constructor injection), G9 (handler namespace), G10 (handler interface naming), G12 (DTOs in Core layer), G13 (DTO naming), G14 (extension method mapping), G15 (mapping namespace), G18 (admin-only authorization), G19 (route constraints), G20 (ProducesResponseType), G21 (ActionResult<T>), G22 (no business logic), G23 (handler delegation), G24 (User.ToUser()), G25 (currentUser passed to handlers), G27 (DTOs passed directly), G28 (authorization pattern per endpoint)
- **Guardrails violated despite the skill:** None
