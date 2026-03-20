# Test Prompt Result

## Metadata
- **Test Prompt:** "Implement the OrderCreateHandler class that validates the order total is positive, checks inventory availability via the IInventoryPort, and persists the order using the IOrderRepository. It should throw a ValidationException if the total is zero or negative."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### IInventoryPort.cs

```csharp
namespace MyApp.Domain.Ports;

public interface IInventoryPort
{
    Task<bool> CheckAvailabilityAsync(IEnumerable<OrderLine> orderLines, CancellationToken cancellationToken = default);
}
```

### IOrderRepository.cs

```csharp
namespace MyApp.Domain.Ports;

public interface IOrderRepository
{
    Task SaveAsync(Order order, CancellationToken cancellationToken = default);
}
```

### Order.cs

```csharp
namespace MyApp.Domain.Models;

public class Order
{
    public Guid Id { get; set; }
    public decimal Total { get; set; }
    public List<OrderLine> Lines { get; set; } = new();
    public DateTime CreatedAt { get; set; }
}
```

### OrderLine.cs

```csharp
namespace MyApp.Domain.Models;

public class OrderLine
{
    public Guid ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}
```

### ValidationException.cs

```csharp
namespace MyApp.Domain.Exceptions;

public class ValidationException : Exception
{
    public ValidationException(string message) : base(message) { }
    public ValidationException(string message, Exception innerException) : base(message, innerException) { }
}
```

### InventoryUnavailableException.cs

```csharp
namespace MyApp.Domain.Exceptions;

public class InventoryUnavailableException : Exception
{
    public InventoryUnavailableException(string message) : base(message) { }
}
```

### OrderCreateRequest.cs

```csharp
namespace MyApp.Application.Requests;

public class OrderCreateRequest
{
    public decimal Total { get; set; }
    public List<OrderLineRequest> Lines { get; set; } = new();
}

public class OrderLineRequest
{
    public Guid ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}
```

### OrderCreateHandler.cs

```csharp
using MyApp.Application.Requests;
using MyApp.Domain.Exceptions;
using MyApp.Domain.Models;
using MyApp.Domain.Ports;

namespace MyApp.Application.Handlers;

public class OrderCreateHandler
{
    private readonly IInventoryPort _inventoryPort;
    private readonly IOrderRepository _orderRepository;

    public OrderCreateHandler(IInventoryPort inventoryPort, IOrderRepository orderRepository)
    {
        _inventoryPort = inventoryPort;
        _orderRepository = orderRepository;
    }

    public async Task<Order> HandleAsync(OrderCreateRequest request, CancellationToken cancellationToken = default)
    {
        if (request.Total <= 0)
        {
            throw new ValidationException("Order total must be a positive value.");
        }

        var orderLines = request.Lines.Select(line => new OrderLine
        {
            ProductId = line.ProductId,
            Quantity = line.Quantity,
            UnitPrice = line.UnitPrice
        }).ToList();

        var isAvailable = await _inventoryPort.CheckAvailabilityAsync(orderLines, cancellationToken);

        if (!isAvailable)
        {
            throw new InventoryUnavailableException("One or more items in the order are not available in inventory.");
        }

        var order = new Order
        {
            Id = Guid.NewGuid(),
            Total = request.Total,
            Lines = orderLines,
            CreatedAt = DateTime.UtcNow
        };

        await _orderRepository.SaveAsync(order, cancellationToken);

        return order;
    }
}
```
