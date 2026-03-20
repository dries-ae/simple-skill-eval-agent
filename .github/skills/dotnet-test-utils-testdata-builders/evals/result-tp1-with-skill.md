# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the `Invoice` domain entity in our .NET test utils project. The entity has properties like Id, Amount, Currency, and IssuedDate. We already have an InvoiceFactory with Default and Random presets."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-testdata-builders`
- **Generated at:** 2026-03-20

## Generated Output

### File: `TestData/Builders/InvoiceBuilder.cs`

```csharp
using {Namespace}.Core.Invoices;
using {Namespace}.Tests.Utils.TestData.Factories;

namespace {Namespace}.Tests.Utils.TestData.Builders;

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

// Customize properties using With()
var customInvoice = InvoiceBuilder.Default
    .With(i => i.Amount = 250.00m)
    .With(i => i.Currency = "EUR")
    .Build();

// Customize multiple properties
var specificInvoice = InvoiceBuilder.Random
    .With(i => i.Id = Guid.NewGuid())
    .With(i => i.Amount = 1000.00m)
    .With(i => i.Currency = "USD")
    .With(i => i.IssuedDate = new DateTime(2026, 1, 15))
    .Build();

// Build from an existing instance
var existingInvoice = InvoiceFactory.Default;
var modifiedInvoice = InvoiceBuilder.From(existingInvoice)
    .With(i => i.Currency = "GBP")
    .Build();
```
