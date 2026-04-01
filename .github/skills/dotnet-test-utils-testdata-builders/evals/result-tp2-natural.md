# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up a builder for the `Invoice` entity and an `InvoiceDetailsDtoBuilder` that aggregates data from an Invoice and its related LineItem objects? We're working in a billing module for our ERP system `FinanceApi`. The InvoiceFactory doesn't exist yet."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks about setting up "a builder for the `Invoice` entity" and an "`InvoiceDetailsDtoBuilder`" — both of which are TestDataBuilder classes as defined by the **dotnet-test-utils-testdata-builders** skill. The terminology ("builder", "entity builder", "DTO builder", "aggregates data from ... related objects") directly matches the skill's domain: creating builder classes using the builder pattern for test data construction, including complex DTO builders that aggregate from multiple sources.

Other skills considered:
- **dotnet-test-utils-testdata-factories**: The prompt mentions "InvoiceFactory doesn't exist yet," which touches on factories. However, the primary ask is about builders, and the skill instructions for builders specify that when a required factory doesn't exist, the factory skill should be invoked to generate it. So factories are a dependency, not the primary concern.
- **dotnet-dev-handler / dotnet-dev-http-controller**: These are about production code (handlers, controllers), not test utilities — not relevant here.
- **dotnet-test-unit-integration / dotnet-test-utils-testdoubles-fakes / dotnet-test-utils-validation-methods**: These cover different test utility concerns (test execution, fakes, assertions), not test data builders.

The **dotnet-test-utils-testdata-builders** skill is the best and most direct match.

## Generated Output

### 1. `InvoiceFactory` (prerequisite — generated per skill instruction to create missing factories)

Since the `InvoiceFactory` doesn't exist yet, it needs to be created first as builders depend on factory classes for base instances. Per the builder skill's instructions, the factory skill should be invoked when the required factory is missing. Below is the factory implementation:

```csharp
// File: FinanceApi.Tests.Utils/TestData/Factories/InvoiceFactory.cs

using Bogus;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    public static Invoice Default => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000001"),
        InvoiceNumber = "INV-0001",
        CustomerId = Guid.Parse("00000000-0000-0000-0000-000000000010"),
        IssueDate = new DateTime(2026, 1, 15, 0, 0, 0, DateTimeKind.Utc),
        DueDate = new DateTime(2026, 2, 15, 0, 0, 0, DateTimeKind.Utc),
        Status = InvoiceStatus.Draft,
        Currency = "EUR",
        TotalAmount = 1500.00m,
    };

    public static Invoice Random => CreateRandom();

    private static Invoice CreateRandom()
    {
        var faker = new Faker();
        return new Invoice
        {
            Id = faker.Random.Guid(),
            InvoiceNumber = $"INV-{faker.Random.Number(1000, 9999)}",
            CustomerId = faker.Random.Guid(),
            IssueDate = faker.Date.Past(1, DateTime.UtcNow),
            DueDate = faker.Date.Future(1, DateTime.UtcNow),
            Status = faker.PickRandom<InvoiceStatus>(),
            Currency = faker.Finance.Currency().Code,
            TotalAmount = faker.Finance.Amount(100, 50000),
        };
    }
}
```

### 2. `LineItemFactory` (prerequisite — needed for the `InvoiceDetailsDtoBuilder`)

```csharp
// File: FinanceApi.Tests.Utils/TestData/Factories/LineItemFactory.cs

using Bogus;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Factories;

public static class LineItemFactory
{
    public static LineItem Default => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000100"),
        InvoiceId = Guid.Parse("00000000-0000-0000-0000-000000000001"),
        Description = "Consulting services",
        Quantity = 10,
        UnitPrice = 150.00m,
    };

    public static LineItem Random => CreateRandom();

    private static LineItem CreateRandom()
    {
        var faker = new Faker();
        return new LineItem
        {
            Id = faker.Random.Guid(),
            InvoiceId = faker.Random.Guid(),
            Description = faker.Commerce.ProductName(),
            Quantity = faker.Random.Int(1, 100),
            UnitPrice = faker.Finance.Amount(10, 500),
        };
    }
}
```

### 3. `InvoiceBuilder` (domain entity builder)

```csharp
// File: FinanceApi.Tests.Utils/TestData/Builders/InvoiceBuilder.cs

using FinanceApi.Core.Billing;
using FinanceApi.Tests.Utils.TestData.Factories;

namespace FinanceApi.Tests.Utils.TestData.Builders;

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

### 4. `InvoiceDetailsDtoBuilder` (complex DTO builder aggregating Invoice + LineItems)

```csharp
// File: FinanceApi.Tests.Utils/TestData/Builders/InvoiceDetailsDtoBuilder.cs

using FinanceApi.Adapters.HttpControllers.Billing;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Builders;

public static class InvoiceDetailsDtoBuilder
{
    public static TestDataBuilder<InvoiceDetailsDto> From(Invoice invoice, params LineItem[] lineItems)
    {
        var data = new InvoiceDetailsDto
        {
            Id = invoice.Id,
            InvoiceNumber = invoice.InvoiceNumber,
            CustomerId = invoice.CustomerId,
            IssueDate = invoice.IssueDate,
            DueDate = invoice.DueDate,
            Status = invoice.Status.ToString(),
            Currency = invoice.Currency,
            TotalAmount = invoice.TotalAmount,
            LineItemIds = lineItems.Select(x => x.Id),
            LineItems = lineItems.Select(x => new LineItemDto
            {
                Id = x.Id,
                Description = x.Description,
                Quantity = x.Quantity,
                UnitPrice = x.UnitPrice,
            }),
        };
        return new TestDataBuilder<InvoiceDetailsDto>(data);
    }
}
```

### 5. `TestDataBuilder<T>` (generic base class — if not already present)

```csharp
// File: FinanceApi.Tests.Utils/TestData/Builders/TestDataBuilder.cs

using Newtonsoft.Json;

namespace FinanceApi.Tests.Utils.TestData.Builders;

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
// Build a default invoice
var defaultInvoice = InvoiceBuilder.Default.Build();

// Build a random invoice with a custom due date
var customInvoice = InvoiceBuilder.Random
    .With(i => i.DueDate = new DateTime(2026, 6, 30, 0, 0, 0, DateTimeKind.Utc))
    .Build();

// Build an InvoiceDetailsDto from an invoice and its line items
var invoice = InvoiceBuilder.Default.Build();
var lineItem1 = LineItemBuilder.Default
    .With(li => li.InvoiceId = invoice.Id)
    .Build();
var lineItem2 = LineItemBuilder.Random
    .With(li => li.InvoiceId = invoice.Id)
    .Build();

var invoiceDetails = InvoiceDetailsDtoBuilder
    .From(invoice, lineItem1, lineItem2)
    .Build();

// Customize the DTO after aggregation
var customDetails = InvoiceDetailsDtoBuilder
    .From(invoice, lineItem1)
    .With(d => d.Status = "Paid")
    .Build();
```
