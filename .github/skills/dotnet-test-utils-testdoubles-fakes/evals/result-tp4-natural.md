# Test Prompt Result

## Metadata
- **Test Prompt:** "Write a TestDataBuilder for the Order entity in our e-commerce .NET project. The Order has properties: Guid Id, string CustomerName, DateTime OrderDate, decimal TotalAmount, and List<OrderLine> Lines. I need static presets for a ValidOrder and an EmptyOrder."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks for a "TestDataBuilder" class with "static presets" for a domain entity, following the builder pattern. This maps directly to the **dotnet-test-utils-testdata-builders** skill, which is described as "Guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions using the builder pattern." The prompt mentions builder pattern concepts (TestDataBuilder, static presets) that are the core focus of this skill. No other skill is a closer match — the testdata-factories skill is related but focuses on factory utilities, not builder classes; the other skills cover handlers, controllers, test doubles, or validation methods, none of which are relevant here.

## Generated Output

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
