# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a TestDataBuilder for the Order entity in my e-commerce ShopApi project. It should have a Random static preset that uses Bogus to populate realistic fake data, and fluent With methods for overriding individual properties like Title, TotalAmount, and CustomerId."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks for a "TestDataBuilder" with "fluent With methods" and a "Random static preset." This directly matches the `dotnet-test-utils-testdata-builders` skill, which provides comprehensive guidelines for implementing TestDataBuilder classes using the builder pattern with static presets (Default, Random), fluent `With()` methods, and the generic `TestDataBuilder<T>` base class.

I also considered `dotnet-test-utils-testdata-factories` because the prompt mentions "uses Bogus to populate realistic fake data," which is the factory skill's domain. However, the builder skill explicitly states that builders delegate to factory classes for base instances, and the primary ask is a builder — not a factory. Per the builder skill's instructions, when the required factory class does not exist, it should be generated as well. So `dotnet-test-utils-testdata-builders` is the correct primary skill, and the factory is generated as a supporting dependency.

Other skills were ruled out:
- `dotnet-dev-handler` / `dotnet-dev-http-controller`: These are about production code (handlers, controllers), not test utilities.
- `dotnet-test-unit-integration`: About writing integration tests, not test data utilities.
- `dotnet-test-utils-testdoubles-fakes`: About creating test doubles/fakes, not test data builders.
- `dotnet-test-utils-validation-methods`: About assertion/validation extension methods, not test data construction.
- `skill-evals`: About evaluating skills, not generating code.

## Generated Output

### 1. `TestDataBuilder<T>` Generic Base Class

**File:** `ShopApi.Tests.Utils/TestData/Builders/TestDataBuilder.cs`

```csharp
using Newtonsoft.Json;

namespace ShopApi.Tests.Utils.TestData.Builders;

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

### 2. `OrderFactory` (Supporting TestDataFactory)

**File:** `ShopApi.Tests.Utils/TestData/Factories/OrderFactory.cs`

```csharp
using Bogus;
using ShopApi.Core.Orders;

namespace ShopApi.Tests.Utils.TestData.Factories;

public static class OrderFactory
{
    private static readonly Faker<Order> Generator = new Faker<Order>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Title, faker => faker.Commerce.ProductName())
        .RuleFor(x => x.TotalAmount, faker => faker.Finance.Amount(1, 5000))
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.CreationDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static Order Default => new()
    {
        Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
        Title = "Default Order Title",
        TotalAmount = 99.99m,
        CustomerId = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
        CreationDate = new DateTime(2025, 1, 1, 0, 0, 0, DateTimeKind.Utc)
    };

    public static Order Random => Generator.Generate();
}
```

### 3. `OrderBuilder` (TestDataBuilder)

**File:** `ShopApi.Tests.Utils/TestData/Builders/OrderBuilder.cs`

```csharp
using ShopApi.Core.Orders;
using ShopApi.Tests.Utils.TestData.Factories;

namespace ShopApi.Tests.Utils.TestData.Builders;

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

// Build with random (Bogus-generated) values
var randomOrder = OrderBuilder.Random.Build();

// Customize individual properties using fluent With methods
var customOrder = OrderBuilder.Random
    .With(o => o.Title = "Special Promo Order")
    .With(o => o.TotalAmount = 249.95m)
    .With(o => o.CustomerId = new Guid("33333333-cccc-cccc-cccc-333333333333"))
    .Build();

// Build from an existing order instance
var existingOrder = GetExistingOrder();
var modifiedOrder = OrderBuilder.From(existingOrder)
    .With(o => o.TotalAmount = 0m)
    .Build();
```
