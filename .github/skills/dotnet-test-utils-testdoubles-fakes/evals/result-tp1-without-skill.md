# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a FakeOrderRepository for my IOrderRepository port. The interface has these async methods: Create(Order order) returning Task<Order>, Get(Guid id) returning Task<Order?>, GetAll() returning Task<IEnumerable<Order>>, Find(Expression<Func<Order, bool>> predicate) returning Task<IEnumerable<Order>>, Update(Guid id, Action<Order> updateAction) returning Task<Order>, and Delete(Order order) returning Task. The Order entity has an Id (Guid), CustomerName (string), TotalAmount (decimal), and Status (string). The namespace is ECommerce.Api."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

### IOrderRepository.cs

```csharp
using System.Linq.Expressions;

namespace ECommerce.Api;

public interface IOrderRepository
{
    Task<Order> Create(Order order);
    Task<Order?> Get(Guid id);
    Task<IEnumerable<Order>> GetAll();
    Task<IEnumerable<Order>> Find(Expression<Func<Order, bool>> predicate);
    Task<Order> Update(Guid id, Action<Order> updateAction);
    Task Delete(Order order);
}
```

### Order.cs

```csharp
namespace ECommerce.Api;

public class Order
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
    public string Status { get; set; } = string.Empty;
}
```

### FakeOrderRepository.cs

```csharp
using System.Linq.Expressions;

namespace ECommerce.Api.Tests.Fakes;

public class FakeOrderRepository : IOrderRepository
{
    private readonly List<Order> _orders = new();

    public Task<Order> Create(Order order)
    {
        if (order.Id == Guid.Empty)
        {
            order.Id = Guid.NewGuid();
        }

        _orders.Add(order);
        return Task.FromResult(order);
    }

    public Task<Order?> Get(Guid id)
    {
        var order = _orders.FirstOrDefault(o => o.Id == id);
        return Task.FromResult(order);
    }

    public Task<IEnumerable<Order>> GetAll()
    {
        return Task.FromResult<IEnumerable<Order>>(_orders.ToList());
    }

    public Task<IEnumerable<Order>> Find(Expression<Func<Order, bool>> predicate)
    {
        var compiledPredicate = predicate.Compile();
        var results = _orders.Where(compiledPredicate).ToList();
        return Task.FromResult<IEnumerable<Order>>(results);
    }

    public Task<Order> Update(Guid id, Action<Order> updateAction)
    {
        var order = _orders.FirstOrDefault(o => o.Id == id);
        if (order == null)
        {
            throw new InvalidOperationException($"Order with id '{id}' not found.");
        }

        updateAction(order);
        return Task.FromResult(order);
    }

    public Task Delete(Order order)
    {
        _orders.RemoveAll(o => o.Id == order.Id);
        return Task.CompletedTask;
    }

    // Helper methods for test setup and verification

    public void Seed(params Order[] orders)
    {
        _orders.AddRange(orders);
    }

    public void Clear()
    {
        _orders.Clear();
    }

    public IReadOnlyList<Order> GetStoredOrders() => _orders.AsReadOnly();
}
```
