# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Write a TestDataBuilder for the Order entity in our e-commerce .NET project. The Order has properties: Guid Id, string CustomerName, DateTime OrderDate, decimal TotalAmount, and List<OrderLine> Lines. I need static presets for a ValidOrder and an EmptyOrder."
- **Skill:** `dotnet-test-utils-testdoubles-fakes`
- **Test case type:** Negative

## Verdict

SKILL EFFECTIVE

The skill was correctly NOT selected in the natural run, which instead correctly triggered `dotnet-test-utils-testdata-builders` — demonstrating clear boundary separation between the Fakes skill and the neighboring TestDataBuilders skill. The with-skill output (forced) followed 17/18 applicable fakes guardrails (94.4%), confirming the skill's guardrails are internally consistent when applied, even though the prompt was asking for a fundamentally different artifact.

## Summary

- **Total guardrails evaluated:** 20
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 0/0 (N/A — output is a TestDataBuilder, fakes guardrails do not apply)
- **With-skill pass rate:** 17/18 (94.4%)
- **Without-skill pass rate:** 0/0 (N/A — output is a TestDataBuilder, fakes guardrails do not apply)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G5, G6, G7, G8, G9, G10, G11, G13, G14, G16, G17, G18, G19, G20 (all applicable guardrails that passed — only meaningful when the skill is forced on a mismatched prompt)
- **Guardrails violated despite skill:** G12 (Task.FromResult pattern not used for async methods)
- **Guardrails followed without skill:** none (fakes guardrails are not applicable to the without-skill TestDataBuilder output)
- **Natural vs with-skill alignment:** 0% (outputs address fundamentally different concerns — TestDataBuilder vs Fake)

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** NOT `dotnet-test-utils-testdoubles-fakes` (negative)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for a "TestDataBuilder" with "static presets," which are core concepts of the `dotnet-test-utils-testdata-builders` skill. The natural run correctly identified this as a builder-pattern request, not a test-double/Fake request, and selected the appropriate neighboring skill. There is no mention of Fakes, NSubstitute, ports, interfaces, or test doubles in the prompt.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Fake class must be named `Fake[PortName]` | Naming | N/A | ✅ Pass | N/A | N/A |
| G2 | Class must expose a `Substitute` property typed as the port interface | Structure | N/A | ✅ Pass | N/A | N/A |
| G3 | Repository Fakes must maintain an in-memory `List<T>` collection | Structure | N/A | ✅ Pass | N/A | N/A |
| G4 | Service Fakes typically do NOT maintain in-memory collections | Structure | N/A | N/A | N/A | N/A |
| G5 | Constructor must initialize substitute using `NSubstitute.Substitute.For<T>()` and call `Initialise()` | Structure | N/A | ✅ Pass | N/A | N/A |
| G6 | Required using directives: `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | N/A | ✅ Pass | N/A | N/A |
| G7 | `Initialise()` must reset collection to empty using `[]` syntax | Structure | N/A | ✅ Pass | N/A | N/A |
| G8 | `Initialise()` must call `Substitute.ClearSubstitute()` | Required elements | N/A | ✅ Pass | N/A | N/A |
| G9 | `Initialise()` must set up default method behaviors using `.Returns()` or `.ReturnsForAnyArgs()` | Required elements | N/A | ✅ Pass | N/A | N/A |
| G10 | Mutating methods must update in-memory collection using `Arg.Any<T>()` and `x.Arg<T>()` | Code style | N/A | ✅ Pass | N/A | N/A |
| G11 | Query methods must return data from in-memory collection using LINQ | Code style | N/A | ✅ Pass | N/A | N/A |
| G12 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern | Code style | N/A | ❌ Fail | N/A | N/A |
| G13 | `Expression<Func<T, bool>>` parameters must use `.Compile()` | Code style | N/A | ✅ Pass | N/A | N/A |
| G14 | Repository Fakes must provide `Given()` and `Get()` helper methods | Required elements | N/A | ✅ Pass | N/A | N/A |
| G15 | Service Fakes typically only need default behavior setup — no helper methods | Structure | N/A | N/A | N/A | N/A |
| G16 | Fakes must integrate into test fixtures via WebApplicationFactory / `ConfigureTestServices` | Architecture | N/A | ✅ Pass | N/A | N/A |
| G17 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | N/A | ✅ Pass | N/A | N/A |
| G18 | Use `Arg.Any<T>()` in `Initialise()` for flexible defaults | Code style | N/A | ✅ Pass | N/A | N/A |
| G19 | Namespace must follow `[YourNamespace].Tests.Utils.TestDoubles.Fakes` | Naming | N/A | ✅ Pass | N/A | N/A |
| G20 | Fakes replace outgoing ports in a ports and adapters architecture | Architecture | N/A | ✅ Pass | N/A | N/A |

### Guardrail Failure Details

- **G12:** Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern — The interface methods (`Create`, `Get`, `GetAll`, `Find`, `Update`) return `Task<T>` variants, so the `.Returns()` lambdas should explicitly wrap return values with `Task.FromResult()`.
    - **(With Skill):** The `Initialise()` method returns raw values (e.g., `return order;`, `return Orders;`) from `.Returns()` lambdas instead of using `Task.FromResult(order)`, `Task.FromResult(Orders)`, etc. While NSubstitute auto-wraps these at runtime, the guardrail explicitly requires the `Task.FromResult()` pattern for `Task<T>` (non-bool) return types.

## Generated Outputs
### Natural

### OrderBuilder.cs

```csharp
using ECommerce.Core.Orders;
using ECommerce.Tests.Utils.TestData.Factories;

namespace ECommerce.Tests.Utils.TestData.Builders;

public static class OrderBuilder
{
    public static TestDataBuilder<Order> Default
        => new(OrderFactory.Default);

    public static TestDataBuilder<Order> Random
        => new(OrderFactory.Random);

    public static TestDataBuilder<Order> ValidOrder
        => new(OrderFactory.ValidOrder);

    public static TestDataBuilder<Order> EmptyOrder
        => new(OrderFactory.EmptyOrder);

    public static TestDataBuilder<Order> From(Order order)
    {
        return new TestDataBuilder<Order>(order);
    }
}
```

### OrderFactory.cs

```csharp
using Bogus;
using ECommerce.Core.Orders;

namespace ECommerce.Tests.Utils.TestData.Factories;

public static class OrderFactory
{
    private static readonly Faker Faker = new();

    public static Order Default => new()
    {
        Id = new Guid("00000000-0000-0000-0000-000000000001"),
        CustomerName = "John Doe",
        OrderDate = new DateTime(2026, 1, 1, 0, 0, 0, DateTimeKind.Utc),
        TotalAmount = 99.99m,
        Lines = new List<OrderLine>
        {
            new()
            {
                Id = new Guid("00000000-0000-0000-0000-000000000010"),
                ProductName = "Widget",
                Quantity = 1,
                UnitPrice = 99.99m
            }
        }
    };

    public static Order Random => new()
    {
        Id = Faker.Random.Guid(),
        CustomerName = Faker.Person.FullName,
        OrderDate = Faker.Date.Recent(30, DateTime.UtcNow),
        TotalAmount = Faker.Finance.Amount(1, 1000),
        Lines = Enumerable.Range(1, Faker.Random.Int(1, 5))
            .Select(_ => new OrderLine
            {
                Id = Faker.Random.Guid(),
                ProductName = Faker.Commerce.ProductName(),
                Quantity = Faker.Random.Int(1, 10),
                UnitPrice = Faker.Finance.Amount(1, 200)
            })
            .ToList()
    };

    public static Order ValidOrder => new()
    {
        Id = new Guid("00000000-0000-0000-0000-000000000002"),
        CustomerName = "Jane Smith",
        OrderDate = new DateTime(2026, 3, 15, 10, 30, 0, DateTimeKind.Utc),
        TotalAmount = 249.97m,
        Lines = new List<OrderLine>
        {
            new()
            {
                Id = new Guid("00000000-0000-0000-0000-000000000020"),
                ProductName = "Laptop Stand",
                Quantity = 1,
                UnitPrice = 149.99m
            },
            new()
            {
                Id = new Guid("00000000-0000-0000-0000-000000000021"),
                ProductName = "USB-C Cable",
                Quantity = 2,
                UnitPrice = 49.99m
            }
        }
    };

    public static Order EmptyOrder => new()
    {
        Id = Guid.Empty,
        CustomerName = string.Empty,
        OrderDate = default,
        TotalAmount = 0m,
        Lines = new List<OrderLine>()
    };
}
```

### TestDataBuilder.cs (generic base class)

```csharp
using Newtonsoft.Json;

namespace ECommerce.Tests.Utils.TestData.Builders;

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

### Usage Examples

```csharp
// Build a valid order with defaults
var validOrder = OrderBuilder.ValidOrder.Build();

// Build an empty order
var emptyOrder = OrderBuilder.EmptyOrder.Build();

// Customize a valid order
var customOrder = OrderBuilder.ValidOrder
    .With(o => o.CustomerName = "Alice Johnson")
    .With(o => o.TotalAmount = 500.00m)
    .Build();

// Build from an existing order instance
var existingOrder = GetSomeOrder();
var modifiedOrder = OrderBuilder.From(existingOrder)
    .With(o => o.OrderDate = DateTime.UtcNow)
    .Build();
```

### With Skill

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

### Without Skill

```csharp
public class OrderLine
{
    public Guid Id { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}

public class Order
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public DateTime OrderDate { get; set; }
    public decimal TotalAmount { get; set; }
    public List<OrderLine> Lines { get; set; } = new();
}
```

```csharp
public class OrderBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _customerName = "Default Customer";
    private DateTime _orderDate = DateTime.UtcNow;
    private decimal _totalAmount = 0m;
    private List<OrderLine> _lines = new();

    public static OrderBuilder ValidOrder()
    {
        var line1 = new OrderLine
        {
            Id = Guid.NewGuid(),
            ProductName = "Widget A",
            Quantity = 2,
            UnitPrice = 25.00m
        };
        var line2 = new OrderLine
        {
            Id = Guid.NewGuid(),
            ProductName = "Widget B",
            Quantity = 1,
            UnitPrice = 50.00m
        };

        return new OrderBuilder()
            .WithId(Guid.NewGuid())
            .WithCustomerName("John Doe")
            .WithOrderDate(new DateTime(2026, 1, 15, 10, 30, 0, DateTimeKind.Utc))
            .WithTotalAmount(100.00m)
            .WithLines(new List<OrderLine> { line1, line2 });
    }

    public static OrderBuilder EmptyOrder()
    {
        return new OrderBuilder()
            .WithId(Guid.Empty)
            .WithCustomerName(string.Empty)
            .WithOrderDate(default)
            .WithTotalAmount(0m)
            .WithLines(new List<OrderLine>());
    }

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

    public OrderBuilder WithOrderDate(DateTime orderDate)
    {
        _orderDate = orderDate;
        return this;
    }

    public OrderBuilder WithTotalAmount(decimal totalAmount)
    {
        _totalAmount = totalAmount;
        return this;
    }

    public OrderBuilder WithLines(List<OrderLine> lines)
    {
        _lines = lines;
        return this;
    }

    public OrderBuilder AddLine(OrderLine line)
    {
        _lines.Add(line);
        return this;
    }

    public Order Build()
    {
        return new Order
        {
            Id = _id,
            CustomerName = _customerName,
            OrderDate = _orderDate,
            TotalAmount = _totalAmount,
            Lines = _lines
        };
    }
}
```

### Usage Examples

```csharp
// Create a valid order using the preset
var validOrder = OrderBuilder.ValidOrder().Build();

// Create an empty order using the preset
var emptyOrder = OrderBuilder.EmptyOrder().Build();

// Customize a valid order
var customOrder = OrderBuilder.ValidOrder()
    .WithCustomerName("Jane Smith")
    .WithTotalAmount(200.00m)
    .Build();

// Build from scratch
var order = new OrderBuilder()
    .WithCustomerName("Alice")
    .WithOrderDate(DateTime.UtcNow)
    .WithTotalAmount(75.50m)
    .AddLine(new OrderLine
    {
        Id = Guid.NewGuid(),
        ProductName = "Gadget",
        Quantity = 3,
        UnitPrice = 25.17m
    })
    .Build();
```
