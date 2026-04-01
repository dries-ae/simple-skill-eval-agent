# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a TestDataBuilder for my Invoice entity so I can fluently configure test instances with .WithCustomerId() and .WithAmount() methods. The builder should extend a generic base class and include a static Default preset."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 25, 2026

## Generated Output

> **Note:** The applied skill (`dotnet-test-utils-testdata-factories`) provides guidelines for generating **TestDataFactory** classes — static factory classes that produce deterministic (`Default`) and randomized (`Random`) test data instances using the Bogus library. The skill does not cover the TestDataBuilder pattern (fluent `.With*()` methods, generic base class). Following the skill's instructions strictly, the output below is an `InvoiceFactory` conforming to the factory pattern defined in the skill.

```csharp
using Bogus;
using TodoApi.Core.Invoices;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class InvoiceFactory
{
    private static readonly Faker<Invoice> Generator = new Faker<Invoice>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Amount, faker => faker.Random.Decimal(1, 10000))
        .RuleFor(x => x.InvoiceDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.DueDate, faker =>
        {
            var dt = faker.Date.Future();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.Description, faker => faker.Lorem.Sentence(3))
        .RuleFor(x => x.IsPaid, faker => faker.Random.Bool());

    public static Invoice Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            CustomerId = new Guid("66666666-ffff-ffff-ffff-666666666666"),
            Amount = 100.00m,
            InvoiceDate = new DateTime(),
            DueDate = new DateTime(),
            Description = "Default Description",
            IsPaid = false
        };

    public static Invoice Random
        => Generator.Generate();
}
```
