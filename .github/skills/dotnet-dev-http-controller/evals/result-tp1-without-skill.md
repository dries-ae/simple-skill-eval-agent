# Test Prompt Result

## Metadata
- **Test Prompt:** "Create an HTTP controller for the Orders domain with full CRUD operations (create, get by id, get all, update via patch, and delete) following ports and adapters architecture in my ASP.NET Core API."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### Domain Model

```csharp
namespace Orders.Domain;

public class Order
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public DateTime OrderDate { get; set; }
    public decimal TotalAmount { get; set; }
    public string Status { get; set; } = "Pending";
    public List<OrderLine> Lines { get; set; } = new();
}

public class OrderLine
{
    public Guid Id { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}
```

### Port (Interface)

```csharp
namespace Orders.Domain.Ports;

public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task<IReadOnlyList<Order>> GetAllAsync(CancellationToken cancellationToken = default);
    Task<Order> CreateAsync(Order order, CancellationToken cancellationToken = default);
    Task<Order> UpdateAsync(Order order, CancellationToken cancellationToken = default);
    Task DeleteAsync(Guid id, CancellationToken cancellationToken = default);
}
```

### DTOs

```csharp
namespace Orders.Api.Dtos;

public record CreateOrderRequest(
    string CustomerName,
    List<CreateOrderLineRequest> Lines);

public record CreateOrderLineRequest(
    string ProductName,
    int Quantity,
    decimal UnitPrice);

public record PatchOrderRequest(
    string? CustomerName,
    string? Status);

public record OrderResponse(
    Guid Id,
    string CustomerName,
    DateTime OrderDate,
    decimal TotalAmount,
    string Status,
    List<OrderLineResponse> Lines);

public record OrderLineResponse(
    Guid Id,
    string ProductName,
    int Quantity,
    decimal UnitPrice);
```

### Controller

```csharp
using Microsoft.AspNetCore.Mvc;
using Orders.Api.Dtos;
using Orders.Domain;
using Orders.Domain.Ports;

namespace Orders.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IOrderRepository _orderRepository;

    public OrdersController(IOrderRepository orderRepository)
    {
        _orderRepository = orderRepository;
    }

    [HttpPost]
    [ProducesResponseType(typeof(OrderResponse), StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Create(
        [FromBody] CreateOrderRequest request,
        CancellationToken cancellationToken)
    {
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerName = request.CustomerName,
            OrderDate = DateTime.UtcNow,
            Status = "Pending",
            Lines = request.Lines.Select(l => new OrderLine
            {
                Id = Guid.NewGuid(),
                ProductName = l.ProductName,
                Quantity = l.Quantity,
                UnitPrice = l.UnitPrice
            }).ToList()
        };

        order.TotalAmount = order.Lines.Sum(l => l.Quantity * l.UnitPrice);

        var created = await _orderRepository.CreateAsync(order, cancellationToken);

        return CreatedAtAction(nameof(GetById), new { id = created.Id }, MapToResponse(created));
    }

    [HttpGet("{id:guid}")]
    [ProducesResponseType(typeof(OrderResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetById(
        [FromRoute] Guid id,
        CancellationToken cancellationToken)
    {
        var order = await _orderRepository.GetByIdAsync(id, cancellationToken);

        if (order is null)
            return NotFound();

        return Ok(MapToResponse(order));
    }

    [HttpGet]
    [ProducesResponseType(typeof(IEnumerable<OrderResponse>), StatusCodes.Status200OK)]
    public async Task<IActionResult> GetAll(CancellationToken cancellationToken)
    {
        var orders = await _orderRepository.GetAllAsync(cancellationToken);

        var response = orders.Select(MapToResponse);

        return Ok(response);
    }

    [HttpPatch("{id:guid}")]
    [ProducesResponseType(typeof(OrderResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> Patch(
        [FromRoute] Guid id,
        [FromBody] PatchOrderRequest request,
        CancellationToken cancellationToken)
    {
        var order = await _orderRepository.GetByIdAsync(id, cancellationToken);

        if (order is null)
            return NotFound();

        if (request.CustomerName is not null)
            order.CustomerName = request.CustomerName;

        if (request.Status is not null)
            order.Status = request.Status;

        var updated = await _orderRepository.UpdateAsync(order, cancellationToken);

        return Ok(MapToResponse(updated));
    }

    [HttpDelete("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> Delete(
        [FromRoute] Guid id,
        CancellationToken cancellationToken)
    {
        var order = await _orderRepository.GetByIdAsync(id, cancellationToken);

        if (order is null)
            return NotFound();

        await _orderRepository.DeleteAsync(id, cancellationToken);

        return NoContent();
    }

    private static OrderResponse MapToResponse(Order order)
    {
        return new OrderResponse(
            order.Id,
            order.CustomerName,
            order.OrderDate,
            order.TotalAmount,
            order.Status,
            order.Lines.Select(l => new OrderLineResponse(
                l.Id,
                l.ProductName,
                l.Quantity,
                l.UnitPrice)).ToList());
    }
}
```
