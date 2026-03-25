# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a TestDataBuilder for the `Invoice` entity with properties Id (Guid), Amount (decimal), IssuedDate (DateTime), and CustomerId (Guid). It should support fluent `With` methods and a `Build()` method."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks to "Generate a TestDataBuilder" for a domain entity, with fluent `With` methods and a `Build()` method. This maps directly to the **dotnet-test-utils-testdata-builders** skill, whose description states: "Guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions." The prompt's language ("TestDataBuilder", "fluent With methods", "Build() method") matches the skill's core concepts (builder pattern, fluent interface, `With()` and `Build()` methods) almost verbatim. No other skill is a closer match:

- **dotnet-test-utils-testdata-factories** covers factory classes that generate base test data instances, not the builder layer itself.
- **dotnet-dev-handler**, **dotnet-dev-http-controller** are about production code, not test utilities.
- **dotnet-test-unit-integration** is about writing tests, not test data utilities.
- **dotnet-test-utils-testdoubles-fakes** and **dotnet-test-utils-validation-methods** cover different test utility concerns.

Therefore, `dotnet-test-utils-testdata-builders` is the natural and correct selection.

## Generated Output

### Invoice Domain Entity

```csharp
namespace MyProject.Core.Invoices;

public class Invoice
{
    public Guid Id { get; set; }
    public decimal Amount { get; set; }
    public DateTime IssuedDate { get; set; }
    public Guid CustomerId { get; set; }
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

### InvoiceFactory (Required Dependency)

```csharp
using Bogus;
using MyProject.Core.Invoices;

namespace MyProject.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    public static Invoice Default => new()
    {
        Id = new Guid("00000000-0000-0000-0000-000000000001"),
        Amount = 100.00m,
        IssuedDate = new DateTime(2025, 1, 1),
        CustomerId = new Guid("00000000-0000-0000-0000-000000000002")
    };

    public static Invoice Random => new Faker<Invoice>()
        .RuleFor(x => x.Id, f => f.Random.Guid())
        .RuleFor(x => x.Amount, f => f.Finance.Amount())
        .RuleFor(x => x.IssuedDate, f => f.Date.Past())
        .RuleFor(x => x.CustomerId, f => f.Random.Guid())
        .Generate();
}
```

### InvoiceBuilder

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

    public static TestDataBuilder<Invoice> From(Invoice entity)
    {
        return new TestDataBuilder<Invoice>(entity);
    }
}
```

### Usage Examples

```csharp
// Build with default values
var defaultInvoice = InvoiceBuilder.Default.Build();

// Build with random values
var randomInvoice = InvoiceBuilder.Random.Build();

// Customize a single property
var invoice = InvoiceBuilder.Default
    .With(i => i.Amount = 250.50m)
    .Build();

// Customize multiple properties
var customInvoice = InvoiceBuilder.Random
    .With(i => i.Amount = 999.99m)
    .With(i => i.IssuedDate = new DateTime(2026, 3, 24))
    .With(i => i.CustomerId = Guid.NewGuid())
    .Build();

// Build from an existing instance
var existingInvoice = new Invoice { Id = Guid.NewGuid(), Amount = 50m, IssuedDate = DateTime.UtcNow, CustomerId = Guid.NewGuid() };
var modifiedInvoice = InvoiceBuilder.From(existingInvoice)
    .With(i => i.Amount = 75m)
    .Build();
```
