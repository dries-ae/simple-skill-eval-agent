# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a TestDataBuilder for the `Invoice` entity with properties Id (Guid), Amount (decimal), IssuedDate (DateTime), and CustomerId (Guid). It should support fluent `With` methods and a `Build()` method."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
using Bogus;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    private static readonly Faker<Invoice> Generator = new Faker<Invoice>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Amount, faker => faker.Random.Decimal(1, 10000))
        .RuleFor(x => x.IssuedDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid());

    public static Invoice Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            Amount = 100.00m,
            IssuedDate = new DateTime(),
            CustomerId = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
        };

    public static Invoice Random
        => Generator.Generate();
}
```
