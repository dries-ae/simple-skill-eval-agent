# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the `Invoice` entity with properties Id (Guid), Amount (decimal), IssuedAt (DateTime), and CustomerId (Guid). I need a fluent builder with a `With` method for each property and a preset for a default invoice."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using Bogus;
using TodoApi.Core.Invoices;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    private static readonly Faker<Invoice> Generator = new Faker<Invoice>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Amount, faker => faker.Random.Decimal(1, 10000))
        .RuleFor(x => x.IssuedAt, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid());

    public static Invoice Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            Amount = 100.00m,
            IssuedAt = new DateTime(),
            CustomerId = CustomerFactory.Default.Id
        };

    public static Invoice Random
        => Generator.Generate();
}
```
