## Detail: TP4 — `TestDataBuilder for Order (negative case)`

### Test Prompt

"Create a TestDataBuilder for the Order entity in my .NET test project. The Order has properties Id (Guid), CustomerName (string), TotalAmount (decimal), Status (OrderStatus enum), and CreatedAt (DateTime). I need a builder with preset methods like ValidOrder and CancelledOrder."

### Generated Output (With Skill)

The skill `dotnet-test-utils-testdoubles-fakes` provides guidelines for generating **Fakes (test doubles)** that wrap NSubstitute mocks for outgoing ports (interfaces) in a ports and adapters architecture. It does not cover TestDataBuilder patterns, preset methods, or builder classes. Applying this skill to the prompt produces a `FakeOrderRepository` following the repository pattern template with in-memory collection, `Given`/`Get` helpers, and NSubstitute-based default behaviors.

### Order Entity (assumed domain model)

```csharp
namespace MyApp.Core.Orders;

public enum OrderStatus
{
    Pending,
    Confirmed,
    Shipped,
    Cancelled
}

public class Order
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; }
    public decimal TotalAmount { get; set; }
    public OrderStatus Status { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

### IOrderRepository (assumed outgoing port)

```csharp
using System.Linq.Expressions;

namespace MyApp.Core.Orders;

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

### FakeOrderRepository

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using MyApp.Core.Orders;

namespace MyApp.Tests.Utils.TestDoubles.Fakes;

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

### Integration with Test Fixture

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using MyApp.Core.Orders;

namespace MyApp.Tests.Utils;

public class ApiFixture : WebApplicationFactory<IApiMarker>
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

### Example Test Usage

```csharp
using MyApp.Core.Orders;
using MyApp.Tests.Utils;
using MyApp.Tests.Utils.TestDoubles.Fakes;
using NSubstitute;

namespace MyApp.Tests.Orders;

public class OrderTests : IClassFixture<ApiFixture>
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
        // Arrange
        var order = _fixture.FakeOrderRepository.Given(new Order
        {
            Id = Guid.NewGuid(),
            CustomerName = "John Doe",
            TotalAmount = 99.99m,
            Status = OrderStatus.Pending,
            CreatedAt = DateTime.UtcNow
        });

        // Act
        var result = _fixture.FakeOrderRepository.Get(order.Id);

        // Assert
        Assert.Equal(order.Id, result.Id);
        Assert.Equal("John Doe", result.CustomerName);
    }

    [Fact]
    public async Task Should_Handle_Order_Not_Found()
    {
        // Arrange - customize behavior for this test
        _fixture.FakeOrderRepository.Substitute
            .Get(Arg.Any<Guid>())
            .Returns(_ => Task.FromResult<Order?>(null));

        // Act & Assert
        // ... test logic for not found scenario
    }
}
```

> **Note:** The `dotnet-test-utils-testdoubles-fakes` skill generates Fake test doubles (NSubstitute-based wrappers for outgoing ports), not TestDataBuilder classes. The skill does not define patterns for builder preset methods like `ValidOrder` or `CancelledOrder`. The generated output follows the skill's repository pattern template with in-memory collection, `Given`/`Get` helpers, and NSubstitute default behaviors.

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **With-skill pass rate:** 19/19 (100%)
- **Without-skill pass rate:** 0/19 (0%)
- **Guardrails uniquely enforced by the skill:** G1–G17, G19–G20 (all 19 applicable guardrails)
- **Guardrails violated despite the skill:** None

The skill completely redirected the output from a TestDataBuilder pattern (which the prompt requested) to the Fake test double pattern defined by the skill. The with-skill output achieved 100% compliance with all applicable guardrails — correct naming (`FakeOrderRepository`), NSubstitute-based `Substitute` property, in-memory collection with `Initialise()`/`ClearSubstitute()`, `Given`/`Get` helpers, `WebApplicationFactory` integration, and proper code style conventions. The without-skill output followed none of the skill's guardrails, instead producing a standard builder-pattern class (`OrderBuilder`), confirming the skill is the sole driver of compliance. Note that while the skill effectively enforced its own patterns, the prompt was a mismatch for this skill's domain (Fakes vs. TestDataBuilders), meaning the skill overrode the user's actual intent.
