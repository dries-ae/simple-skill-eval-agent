# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a TestDataBuilder for the Order entity in my e-commerce ShopApi project. It should have a Random static preset that uses Bogus to populate realistic fake data, and fluent With methods for overriding individual properties like Title, TotalAmount, and CustomerId."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

```csharp
using Bogus;

namespace ShopApi.Tests.TestData;

public class OrderBuilder
{
    private string _title;
    private decimal _totalAmount;
    private Guid _customerId;
    private DateTime _createdAt;
    private string _status;
    private Guid _id;

    private static readonly Faker _faker = new();

    private OrderBuilder()
    {
        _id = Guid.NewGuid();
        _title = string.Empty;
        _totalAmount = 0m;
        _customerId = Guid.NewGuid();
        _createdAt = DateTime.UtcNow;
        _status = "Pending";
    }

    public static OrderBuilder Random()
    {
        var faker = new Faker();
        return new OrderBuilder
        {
            _id = Guid.NewGuid(),
            _title = faker.Commerce.ProductName(),
            _totalAmount = decimal.Parse(faker.Commerce.Price(10, 500)),
            _customerId = Guid.NewGuid(),
            _createdAt = faker.Date.Recent(30),
            _status = faker.PickRandom("Pending", "Processing", "Shipped", "Delivered", "Cancelled")
        };
    }

    public OrderBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public OrderBuilder WithTitle(string title)
    {
        _title = title;
        return this;
    }

    public OrderBuilder WithTotalAmount(decimal totalAmount)
    {
        _totalAmount = totalAmount;
        return this;
    }

    public OrderBuilder WithCustomerId(Guid customerId)
    {
        _customerId = customerId;
        return this;
    }

    public OrderBuilder WithCreatedAt(DateTime createdAt)
    {
        _createdAt = createdAt;
        return this;
    }

    public OrderBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public Order Build()
    {
        return new Order
        {
            Id = _id,
            Title = _title,
            TotalAmount = _totalAmount,
            CustomerId = _customerId,
            CreatedAt = _createdAt,
            Status = _status
        };
    }
}
```

### Example Usage

```csharp
// Create a fully random order
var randomOrder = OrderBuilder.Random().Build();

// Create a random order with specific overrides
var customOrder = OrderBuilder.Random()
    .WithTitle("Special Widget")
    .WithTotalAmount(99.99m)
    .WithCustomerId(Guid.Parse("aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"))
    .Build();
```
