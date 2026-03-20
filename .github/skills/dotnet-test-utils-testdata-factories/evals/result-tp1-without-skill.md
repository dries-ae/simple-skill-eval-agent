# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataFactory for the `Order` entity which has properties Id (Guid), CustomerId (Guid), OrderDate (DateTime), TotalAmount (decimal), Status (OrderStatus enum), and Description (string). The CustomerId references the Customer entity."
- **Mode:** Without Skill
- **Skill:** N/A
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using Bogus;

namespace MyProject.Tests.TestUtils;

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
    public string Description { get; set; } = string.Empty;
}

public static class OrderTestDataFactory
{
    private static readonly Faker<Order> _faker = new Faker<Order>()
        .RuleFor(o => o.Id, f => f.Random.Guid())
        .RuleFor(o => o.CustomerId, f => f.Random.Guid())
        .RuleFor(o => o.OrderDate, f => f.Date.Past(1))
        .RuleFor(o => o.TotalAmount, f => f.Finance.Amount(10, 5000))
        .RuleFor(o => o.Status, f => f.PickRandom<OrderStatus>())
        .RuleFor(o => o.Description, f => f.Commerce.ProductDescription());

    public static Order Create()
    {
        return _faker.Generate();
    }

    public static Order Create(Action<Order> configure)
    {
        var order = _faker.Generate();
        configure(order);
        return order;
    }

    public static List<Order> CreateMany(int count = 3)
    {
        return _faker.Generate(count);
    }

    public static Order CreateWithCustomer(Guid customerId)
    {
        return _faker.Clone()
            .RuleFor(o => o.CustomerId, _ => customerId)
            .Generate();
    }

    public static Order CreatePending()
    {
        return _faker.Clone()
            .RuleFor(o => o.Status, _ => OrderStatus.Pending)
            .Generate();
    }

    public static Order CreateConfirmed()
    {
        return _faker.Clone()
            .RuleFor(o => o.Status, _ => OrderStatus.Confirmed)
            .Generate();
    }

    public static Order CreateCancelled()
    {
        return _faker.Clone()
            .RuleFor(o => o.Status, _ => OrderStatus.Cancelled)
            .Generate();
    }
}
```
