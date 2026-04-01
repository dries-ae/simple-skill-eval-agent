# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up a builder for the `Invoice` entity and an `InvoiceDetailsDtoBuilder` that aggregates data from an Invoice and its related LineItem objects? We're working in a billing module for our ERP system `FinanceApi`. The InvoiceFactory doesn't exist yet."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 25, 2026

## Generated Output

### Step 1: Generate the missing `InvoiceFactory` (required dependency)

Per the skill's instruction — *"When the required Test Data Factory class does not exist, generate the required class using the [[dotnet-test-testutils-testdata-factories]] skill."* — the `InvoiceFactory` must be created first.

```csharp
using Bogus;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    private static readonly Faker<Invoice> Generator = new Faker<Invoice>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.InvoiceNumber, faker => faker.Random.AlphaNumeric(10).ToUpper())
        .RuleFor(x => x.CustomerName, faker => faker.Company.CompanyName())
        .RuleFor(x => x.CustomerEmail, faker => faker.Internet.Email())
        .RuleFor(x => x.IssueDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.DueDate, faker =>
        {
            var dt = faker.Date.Future();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.TotalAmount, faker => faker.Random.Decimal(10, 10000))
        .RuleFor(x => x.IsPaid, faker => faker.Random.Bool())
        .RuleFor(x => x.CreationDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static Invoice Default => new()
    {
        Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
        InvoiceNumber = "INV-000001",
        CustomerName = "Default Customer",
        CustomerEmail = "default@customer.com",
        IssueDate = new DateTime(2026, 1, 15, 0, 0, 0, DateTimeKind.Utc),
        DueDate = new DateTime(2026, 2, 15, 0, 0, 0, DateTimeKind.Utc),
        TotalAmount = 500.00m,
        IsPaid = false,
        CreationDate = new DateTime(2026, 1, 15, 0, 0, 0, DateTimeKind.Utc)
    };

    public static Invoice Random => Generator.Generate();
}
```

### Step 2: Generate the `LineItemFactory` (required dependency for the complex DTO builder)

```csharp
using Bogus;
using FinanceApi.Core.Billing;

namespace FinanceApi.Tests.Utils.TestData.Factories;

public static class LineItemFactory
{
    private static readonly Faker<LineItem> Generator = new Faker<LineItem>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.InvoiceId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Description, faker => faker.Commerce.ProductName())
        .RuleFor(x => x.Quantity, faker => faker.Random.Int(1, 100))
        .RuleFor(x => x.UnitPrice, faker => faker.Random.Decimal(1, 500))
        .RuleFor(x => x.TotalPrice, faker => faker.Random.Decimal(1, 5000));

    public static LineItem Default => new()
    {
        Id = new Guid("33333333-cccc-cccc-cccc-333333333333"),
        InvoiceId = InvoiceFactory.Default.Id,
        Description = "Default Line Item",
        Quantity = 2,
        UnitPrice = 250.00m,
        TotalPrice = 500.00m
    };

    public static LineItem Random => Generator.Generate();
}
```

### Step 3: `InvoiceBuilder` — Domain Entity Builder

```csharp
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

### Step 4: `InvoiceDetailsDtoBuilder` — Complex DTO Builder

This follows the Complex DTO Builder pattern from the skill, since it aggregates data from an `Invoice` and its related `LineItem` objects.

```csharp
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
            CustomerName = invoice.CustomerName,
            CustomerEmail = invoice.CustomerEmail,
            IssueDate = invoice.IssueDate,
            DueDate = invoice.DueDate,
            TotalAmount = invoice.TotalAmount,
            IsPaid = invoice.IsPaid,
            CreationDate = invoice.CreationDate,
            LineItemIds = lineItems.Select(x => x.Id),
            LineItemDescriptions = lineItems.Select(x => x.Description)
        };
        return new TestDataBuilder<InvoiceDetailsDto>(data);
    }
}
```

### Verify: Generic `TestDataBuilder<T>` base class

Ensure the generic base class exists in the project. If not, add it:

```csharp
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
// Build a default Invoice
var defaultInvoice = InvoiceBuilder.Default.Build();

// Build a random Invoice with a custom customer name
var invoice = InvoiceBuilder.Random
    .With(i => i.CustomerName = "Acme Corp")
    .Build();

// Build from an existing instance
var existing = InvoiceFactory.Default;
var modified = InvoiceBuilder.From(existing)
    .With(i => i.IsPaid = true)
    .Build();

// Build an InvoiceDetailsDto from multiple sources
var inv = InvoiceFactory.Default;
var lineItems = new[] { LineItemFactory.Default, LineItemFactory.Random };
var detailsDto = InvoiceDetailsDtoBuilder
    .From(inv, lineItems)
    .With(dto => dto.CustomerName = "Updated Customer")
    .Build();
```
