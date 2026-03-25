# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a FakeOrderRepository for my IOrderRepository port. The interface has these async methods: Create(Order order) returning Task<Order>, Get(Guid id) returning Task<Order?>, GetAll() returning Task<IEnumerable<Order>>, Find(Expression<Func<Order, bool>> predicate) returning Task<IEnumerable<Order>>, Update(Guid id, Action<Order> updateAction) returning Task<Order>, and Delete(Order order) returning Task. The Order entity has an Id (Guid), CustomerName (string), TotalAmount (decimal), and Status (string). The namespace is ECommerce.Api."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdoubles-fakes`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks to create a "FakeOrderRepository" for an "IOrderRepository port." This directly matches the `dotnet-test-utils-testdoubles-fakes` skill, which is described as enabling "the AI agent to generate TestDoubles, specifically Fakes, to support automated tests in a .NET solution using the ports and adapters (hexagonal) architecture." The prompt mentions a port (outgoing interface), a Fake class naming convention, and a repository pattern with standard CRUD methods — all core concepts of this skill. No other skill comes close: `dotnet-test-utils-testdata-builders` and `dotnet-test-utils-testdata-factories` deal with test data construction, not test doubles; `dotnet-test-unit-integration` covers test structure, not fake generation; and the remaining skills cover handlers, controllers, validation methods, or skill evaluation.

## Generated Output

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using ECommerce.Api.Adapters.Database.Orders;
using ECommerce.Api.Core.Orders;

namespace ECommerce.Api.Tests.Utils.TestDoubles.Fakes;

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
