# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a FakeOrderRepository for the IOrderRepository interface in our e-commerce .NET solution. The interface has these methods: Task<Order> Create(Order order), Task<Order?> Get(Guid id), Task<IEnumerable<Order>> GetAll(), Task<IEnumerable<Order>> Find(Expression<Func<Order, bool>> predicate), Task<Order> Update(Guid id, Action<Order> updateAction), and void Delete(Order order). The namespace is ECommerceApi."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;
using System.Threading.Tasks;
using ECommerceApi;

namespace ECommerceApi.Tests.Fakes
{
    public class FakeOrderRepository : IOrderRepository
    {
        private readonly List<Order> _orders = new();

        public Task<Order> Create(Order order)
        {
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

        public void Delete(Order order)
        {
            _orders.Remove(order);
        }

        // Helper methods for test setup and verification

        public void Seed(Order order)
        {
            _orders.Add(order);
        }

        public void SeedMany(IEnumerable<Order> orders)
        {
            _orders.AddRange(orders);
        }

        public void Clear()
        {
            _orders.Clear();
        }

        public int Count => _orders.Count;

        public bool Contains(Guid id) => _orders.Any(o => o.Id == id);
    }
}
```
