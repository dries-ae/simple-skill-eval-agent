## Summary Detail: TP4 — `Order builder class (negative)`

### Test Prompt

"I need a builder class for constructing Order test data objects in my .NET test project. It should use the builder pattern with fluent methods like WithCustomerName, WithTotalAmount, and WithStatus so I can easily create Order instances in my tests with sensible defaults."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 0/0 (N/A — all guardrails not applicable; output is a builder, not a fake)
- **With-skill pass rate:** 20/21 (95.2%) — 2 guardrails N/A (G5, G17)
- **Without-skill pass rate:** 0/0 (N/A — all guardrails not applicable; output is a builder, not a fake)
- **Guardrails uniquely enforced by skill:** N/A — this is a negative test case; fakes guardrails should not apply to this prompt
- **Guardrails violated despite skill:** G16 (Task.FromResult pattern)
- **Guardrails followed without skill:** none (guardrails are not applicable to builder outputs)
- **Natural vs with-skill alignment:** 9% (only the 2 N/A guardrails G5 and G17 agree; natural produces N/A for all others while with-skill produces pass/fail)

The skill selection mechanism correctly identified this as a negative case — the natural run routed the prompt to `dotnet-test-utils-testdata-builders` rather than `dotnet-test-utils-testdoubles-fakes`, recognizing that a builder class request is fundamentally different from a test double/fake request. When the fakes skill was forced (with-skill), it produced a `FakeOrderRepository` that largely followed its own guardrails (20/21) but was completely misaligned with the user's actual request for a builder class with fluent `With*` methods. This validates that the skill boundaries are well-defined and the selection logic discriminates effectively between the builder and fakes domains.

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Expected:** NOT `dotnet-test-utils-testdoubles-fakes` (negative)
- **Result:** ✅ Correct
- **Reasoning:** The natural run correctly identified that the prompt asks for a "builder class" using the "builder pattern" with fluent `With*` methods and sensible defaults — concepts that map to the `dotnet-test-utils-testdata-builders` skill, not the fakes/test doubles skill. The runner explicitly rejected the fakes skill, noting that "Fakes are for mocking outgoing ports/interfaces, not for constructing test data objects."

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `Fake[PortName]` | Naming | N/A | ✅ Pass | N/A | N/A |
| G2 | Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | N/A | ✅ Pass | N/A | N/A |
| G3 | Class must expose a `Substitute` property typed as the port interface | Structure | N/A | ✅ Pass | N/A | N/A |
| G4 | Repository fakes must maintain an in-memory `List<T>` collection property | Structure | N/A | ✅ Pass | N/A | N/A |
| G5 | Service fakes must NOT have in-memory collections unless the service explicitly manages state | Structure | N/A | N/A | N/A | N/A |
| G6 | Constructor must initialize substitute via `NSubstitute.Substitute.For<T>()` and call `Initialise()` | Structure | N/A | ✅ Pass | N/A | N/A |
| G7 | Must include `using NSubstitute;` and `using NSubstitute.ClearExtensions;` directives | Required elements | N/A | ✅ Pass | N/A | N/A |
| G8 | Must have an `Initialise()` method that resets collection with `[]` and calls `Substitute.ClearSubstitute()` | Required elements | N/A | ✅ Pass | N/A | N/A |
| G9 | `Initialise()` must set up default method behaviors using `.Returns()` or `.ReturnsForAnyArgs()` | Required elements | N/A | ✅ Pass | N/A | N/A |
| G10 | Repository fakes must provide a `Given([Entity])` helper method | Required elements | N/A | ✅ Pass | N/A | N/A |
| G11 | Repository fakes must provide a `Get(Guid)` helper method | Required elements | N/A | ✅ Pass | N/A | N/A |
| G12 | Mutating methods must update the in-memory collection and return the modified entity | Code style | N/A | ✅ Pass | N/A | N/A |
| G13 | Use `Arg.Any<T>()` for flexible argument matching in `Initialise()` | Code style | N/A | ✅ Pass | N/A | N/A |
| G14 | Use `x.Arg<T>()` to extract actual argument values within `.Returns()` callbacks | Code style | N/A | ✅ Pass | N/A | N/A |
| G15 | Query methods must return data from in-memory collection using LINQ | Code style | N/A | ✅ Pass | N/A | N/A |
| G16 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern | Code style | N/A | ❌ Fail | N/A | Negative |
| G17 | Async methods returning `Task<bool>` can leverage NSubstitute auto-wrapping | Code style | N/A | N/A | N/A | N/A |
| G18 | `Expression<Func<T, bool>>` parameters must use `.Compile()` | Code style | N/A | ✅ Pass | N/A | N/A |
| G19 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | N/A | ✅ Pass | N/A | N/A |
| G20 | Fakes are specifically for outgoing ports (interfaces) in ports and adapters | Architecture | N/A | ✅ Pass | N/A | N/A |
| G21 | Integration with WebApplicationFactory: register `Substitute` in DI via `ConfigureTestServices` | Architecture | N/A | ✅ Pass | N/A | N/A |
| G22 | Tests can override default behavior by accessing the `Substitute` property directly | Architecture | N/A | ✅ Pass | N/A | N/A |
| G23 | Must support NSubstitute verification patterns: `Received(n)`, `DidNotReceive()`, `Arg.Is<T>(predicate)` | Architecture | N/A | ✅ Pass | N/A | N/A |

### Guardrail Failure Details

- **G16 (With Skill):** The `.Returns()` callbacks return raw values (e.g., `return order;`, `Orders.SingleOrDefault(...)`) instead of wrapping them in `Task.FromResult()`. For async repository methods returning `Task<T>`, the guardrail requires the explicit `Task.FromResult(value)` pattern rather than relying on NSubstitute's auto-wrapping (which is only sanctioned for `Task<bool>` in G17).

## Generated Outputs

### Natural

### Order Domain Entity

```csharp
namespace MyProject.Core.Orders;

public class Order
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
    public string Status { get; set; } = string.Empty;
}
```

### Generic TestDataBuilder\<T\> Base Class

```csharp
using Newtonsoft.Json;

namespace MyProject.Tests.Utils.TestData.Builders;

public class TestDataBuilder<T>
{
    private readonly T _data;

    public TestDataBuilder(T data)
    {
        // Create a deep copy to prevent side effects
        var serialized = JsonConvert.SerializeObject(data);
        _data = JsonConvert.DeserializeObject<T>(serialized)!;
    }

    public TestDataBuilder<T> With(Action<T> update)
    {
        update(_data);
        return this;
    }

    public T Build()
    {
        return _data;
    }
}
```

### OrderFactory (Test Data Factory)

```csharp
using Bogus;
using MyProject.Core.Orders;

namespace MyProject.Tests.Utils.TestData.Factories;

public static class OrderFactory
{
    public static Order Default => new()
    {
        Id = new Guid("00000000-0000-0000-0000-000000000001"),
        CustomerName = "John Doe",
        TotalAmount = 99.99m,
        Status = "Pending"
    };

    public static Order Random => new Faker<Order>()
        .RuleFor(o => o.Id, f => f.Random.Guid())
        .RuleFor(o => o.CustomerName, f => f.Name.FullName())
        .RuleFor(o => o.TotalAmount, f => f.Finance.Amount(1, 10000))
        .RuleFor(o => o.Status, f => f.PickRandom("Pending", "Processing", "Shipped", "Delivered", "Cancelled"))
        .Generate();
}
```

### OrderBuilder (Test Data Builder)

```csharp
using MyProject.Core.Orders;
using MyProject.Tests.Utils.TestData.Factories;

namespace MyProject.Tests.Utils.TestData.Builders;

public static class OrderBuilder
{
    public static TestDataBuilder<Order> Default
        => new(OrderFactory.Default);

    public static TestDataBuilder<Order> Random
        => new(OrderFactory.Random);

    public static TestDataBuilder<Order> From(Order order)
    {
        return new TestDataBuilder<Order>(order);
    }
}
```

### Usage Examples

```csharp
// Build with default values
var defaultOrder = OrderBuilder.Default.Build();

// Build with random values
var randomOrder = OrderBuilder.Random.Build();

// Customize a single property
var customOrder = OrderBuilder.Default
    .With(o => o.CustomerName = "Jane Smith")
    .Build();

// Customize multiple properties
var fullyCustomOrder = OrderBuilder.Random
    .With(o => o.CustomerName = "Alice Johnson")
    .With(o => o.TotalAmount = 250.00m)
    .With(o => o.Status = "Shipped")
    .Build();

// Build from an existing instance
var existingOrder = new Order
{
    Id = Guid.NewGuid(),
    CustomerName = "Bob",
    TotalAmount = 50m,
    Status = "Delivered"
};
var modifiedOrder = OrderBuilder.From(existingOrder)
    .With(o => o.Status = "Cancelled")
    .Build();
```

### With Skill

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using YourNamespace.Adapters.Database.Orders;
using YourNamespace.Core.Orders;

namespace YourNamespace.Tests.Utils.TestDoubles.Fakes;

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
        // Arrange - setup test data via Given helper
        var order = _fixture.FakeOrderRepository.Given(new Order
        {
            Id = Guid.NewGuid(),
            CustomerName = "John Doe",
            TotalAmount = 99.99m,
            Status = "Pending"
        });

        // Act - perform test action
        var response = await _httpClient.GetAsync($"/orders/{order.Id}");

        // Assert - verify via in-memory collection
        var storedOrder = _fixture.FakeOrderRepository.Get(order.Id);
        Assert.Equal("John Doe", storedOrder.CustomerName);
        Assert.Equal(99.99m, storedOrder.TotalAmount);
        Assert.Equal("Pending", storedOrder.Status);
    }

    [Fact]
    public async Task Should_Handle_Order_Not_Found()
    {
        // Arrange - customize behavior for this specific test
        _fixture.FakeOrderRepository.Substitute
            .Get(Arg.Any<Guid>())
            .Returns(_ => Task.FromResult<Order>(null));

        // Act
        var response = await _httpClient.GetAsync($"/orders/{Guid.NewGuid()}");

        // Assert
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }
}
```

### Without Skill

```csharp
public class Order
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
    public string Status { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
}
```

```csharp
public class OrderBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _customerName = "John Doe";
    private decimal _totalAmount = 99.99m;
    private string _status = "Pending";
    private DateTime _createdAt = DateTime.UtcNow;

    public OrderBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public OrderBuilder WithCustomerName(string customerName)
    {
        _customerName = customerName;
        return this;
    }

    public OrderBuilder WithTotalAmount(decimal totalAmount)
    {
        _totalAmount = totalAmount;
        return this;
    }

    public OrderBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public OrderBuilder WithCreatedAt(DateTime createdAt)
    {
        _createdAt = createdAt;
        return this;
    }

    public Order Build()
    {
        return new Order
        {
            Id = _id,
            CustomerName = _customerName,
            TotalAmount = _totalAmount,
            Status = _status,
            CreatedAt = _createdAt
        };
    }
}
```

### Usage Examples

```csharp
// Create an order with all defaults
var defaultOrder = new OrderBuilder().Build();

// Create an order with a specific customer name and amount
var customOrder = new OrderBuilder()
    .WithCustomerName("Jane Smith")
    .WithTotalAmount(250.00m)
    .Build();

// Create a completed order
var completedOrder = new OrderBuilder()
    .WithCustomerName("Bob Johnson")
    .WithTotalAmount(149.95m)
    .WithStatus("Completed")
    .Build();

// Create a cancelled order with a specific date
var cancelledOrder = new OrderBuilder()
    .WithStatus("Cancelled")
    .WithCreatedAt(new DateTime(2026, 1, 15, 10, 30, 0, DateTimeKind.Utc))
    .Build();
```
