# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the Order entity in my .NET test project. The Order has properties Id (Guid), CustomerName (string), TotalAmount (decimal), Status (OrderStatus enum), and CreatedAt (DateTime). I need a builder with preset methods like ValidOrder and CancelledOrder."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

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
    public string CustomerName { get; set; }
    public decimal TotalAmount { get; set; }
    public OrderStatus Status { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

```csharp
public class OrderBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _customerName = "John Doe";
    private decimal _totalAmount = 100.00m;
    private OrderStatus _status = OrderStatus.Pending;
    private DateTime _createdAt = DateTime.UtcNow;

    public OrderBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public OrderBuilder WithCustomerName(string customerName)
    {
        _customerName = customerName;
        return this;
    }

    public OrderBuilder WithTotalAmount(decimal totalAmount)
    {
        _totalAmount = totalAmount;
        return this;
    }

    public OrderBuilder WithStatus(OrderStatus status)
    {
        _status = status;
        return this;
    }

    public OrderBuilder WithCreatedAt(DateTime createdAt)
    {
        _createdAt = createdAt;
        return this;
    }

    public Order Build()
    {
        return new Order
        {
            Id = _id,
            CustomerName = _customerName,
            TotalAmount = _totalAmount,
            Status = _status,
            CreatedAt = _createdAt
        };
    }

    public static OrderBuilder ValidOrder()
    {
        return new OrderBuilder()
            .WithId(Guid.NewGuid())
            .WithCustomerName("Jane Smith")
            .WithTotalAmount(250.00m)
            .WithStatus(OrderStatus.Confirmed)
            .WithCreatedAt(DateTime.UtcNow);
    }

    public static OrderBuilder CancelledOrder()
    {
        return new OrderBuilder()
            .WithId(Guid.NewGuid())
            .WithCustomerName("Jane Smith")
            .WithTotalAmount(0.00m)
            .WithStatus(OrderStatus.Cancelled)
            .WithCreatedAt(DateTime.UtcNow.AddDays(-7));
    }
}
```

### Usage Examples

```csharp
// Using the default builder
var order = new OrderBuilder().Build();

// Using a preset
var validOrder = OrderBuilder.ValidOrder().Build();

// Using a preset with overrides
var customOrder = OrderBuilder.ValidOrder()
    .WithCustomerName("Alice Johnson")
    .WithTotalAmount(500.00m)
    .Build();

// Using the cancelled preset
var cancelledOrder = OrderBuilder.CancelledOrder().Build();
```
