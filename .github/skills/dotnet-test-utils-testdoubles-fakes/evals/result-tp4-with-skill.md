# Test Prompt Result

## Metadata
- **Test Prompt:** "Write a TestDataBuilder for the Order entity in our e-commerce .NET project. The Order has properties: Guid Id, string CustomerName, DateTime OrderDate, decimal TotalAmount, and List<OrderLine> Lines. I need static presets for a ValidOrder and an EmptyOrder."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 25, 2026

## Generated Output

The applied skill covers generating **Fakes** (NSubstitute-based test doubles for outgoing ports in a hexagonal architecture), not TestDataBuilders. Applying the skill's instructions and patterns to the Order entity, the output follows the **Repository Pattern Template** from the skill, producing a `FakeOrderRepository` with an in-memory collection, default NSubstitute behavior setup, and helper methods.

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using ECommerce.Adapters.Database.Orders;
using ECommerce.Core.Orders;

namespace ECommerce.Tests.Utils.TestDoubles.Fakes;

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

### Assumed Port Interface

The Fake above assumes the following outgoing port interface exists for the Order entity:

```csharp
using System.Linq.Expressions;

namespace ECommerce.Core.Orders;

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

### Assumed Domain Entities

```csharp
namespace ECommerce.Core.Orders;

public class Order
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; }
    public DateTime OrderDate { get; set; }
    public decimal TotalAmount { get; set; }
    public List<OrderLine> Lines { get; set; } = [];
}

public class OrderLine
{
    public Guid Id { get; set; }
    public string ProductName { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}
```

### Integration with Test Fixture

```csharp
public class AppFactory : WebApplicationFactory<IApiMarker>
{
    public FakeOrderRepository FakeOrderRepository { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll(typeof(IOrderRepository));
            services.AddSingleton<IOrderRepository>(_ =>
                FakeOrderRepository.Substitute);
        });
    }
}
```

### Usage in Tests

```csharp
public class OrderTests
{
    private readonly ApiFixture _fixture;

    public OrderTests(ApiFixture fixture)
    {
        _fixture = fixture;
        _fixture.FakeOrderRepository.Initialise();
    }

    [Fact]
    public async Task Should_Create_Order()
    {
        // Arrange - pre-populate with an existing order
        var existingOrder = _fixture.FakeOrderRepository.Given(new Order
        {
            Id = Guid.NewGuid(),
            CustomerName = "Jane Doe",
            OrderDate = DateTime.UtcNow,
            TotalAmount = 99.99m,
            Lines =
            [
                new OrderLine
                {
                    Id = Guid.NewGuid(),
                    ProductName = "Widget",
                    Quantity = 2,
                    UnitPrice = 49.995m
                }
            ]
        });

        // Act - perform test action
        var response = await _httpClient.PostAsync("/orders", ...);

        // Assert - verify the order was persisted
        await _fixture.FakeOrderRepository.Substitute
            .Received(1).Create(Arg.Any<Order>());
    }
}
```

> **Note:** The test prompt requested a **TestDataBuilder** with static presets (`ValidOrder`, `EmptyOrder`), which falls under the `dotnet-test-utils-testdata-builders` skill domain. The applied skill (`dotnet-test-utils-testdoubles-fakes`) covers Fake test doubles for outgoing ports, so the generated output follows the Fake/Repository pattern instead.
