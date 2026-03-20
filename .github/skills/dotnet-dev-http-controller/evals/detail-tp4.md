## Detail: TP4 — `OrderCreateHandler implementation`

### Test Prompt

"Implement the OrderCreateHandler class that validates the order total is positive, checks inventory availability via the IInventoryPort, and persists the order using the IOrderRepository. It should throw a ValidationException if the total is zero or negative."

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
      OrderCreateHandler.cs
    Mapping/
      OrderMappingExtensions.cs
    OrderCreateDto.cs
    OrderDetailsDto.cs
    Order.cs
  Ports/
    IInventoryPort.cs
    IOrderRepository.cs
```

### `Core/Orders/Handlers/IOrderCreateHandler.cs`

```csharp
using OrderApi.Core.Auth;
using OrderApi.Core.Orders;

namespace OrderApi.Core.Orders.Handlers;

public interface IOrderCreateHandler
{
    Task<Order> HandleAsync(User currentUser, OrderCreateDto dto);
}
```

### `Core/Orders/Handlers/OrderCreateHandler.cs`

```csharp
using System.ComponentModel.DataAnnotations;
using OrderApi.Core.Auth;
using OrderApi.Core.Orders;
using OrderApi.Core.Ports;

namespace OrderApi.Core.Orders.Handlers;

public class OrderCreateHandler(
    IInventoryPort inventoryPort,
    IOrderRepository orderRepository) : IOrderCreateHandler
{
    public async Task<Order> HandleAsync(User currentUser, OrderCreateDto dto)
    {
        if (dto.Total <= 0)
        {
            throw new ValidationException("Order total must be positive.");
        }

        await inventoryPort.CheckAvailabilityAsync(dto.Items);

        var order = new Order
        {
            Id = Guid.NewGuid(),
            Total = dto.Total,
            Items = dto.Items,
            CreatedBy = currentUser.Id
        };

        await orderRepository.CreateAsync(order);

        return order;
    }
}
```

### `Core/Orders/OrderCreateDto.cs`

```csharp
namespace OrderApi.Core.Orders;

public class OrderCreateDto
{
    public decimal Total { get; set; }
    public List<OrderItemDto> Items { get; set; } = new();
}
```

### `Core/Orders/OrderDetailsDto.cs`

```csharp
namespace OrderApi.Core.Orders;

public class OrderDetailsDto
{
    public Guid Id { get; set; }
    public decimal Total { get; set; }
    public List<OrderItemDto> Items { get; set; } = new();
    public Guid CreatedBy { get; set; }
}
```

### `Core/Orders/Order.cs`

```csharp
namespace OrderApi.Core.Orders;

public class Order
{
    public Guid Id { get; set; }
    public decimal Total { get; set; }
    public List<OrderItemDto> Items { get; set; } = new();
    public Guid CreatedBy { get; set; }
}
```

### `Core/Ports/IInventoryPort.cs`

```csharp
using OrderApi.Core.Orders;

namespace OrderApi.Core.Ports;

public interface IInventoryPort
{
    Task CheckAvailabilityAsync(List<OrderItemDto> items);
}
```

### `Core/Ports/IOrderRepository.cs`

```csharp
using OrderApi.Core.Orders;

namespace OrderApi.Core.Ports;

public interface IOrderRepository
{
    Task CreateAsync(Order order);
}
```

### `Core/Orders/Mapping/OrderMappingExtensions.cs`

```csharp
namespace OrderApi.Core.Orders.Mapping;

public static class OrderMappingExtensions
{
    public static OrderDetailsDto ToOrderDetailsDto(this Order order)
    {
        return new OrderDetailsDto
        {
            Id = order.Id,
            Total = order.Total,
            Items = order.Items,
            CreatedBy = order.CreatedBy
        };
    }
}
```

### `Adapters/HttpControllers/Orders/OrdersApiController.cs`

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using OrderApi.Core.Auth;
using OrderApi.Core.Auth.Mapping;
using OrderApi.Core.Orders;
using OrderApi.Core.Orders.Handlers;
using OrderApi.Core.Orders.Mapping;

namespace OrderApi.Adapters.HttpControllers.Orders;

[ApiController]
[Authorize]
[Route("orders")]
[Produces("application/json")]
public class OrdersApiController(
    IOrderCreateHandler createHandler)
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
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **With-skill pass rate:** 24/24 (100%)
- **Without-skill pass rate:** 0/11 (0%) — 13 guardrails were N/A because no controller was generated
- **Guardrails uniquely enforced by the skill:** G8 (primary constructor), G9 (handler namespace), G10 (handler interface naming), G11 (DTO usage), G12 (DTOs in Core), G13 (DTO naming), G14 (mapping extensions), G15 (mapping namespace), G16 (no exposed domain models), G22 (currentUser passed to handler), G24 (folder structure)
- **Guardrails violated despite the skill:** None
