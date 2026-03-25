# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a Bogus-based factory for generating test data for an `Order` domain object. Properties are Id (Guid), CustomerId (Guid), OrderDate (DateTime), TotalAmount (decimal), Status (OrderStatus enum), and Items (List<string>). Keep it simple — just Default and Random."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks for a "Bogus-based factory for generating test data" for a domain object, requesting `Default` and `Random` properties. This maps directly to the `dotnet-test-utils-testdata-factories` skill, whose description states it "enables the automated generation of TestDataFactory utilities" that "leverage the Bogus library to generate random, realistic data for domain entities." No other skill is a candidate — the handler, controller, test, builder, fake, and validation skills all address different concerns. The match is unambiguous.

## Generated Output

```csharp
using Bogus;
using TodoApi.Core.Orders;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class OrderFactory
{
    private static readonly Faker<Order> Generator = new Faker<Order>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.OrderDate, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.TotalAmount, faker => faker.Random.Decimal(1, 1000))
        .RuleFor(x => x.Status, faker => faker.PickRandom<OrderStatus>())
        .RuleFor(x => x.Items, faker => faker.Make(3, () => faker.Commerce.ProductName()));

    public static Order Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            CustomerId = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
            OrderDate = new DateTime(),
            TotalAmount = 99.99m,
            Status = OrderStatus.Pending,
            Items = []
        };

    public static Order Random
        => Generator.Generate();
}
```
