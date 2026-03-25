# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a Bogus-based factory for generating test data for an `Order` domain object. Properties are Id (Guid), CustomerId (Guid), OrderDate (DateTime), TotalAmount (decimal), Status (OrderStatus enum), and Items (List<string>). Keep it simple — just Default and Random."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
public enum OrderStatus
{
    Pending,
    Confirmed,
    Shipped,
    Delivered,
    Cancelled
}

public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public DateTime OrderDate { get; set; }
    public decimal TotalAmount { get; set; }
    public OrderStatus Status { get; set; }
    public List<string> Items { get; set; } = new();
}
```

```csharp
using Bogus;

public static class OrderFactory
{
    public static Order Default()
    {
        return new Order
        {
            Id = Guid.Parse("00000000-0000-0000-0000-000000000001"),
            CustomerId = Guid.Parse("00000000-0000-0000-0000-000000000002"),
            OrderDate = new DateTime(2026, 1, 1, 12, 0, 0, DateTimeKind.Utc),
            TotalAmount = 100.00m,
            Status = OrderStatus.Pending,
            Items = new List<string> { "Item1", "Item2" }
        };
    }

    public static Order Random()
    {
        var faker = new Faker<Order>()
            .RuleFor(o => o.Id, f => f.Random.Guid())
            .RuleFor(o => o.CustomerId, f => f.Random.Guid())
            .RuleFor(o => o.OrderDate, f => f.Date.Past(1))
            .RuleFor(o => o.TotalAmount, f => f.Finance.Amount(10, 5000))
            .RuleFor(o => o.Status, f => f.PickRandom<OrderStatus>())
            .RuleFor(o => o.Items, f => f.Make(f.Random.Int(1, 5), () => f.Commerce.ProductName()).ToList());

        return faker.Generate();
    }
}
```
