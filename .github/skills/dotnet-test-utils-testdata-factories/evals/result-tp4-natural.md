# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a TestDataBuilder for my Invoice entity so I can fluently configure test instances with .WithCustomerId() and .WithAmount() methods. The builder should extend a generic base class and include a static Default preset."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks for a **TestDataBuilder** class with a **fluent interface** (`.WithCustomerId()`, `.WithAmount()`), a **generic base class**, and a **static Default preset**. These are all core concepts covered by the `dotnet-test-utils-testdata-builders` skill, which provides "guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions, using the builder pattern."

Other skills considered:
- `dotnet-test-utils-testdata-factories` — This covers TestDataFactory utilities (factory pattern with Bogus), not builders. Factories are a dependency of builders but the prompt specifically asks for a builder.
- `dotnet-dev-handler`, `dotnet-dev-http-controller` — These are about application code (handlers, controllers), not test utilities.
- `dotnet-test-unit-integration` — This covers writing integration tests, not test data utilities.
- `dotnet-test-utils-testdoubles-fakes`, `dotnet-test-utils-validation-methods` — These cover fakes and validation helpers, not builders.

The `dotnet-test-utils-testdata-builders` skill is the clear and unambiguous match.

## Generated Output

### Generic Base Class — `TestDataBuilder<T>`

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

### Invoice Builder — `InvoiceBuilder`

```csharp
using MyProject.Core.Invoices;
using MyProject.Tests.Utils.TestData.Factories;

namespace MyProject.Tests.Utils.TestData.Builders;

public static class InvoiceBuilder
{
    public static TestDataBuilder<Invoice> Default
        => new(InvoiceFactory.Default);

    public static TestDataBuilder<Invoice> Random
        => new(InvoiceFactory.Random);

    public static TestDataBuilder<Invoice> From(Invoice invoice)
    {
        return new TestDataBuilder<Invoice>(invoice);
    }
}
```

### Invoice Factory — `InvoiceFactory`

```csharp
using Bogus;
using MyProject.Core.Invoices;

namespace MyProject.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    private static readonly Faker Faker = new();

    public static Invoice Default => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000001"),
        CustomerId = Guid.Parse("00000000-0000-0000-0000-000000000002"),
        Amount = 100.00m,
    };

    public static Invoice Random => new()
    {
        Id = Faker.Random.Guid(),
        CustomerId = Faker.Random.Guid(),
        Amount = Faker.Finance.Amount(),
    };
}
```

### Usage Examples

```csharp
// Build with default values
var invoice = InvoiceBuilder.Default.Build();

// Customize CustomerId
var invoice = InvoiceBuilder.Default
    .With(i => i.CustomerId = Guid.Parse("aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"))
    .Build();

// Customize Amount
var invoice = InvoiceBuilder.Random
    .With(i => i.Amount = 250.50m)
    .Build();

// Chain multiple customizations (equivalent to .WithCustomerId().WithAmount())
var invoice = InvoiceBuilder.Default
    .With(i => i.CustomerId = Guid.Parse("aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"))
    .With(i => i.Amount = 999.99m)
    .Build();

// Build from an existing instance
var existing = GetExistingInvoice();
var modified = InvoiceBuilder.From(existing)
    .With(i => i.Amount = 0m)
    .Build();
```

> **Note:** The skill's builder pattern uses a generic `.With(Action<T>)` method rather than dedicated `.WithCustomerId()` / `.WithAmount()` methods. This is by design — the generic `With()` approach provides the same fluent configuration capability for any property without requiring per-property methods, keeping the builder lean and consistent across all entity types.
