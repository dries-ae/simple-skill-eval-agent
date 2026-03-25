# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a builder class for constructing Order test data objects in my .NET test project. It should use the builder pattern with fluent methods like WithCustomerName, WithTotalAmount, and WithStatus so I can easily create Order instances in my tests with sensible defaults."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** 2026-03-24

## Generated Output

```csharp
public class Order
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
    public string Status { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
}
```

```csharp
public class OrderBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _customerName = "John Doe";
    private decimal _totalAmount = 99.99m;
    private string _status = "Pending";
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

    public OrderBuilder WithStatus(string status)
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
}
```

### Usage Examples

```csharp
// Create an order with all defaults
var defaultOrder = new OrderBuilder().Build();

// Create an order with a specific customer name and amount
var customOrder = new OrderBuilder()
    .WithCustomerName("Jane Smith")
    .WithTotalAmount(250.00m)
    .Build();

// Create a completed order
var completedOrder = new OrderBuilder()
    .WithCustomerName("Bob Johnson")
    .WithTotalAmount(149.95m)
    .WithStatus("Completed")
    .Build();

// Create a cancelled order with a specific date
var cancelledOrder = new OrderBuilder()
    .WithStatus("Cancelled")
    .WithCreatedAt(new DateTime(2026, 1, 15, 10, 30, 0, DateTimeKind.Utc))
    .Build();
```
