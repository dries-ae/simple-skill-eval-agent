# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a Fake for the IOrderRepository interface. It has these methods: Create(Order order), Get(Guid id), GetAll(), Find(Expression<Func<Order, bool>> predicate), Update(Guid id, Action<Order> updateAction), and Delete(Order order). All methods are async and return Task<T>."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;
using System.Threading.Tasks;

public interface IOrderRepository
{
    Task<Order> Create(Order order);
    Task<Order> Get(Guid id);
    Task<IEnumerable<Order>> GetAll();
    Task<IEnumerable<Order>> Find(Expression<Func<Order, bool>> predicate);
    Task<Order> Update(Guid id, Action<Order> updateAction);
    Task Delete(Order order);
}

public class FakeOrderRepository : IOrderRepository
{
    private readonly List<Order> _orders = new();

    public Task<Order> Create(Order order)
    {
        _orders.Add(order);
        return Task.FromResult(order);
    }

    public Task<Order> Get(Guid id)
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
            throw new InvalidOperationException($"Order with id {id} not found.");
        }

        updateAction(order);
        return Task.FromResult(order);
    }

    public Task Delete(Order order)
    {
        _orders.Remove(order);
        return Task.CompletedTask;
    }

    // Helper methods for test setup and verification

    public void Seed(Order order)
    {
        _orders.Add(order);
    }

    public void Seed(IEnumerable<Order> orders)
    {
        _orders.AddRange(orders);
    }

    public void Clear()
    {
        _orders.Clear();
    }

    public IReadOnlyList<Order> GetAllSeeded() => _orders.AsReadOnly();
}
```
