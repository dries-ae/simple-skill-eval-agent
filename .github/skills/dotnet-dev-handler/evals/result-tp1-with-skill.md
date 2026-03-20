# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a handler for creating an Order entity in my TodoApi solution. The handler should validate that the current user has access, check that the provided CustomerId exists via an external CRM service, and then persist the new order to the repository."
- **Mode:** With Skill
- **Skill:** `dotnet-dev-handler`
- **Generated at:** 2026-03-20

## Generated Output

### File: `TodoApi.Core/Orders/Handlers/OrderCreateHandler.cs`

**Namespace:** `TodoApi.Core.Orders.Handlers`

```csharp
using TodoApi.Core.Orders.Ports;
using TodoApi.Core.Orders.Models;
using TodoApi.Core.Orders.Dtos;
using TodoApi.Core.Common.Authorization;
using TodoApi.Core.Common.Exceptions;
using TodoApi.Core.Common.Models;
using TodoApi.Core.Crm.Ports;

namespace TodoApi.Core.Orders.Handlers;

public interface IOrderCreateHandler
{
    Task<Order> HandleAsync(User currentUser, OrderCreateDto dto);
}

public class OrderCreateHandler(
    ICrmService crmService,
    IOrderRepository orderRepository,
    IUserAuthorizationService authorizationService)
    : IOrderCreateHandler
{
    public async Task<Order> HandleAsync(User currentUser, OrderCreateDto dto)
    {
        var order = dto.ToOrder();

        // 1. Authorization check first
        if (!authorizationService.HasAccess(currentUser, order.Id))
            throw UserException.Forbidden();

        // 2. External validation - verify CustomerId exists in CRM
        if (!await ValidateCustomerExists(dto.CustomerId))
            throw UserException.BadRequest($"Invalid customer - {dto.CustomerId}");

        // 3. Create and persist
        var result = orderRepository.Create(order);
        orderRepository.SaveChanges();

        return result;
    }

    private Task<bool> ValidateCustomerExists(Guid customerId)
        => crmService.CustomerExistsAsync(customerId);
}
```

### Supporting Interfaces

#### File: `TodoApi.Core/Orders/Ports/IOrderRepository.cs`

```csharp
using System.Linq.Expressions;
using TodoApi.Core.Orders.Models;

namespace TodoApi.Core.Orders.Ports;

public interface IOrderRepository
{
    Order Create(Order order);
    Order? Get(Guid id);
    IEnumerable<Order> GetAll();
    IEnumerable<Order> Find(Expression<Func<Order, bool>> predicate);
    Order Update(Guid id, Action<Order> update);
    void Delete(Order order);
    void SaveChanges();
}
```

#### File: `TodoApi.Core/Crm/Ports/ICrmService.cs`

```csharp
namespace TodoApi.Core.Crm.Ports;

public interface ICrmService
{
    Task<bool> CustomerExistsAsync(Guid customerId);
}
```

#### File: `TodoApi.Core/Orders/Dtos/OrderCreateDto.cs`

```csharp
using TodoApi.Core.Orders.Models;

namespace TodoApi.Core.Orders.Dtos;

public class OrderCreateDto
{
    public Guid CustomerId { get; set; }
    public string Description { get; set; } = string.Empty;

    public Order ToOrder()
    {
        return new Order
        {
            Id = Guid.NewGuid(),
            CustomerId = CustomerId,
            Description = Description,
            CreationDate = DateTime.UtcNow
        };
    }
}
```

#### File: `TodoApi.Core/Orders/Models/Order.cs`

```csharp
namespace TodoApi.Core.Orders.Models;

public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public string Description { get; set; } = string.Empty;
    public DateTime CreationDate { get; set; }
}
```
