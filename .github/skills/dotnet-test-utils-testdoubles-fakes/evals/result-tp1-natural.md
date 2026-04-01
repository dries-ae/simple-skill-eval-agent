# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a FakeOrderRepository for the IOrderRepository interface in our e-commerce .NET solution. The interface has these methods: Task<Order> Create(Order order), Task<Order?> Get(Guid id), Task<IEnumerable<Order>> GetAll(), Task<IEnumerable<Order>> Find(Expression<Func<Order, bool>> predicate), Task<Order> Update(Guid id, Action<Order> updateAction), and void Delete(Order order). The namespace is ECommerceApi."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdoubles-fakes`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks to create a "FakeOrderRepository" — a Fake test double for a repository interface (`IOrderRepository`). This directly matches the `dotnet-test-utils-testdoubles-fakes` skill, which is described as enabling "the AI agent to generate TestDoubles, specifically Fakes, to support automated tests in a .NET solution using the ports and adapters (hexagonal) architecture. Fakes are managed in the test fixture and are used in combination with the WebApplicationFactory to replace outgoing ports and provide a reusable, controllable test harness. They are implemented using NSubstitute to mock method behaviors and allow tests to alter or validate interactions."

No other skill is a close match:
- `dotnet-dev-handler` and `dotnet-dev-http-controller` are about production code (handlers, controllers), not test doubles.
- `dotnet-test-unit-integration` is about writing unit integration tests, not about creating individual Fake classes.
- `dotnet-test-utils-testdata-builders` and `dotnet-test-utils-testdata-factories` are about constructing test data objects, not mocking interfaces.
- `dotnet-test-utils-validation-methods` is about assertion helper methods, not Fakes.
- `skill-evals` is about evaluating skills themselves.

The `dotnet-test-utils-testdoubles-fakes` skill is the clear and unambiguous match.

## Generated Output

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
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
