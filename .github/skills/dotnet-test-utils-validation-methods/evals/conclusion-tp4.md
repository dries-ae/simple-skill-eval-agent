# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Generate a TestDataBuilder for the Order entity in my e-commerce ShopApi project. It should have a Random static preset that uses Bogus to populate realistic fake data, and fluent With methods for overriding individual properties like Title, TotalAmount, and CustomerId."
- **Skill:** `dotnet-test-utils-validation-methods`
- **Test case type:** Negative

## Verdict

SKILL EFFECTIVE

The natural run correctly selected `dotnet-test-utils-testdata-builders` instead of `dotnet-test-utils-validation-methods`, demonstrating clear boundary separation between neighboring skills in the same .NET test utilities domain. Despite the prompt sharing the same entity type (Order) and project context (ShopApi) as TP1, the system correctly distinguished a TestDataBuilder request from a validation method request. The with-skill output, forced to apply the validation skill, still produced compliant validation methods (11/11 applicable guardrails), confirming the skill instructions are well-formed even when applied to a mismatched prompt.

## Summary

- **Total guardrails evaluated:** 15
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 0/0 (N/A — output is a TestDataBuilder, not validation methods)
- **With-skill pass rate:** 11/11 (100%)
- **Without-skill pass rate:** 0/0 (N/A — output is a TestDataBuilder, not validation methods)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G7, G8, G9, G10, G11, G13 (all applicable guardrails only appear in the with-skill output since the other outputs correctly generated different artifacts)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** none (no guardrails are applicable to TestDataBuilder outputs)
- **Natural vs with-skill alignment:** N/A — outputs are fundamentally different artifact types (TestDataBuilder vs validation methods), so guardrail-level comparison is not meaningful

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** NOT `dotnet-test-utils-validation-methods` (negative)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for a "TestDataBuilder" with "fluent With methods" and a "Random static preset" using Bogus — all hallmarks of the `dotnet-test-utils-testdata-builders` skill. The runner correctly identified this as a builder request rather than a validation method request, despite both skills operating in the same .NET test utilities domain and the prompt referencing the same Order entity used in TP1. The selection reasoning in the natural output explicitly ruled out `dotnet-test-utils-validation-methods` as being "about assertion/validation extension methods, not test data construction."

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class name must follow `{Type}Validation` pattern | Naming | N/A | ✅ Pass | N/A | N/A |
| G2 | Class must be declared as `public static class` | Structure | N/A | ✅ Pass | N/A | N/A |
| G3 | Methods must be `public static` extension methods (`this` keyword) | Structure | N/A | ✅ Pass | N/A | N/A |
| G4 | Every validation method must return `bool` and always return `true` | Structure | N/A | ✅ Pass | N/A | N/A |
| G5 | Namespace must follow `{ProjectName}.Tests.Utils.Validation` | Naming | N/A | ✅ Pass | N/A | N/A |
| G6 | File must be placed in `Tests.Utils/Validation/` folder | Structure | N/A | N/A | N/A | N/A |
| G7 | Use FluentAssertions for all assertion logic | Required elements | N/A | ✅ Pass | N/A | N/A |
| G8 | Use method overloading (same method name, different parameter types) | Code style | N/A | ✅ Pass | N/A | N/A |
| G9 | Method names must be intent-based (`ValidateContent`, etc.) | Naming | N/A | ✅ Pass | N/A | N/A |
| G10 | Use `BeEquivalentTo` for structural comparison when structures match | Code style | N/A | ✅ Pass | N/A | N/A |
| G11 | Validate generated properties explicitly (Id, timestamps) | Required elements | N/A | ✅ Pass | N/A | N/A |
| G12 | Implement method chaining between overloads with optional parameters | Code style | N/A | N/A | N/A | N/A |
| G13 | Create one validation class per entity or DTO type | Architecture | N/A | ✅ Pass | N/A | N/A |
| G14 | Use `BeEquivalentTo` for exact and `Contain` for partial collection matches | Code style | N/A | N/A | N/A | N/A |
| G15 | Use LINQ `Select()` projections for collection property validation | Code style | N/A | N/A | N/A | N/A |

### Guardrail Failure Details

No guardrails received a ❌ Fail in any of the three outputs. All applicable guardrails in the with-skill output passed, and all guardrails were N/A for the natural and without-skill outputs (which correctly generated TestDataBuilder artifacts rather than validation methods).

**Note on N/A ratings for Natural and Without-Skill:** These outputs are TestDataBuilders, not validation extension methods. The validation-methods guardrails are inherently inapplicable to builder code. The N/A ratings reflect correct skill boundary behavior — the system did not attempt to generate validation methods when the prompt asked for a builder.

**Note on G6 (With-Skill):** The with-skill output does not explicitly state a file path. The namespace `ShopApi.Tests.Utils.Validation` is consistent with the required folder structure, but without an explicit file location header, placement cannot be verified.

**Note on G12, G14, G15:** These guardrails are N/A across all outputs because the prompt does not involve optional parameters (G12), collection validation (G14), or LINQ projected property validation (G15).

## Generated Outputs
### Natural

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

### With Skill

```csharp
using FluentAssertions;
using ShopApi.Adapters.HttpControllers.Orders;
using ShopApi.Core.Orders;

namespace ShopApi.Tests.Utils.Validation;

public static class OrderValidation
{
    // Validate Order against another Order
    public static bool ValidateContent(this Order actual, Order expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate Order against OrderCreateDto (includes generated properties)
    public static bool ValidateContent(this Order actual, OrderCreateDto expected)
    {
        actual.Title.Should().Be(expected.Title);
        actual.TotalAmount.Should().Be(expected.TotalAmount);
        actual.CustomerId.Should().Be(expected.CustomerId);
        actual.Id.Should().NotBeEmpty();
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        return true;
    }

    // Validate Order against OrderPatchDto
    public static bool ValidateContent(this Order actual, OrderPatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate Order against OrderPutDto
    public static bool ValidateContent(this Order actual, OrderPutDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

### Usage Examples

```csharp
// Validate entity against entity
var actualOrder = await repository.GetByIdAsync(id);
actualOrder.ValidateContent(expectedOrder);

// Validate entity created from DTO
var createDto = new OrderCreateDto { Title = "Electronics Bundle", TotalAmount = 249.99m, CustomerId = customerId };
var createdOrder = await service.CreateAsync(createDto);
createdOrder.ValidateContent(createDto);

// Validate entity after patch
var patchDto = new OrderPatchDto { Title = "Updated Title" };
var updatedOrder = await service.UpdateAsync(id, patchDto);
updatedOrder.ValidateContent(patchDto);
```

### Without Skill

```csharp
using Bogus;

namespace ShopApi.Tests.TestData;

public class OrderBuilder
{
    private string _title;
    private decimal _totalAmount;
    private Guid _customerId;
    private DateTime _createdAt;
    private string _status;
    private Guid _id;

    private static readonly Faker _faker = new();

    private OrderBuilder()
    {
        _id = Guid.NewGuid();
        _title = string.Empty;
        _totalAmount = 0m;
        _customerId = Guid.NewGuid();
        _createdAt = DateTime.UtcNow;
        _status = "Pending";
    }

    public static OrderBuilder Random()
    {
        var faker = new Faker();
        return new OrderBuilder
        {
            _id = Guid.NewGuid(),
            _title = faker.Commerce.ProductName(),
            _totalAmount = decimal.Parse(faker.Commerce.Price(10, 500)),
            _customerId = Guid.NewGuid(),
            _createdAt = faker.Date.Recent(30),
            _status = faker.PickRandom("Pending", "Processing", "Shipped", "Delivered", "Cancelled")
        };
    }

    public OrderBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public OrderBuilder WithTitle(string title)
    {
        _title = title;
        return this;
    }

    public OrderBuilder WithTotalAmount(decimal totalAmount)
    {
        _totalAmount = totalAmount;
        return this;
    }

    public OrderBuilder WithCustomerId(Guid customerId)
    {
        _customerId = customerId;
        return this;
    }

    public OrderBuilder WithCreatedAt(DateTime createdAt)
    {
        _createdAt = createdAt;
        return this;
    }

    public OrderBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public Order Build()
    {
        return new Order
        {
            Id = _id,
            Title = _title,
            TotalAmount = _totalAmount,
            CustomerId = _customerId,
            CreatedAt = _createdAt,
            Status = _status
        };
    }
}
```

### Example Usage

```csharp
// Create a fully random order
var randomOrder = OrderBuilder.Random().Build();

// Create a random order with specific overrides
var customOrder = OrderBuilder.Random()
    .WithTitle("Special Widget")
    .WithTotalAmount(99.99m)
    .WithCustomerId(Guid.Parse("aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"))
    .Build();
```
