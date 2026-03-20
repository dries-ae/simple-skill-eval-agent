# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataFactory for the `Order` entity which has properties Id (Guid), CustomerId (Guid), OrderDate (DateTime), TotalAmount (decimal), Status (OrderStatus enum), and Description (string). The CustomerId references the Customer entity."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 20, 2026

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
        .RuleFor(x => x.Description, faker => faker.Rant.Review());

    public static Order Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            CustomerId = CustomerFactory.Default.Id,
            OrderDate = new DateTime(),
            TotalAmount = 99.99m,
            Status = OrderStatus.Pending,
            Description = "Default Description",
        };

    public static Order Random
        => Generator.Generate();
}
```
