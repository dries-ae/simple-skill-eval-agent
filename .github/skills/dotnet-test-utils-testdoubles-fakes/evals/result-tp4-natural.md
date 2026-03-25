# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a builder class for constructing Order test data objects in my .NET test project. It should use the builder pattern with fluent methods like WithCustomerName, WithTotalAmount, and WithStatus so I can easily create Order instances in my tests with sensible defaults."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly requests a "builder class" using the "builder pattern" for constructing "test data objects" with fluent methods and "sensible defaults." This maps directly to the `dotnet-test-utils-testdata-builders` skill (#4), which provides comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions using the builder pattern.

Other skills considered and rejected:
- `dotnet-test-utils-testdata-factories` (#5): Factories generate raw test data but don't implement the builder pattern. The prompt asks for a builder, not a factory. However, factories are a dependency of builders per the skill instructions.
- `dotnet-test-utils-testdoubles-fakes` (#6): Fakes are for mocking outgoing ports/interfaces, not for constructing test data objects.
- `dotnet-dev-handler` (#1), `dotnet-dev-http-controller` (#2): These are for production code, not test utilities.
- `dotnet-test-unit-integration` (#3): This covers test structure, not test data utilities.
- All other skills are unrelated to the request.

## Generated Output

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
