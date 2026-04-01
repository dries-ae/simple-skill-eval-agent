# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate an OrderFactory for my e-commerce project. The Order entity (in ShopApi.Core.Orders) has: Id (Guid), CustomerId (Guid), TotalAmount (decimal), Status (OrderStatus enum), Items (List<OrderLine>), PlacedAt (DateTime). I also need an Admin preset that represents an internal/staff order and a Guest preset for anonymous checkout orders."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks to "Generate an OrderFactory" with named presets (`Admin`, `Guest`). This directly matches the `dotnet-test-utils-testdata-factories` skill, which is described as enabling "the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects" using the factory pattern with Bogus. The prompt's request for a factory class with Default/named/Random instances, domain entity properties, and preset scenarios aligns perfectly with this skill's purpose. No other skill is relevant — the handler, controller, test, builder, fake, and validation skills all address different concerns.

## Generated Output

```csharp
using Bogus;
using ShopApi.Core.Orders;

namespace ShopApi.Tests.Utils.TestData.Factories;

public static class OrderFactory
{
    private static readonly Faker<Order> Generator = new Faker<Order>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.CustomerId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.TotalAmount, faker => faker.Random.Decimal(1, 10000))
        .RuleFor(x => x.Status, faker => faker.PickRandom<OrderStatus>())
        .RuleFor(x => x.Items, faker => [])
        .RuleFor(x => x.PlacedAt, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static Order Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            CustomerId = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
            TotalAmount = 99.99m,
            Status = OrderStatus.Pending,
            Items = [],
            PlacedAt = new DateTime()
        };

    public static Order Admin
        => new()
        {
            Id = new Guid("33333333-cccc-cccc-cccc-333333333333"),
            CustomerId = new Guid("00000000-aaaa-aaaa-aaaa-000000000000"),
            TotalAmount = 0.00m,
            Status = OrderStatus.Completed,
            Items = [],
            PlacedAt = new DateTime()
        };

    public static Order Guest
        => new()
        {
            Id = new Guid("44444444-dddd-dddd-dddd-444444444444"),
            CustomerId = Guid.Empty,
            TotalAmount = 49.99m,
            Status = OrderStatus.Pending,
            Items = [],
            PlacedAt = new DateTime()
        };

    public static Order Random
        => Generator.Generate();
}
```
