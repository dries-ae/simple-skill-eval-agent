# Test Prompt Result

## Metadata
- **Test Prompt:** "Create an HTTP controller for the Order entity with POST, PUT, GET, and DELETE endpoints. The controller should inject the corresponding handler interfaces, map HTTP status codes, and follow RESTful conventions."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### OrderController.cs

```csharp
using Microsoft.AspNetCore.Mvc;

namespace Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrderController : ControllerBase
{
    private readonly ICreateOrderHandler _createOrderHandler;
    private readonly IUpdateOrderHandler _updateOrderHandler;
    private readonly IGetOrderHandler _getOrderHandler;
    private readonly IDeleteOrderHandler _deleteOrderHandler;

    public OrderController(
        ICreateOrderHandler createOrderHandler,
        IUpdateOrderHandler updateOrderHandler,
        IGetOrderHandler getOrderHandler,
        IDeleteOrderHandler deleteOrderHandler)
    {
        _createOrderHandler = createOrderHandler;
        _updateOrderHandler = updateOrderHandler;
        _getOrderHandler = getOrderHandler;
        _deleteOrderHandler = deleteOrderHandler;
    }

    [HttpPost]
    [ProducesResponseType(typeof(OrderResponse), StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Create([FromBody] CreateOrderRequest request)
    {
        var result = await _createOrderHandler.HandleAsync(request);

        return CreatedAtAction(nameof(GetById), new { id = result.Id }, result);
    }

    [HttpGet("{id:guid}")]
    [ProducesResponseType(typeof(OrderResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetById(Guid id)
    {
        var result = await _getOrderHandler.HandleAsync(id);

        if (result is null)
            return NotFound();

        return Ok(result);
    }

    [HttpPut("{id:guid}")]
    [ProducesResponseType(typeof(OrderResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> Update(Guid id, [FromBody] UpdateOrderRequest request)
    {
        var result = await _updateOrderHandler.HandleAsync(id, request);

        if (result is null)
            return NotFound();

        return Ok(result);
    }

    [HttpDelete("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> Delete(Guid id)
    {
        var deleted = await _deleteOrderHandler.HandleAsync(id);

        if (!deleted)
            return NotFound();

        return NoContent();
    }
}
```

### ICreateOrderHandler.cs

```csharp
namespace Api.Handlers;

public interface ICreateOrderHandler
{
    Task<OrderResponse> HandleAsync(CreateOrderRequest request);
}
```

### IGetOrderHandler.cs

```csharp
namespace Api.Handlers;

public interface IGetOrderHandler
{
    Task<OrderResponse?> HandleAsync(Guid id);
}
```

### IUpdateOrderHandler.cs

```csharp
namespace Api.Handlers;

public interface IUpdateOrderHandler
{
    Task<OrderResponse?> HandleAsync(Guid id, UpdateOrderRequest request);
}
```

### IDeleteOrderHandler.cs

```csharp
namespace Api.Handlers;

public interface IDeleteOrderHandler
{
    Task<bool> HandleAsync(Guid id);
}
```

### CreateOrderRequest.cs

```csharp
namespace Api.Models;

public class CreateOrderRequest
{
    public string CustomerName { get; set; } = string.Empty;
    public List<OrderItemRequest> Items { get; set; } = new();
}

public class OrderItemRequest
{
    public string ProductName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}
```

### UpdateOrderRequest.cs

```csharp
namespace Api.Models;

public class UpdateOrderRequest
{
    public string CustomerName { get; set; } = string.Empty;
    public List<OrderItemRequest> Items { get; set; } = new();
}
```

### OrderResponse.cs

```csharp
namespace Api.Models;

public class OrderResponse
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public List<OrderItemResponse> Items { get; set; } = new();
    public decimal TotalAmount { get; set; }
    public DateTime CreatedAt { get; set; }
}

public class OrderItemResponse
{
    public string ProductName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal Subtotal { get; set; }
}
```
