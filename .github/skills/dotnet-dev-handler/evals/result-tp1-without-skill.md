# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a handler for creating an Order entity in my TodoApi solution. The handler should validate that the current user has access, check that the provided CustomerId exists via an external CRM service, and then persist the new order to the repository."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### CreateOrderCommand.cs

```csharp
namespace TodoApi.Application.Orders.Commands;

public class CreateOrderCommand
{
    public Guid CustomerId { get; set; }
    public string Description { get; set; } = string.Empty;
    public List<CreateOrderItemDto> Items { get; set; } = new();
}

public class CreateOrderItemDto
{
    public string ProductName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}
```

### CreateOrderResult.cs

```csharp
namespace TodoApi.Application.Orders.Commands;

public class CreateOrderResult
{
    public Guid OrderId { get; set; }
}
```

### IOrderRepository.cs

```csharp
namespace TodoApi.Application.Interfaces;

public interface IOrderRepository
{
    Task<Order> AddAsync(Order order, CancellationToken cancellationToken = default);
}
```

### ICrmService.cs

```csharp
namespace TodoApi.Application.Interfaces;

public interface ICrmService
{
    Task<bool> CustomerExistsAsync(Guid customerId, CancellationToken cancellationToken = default);
}
```

### ICurrentUserService.cs

```csharp
namespace TodoApi.Application.Interfaces;

public interface ICurrentUserService
{
    Guid UserId { get; }
    bool HasPermission(string permission);
}
```

### Order.cs

```csharp
namespace TodoApi.Domain.Entities;

public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public string Description { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
    public Guid CreatedBy { get; set; }
    public List<OrderItem> Items { get; set; } = new();
}

public class OrderItem
{
    public Guid Id { get; set; }
    public Guid OrderId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}
```

### CreateOrderHandler.cs

```csharp
using TodoApi.Application.Interfaces;
using TodoApi.Domain.Entities;

namespace TodoApi.Application.Orders.Commands;

public class CreateOrderHandler
{
    private readonly IOrderRepository _orderRepository;
    private readonly ICrmService _crmService;
    private readonly ICurrentUserService _currentUserService;

    public CreateOrderHandler(
        IOrderRepository orderRepository,
        ICrmService crmService,
        ICurrentUserService currentUserService)
    {
        _orderRepository = orderRepository;
        _crmService = crmService;
        _currentUserService = currentUserService;
    }

    public async Task<CreateOrderResult> HandleAsync(CreateOrderCommand command, CancellationToken cancellationToken = default)
    {
        // Step 1: Validate that the current user has access to create orders
        if (!_currentUserService.HasPermission("Orders.Create"))
        {
            throw new UnauthorizedAccessException("User does not have permission to create orders.");
        }

        // Step 2: Validate that the customer exists in the external CRM service
        var customerExists = await _crmService.CustomerExistsAsync(command.CustomerId, cancellationToken);
        if (!customerExists)
        {
            throw new InvalidOperationException($"Customer with ID '{command.CustomerId}' was not found in the CRM system.");
        }

        // Step 3: Create the Order entity
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerId = command.CustomerId,
            Description = command.Description,
            CreatedAt = DateTime.UtcNow,
            CreatedBy = _currentUserService.UserId,
            Items = command.Items.Select(item => new OrderItem
            {
                Id = Guid.NewGuid(),
                ProductName = item.ProductName,
                Quantity = item.Quantity,
                UnitPrice = item.UnitPrice
            }).ToList()
        };

        // Step 4: Persist the order to the repository
        var savedOrder = await _orderRepository.AddAsync(order, cancellationToken);

        return new CreateOrderResult
        {
            OrderId = savedOrder.Id
        };
    }
}
```
