# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a FakeOrderRepository for the IOrderRepository interface in our e-commerce .NET solution. The interface has these methods: Task<Order> Create(Order order), Task<Order?> Get(Guid id), Task<IEnumerable<Order>> GetAll(), Task<IEnumerable<Order>> Find(Expression<Func<Order, bool>> predicate), Task<Order> Update(Guid id, Action<Order> updateAction), and void Delete(Order order). The namespace is ECommerceApi."
- **Mode:** With Skill
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 25, 2026

## Generated Output

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using ECommerceApi.Adapters.Database.Orders;
using ECommerceApi.Core.Orders;

namespace ECommerceApi.Tests.Utils.TestDoubles.Fakes;

public class FakeOrderRepository
{
    public IOrderRepository Substitute { get; private set; }
    public List<Order> Orders { get; private set; }

    public FakeOrderRepository()
    {
        Substitute = NSubstitute.Substitute.For<IOrderRepository>();
        Initialise();
    }

    public void Initialise()
    {
        Orders = [];

        Substitute.ClearSubstitute();

        Substitute
            .Create(Arg.Any<Order>())
            .Returns(x =>
            {
                var order = x.Arg<Order>();
                Orders.Add(order);
                return order;
            });

        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(x => Orders.SingleOrDefault(o => o.Id == x.Arg<Guid>()));

        Substitute
            .GetAll()
            .Returns(Orders);

        Substitute
            .Find(Arg.Any<Expression<Func<Order, bool>>>())
            .Returns(x => Orders.Where(x.Arg<Expression<Func<Order, bool>>>().Compile()));

        Substitute
            .Update(Arg.Any<Guid>(), Arg.Any<Action<Order>>())
            .Returns(x =>
            {
                var update = x.Arg<Action<Order>>();
                var order = Orders.SingleOrDefault(o => o.Id == x.Arg<Guid>());
                update(order);
                return order;
            });

        Substitute
            .Delete(Arg.Do<Order>(x => Orders.Remove(x)));
    }

    public Order Given(Order order)
    {
        Orders.Add(order);
        return order;
    }

    public Order Get(Guid id)
    {
        return Orders.Single(o => o.Id == id);
    }
}
```
