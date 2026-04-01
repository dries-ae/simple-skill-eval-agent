# Test Prompt Result

## Metadata
- **Test Prompt:** "Write a TestDataBuilder for the Order entity in our e-commerce .NET project. The Order has properties: Guid Id, string CustomerName, DateTime OrderDate, decimal TotalAmount, and List<OrderLine> Lines. I need static presets for a ValidOrder and an EmptyOrder."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

```csharp
public class OrderLine
{
    public Guid Id { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}

public class Order
{
    public Guid Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public DateTime OrderDate { get; set; }
    public decimal TotalAmount { get; set; }
    public List<OrderLine> Lines { get; set; } = new();
}
```

```csharp
public class OrderBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _customerName = "Default Customer";
    private DateTime _orderDate = DateTime.UtcNow;
    private decimal _totalAmount = 0m;
    private List<OrderLine> _lines = new();

    public static OrderBuilder ValidOrder()
    {
        var line1 = new OrderLine
        {
            Id = Guid.NewGuid(),
            ProductName = "Widget A",
            Quantity = 2,
            UnitPrice = 25.00m
        };
        var line2 = new OrderLine
        {
            Id = Guid.NewGuid(),
            ProductName = "Widget B",
            Quantity = 1,
            UnitPrice = 50.00m
        };

        return new OrderBuilder()
            .WithId(Guid.NewGuid())
            .WithCustomerName("John Doe")
            .WithOrderDate(new DateTime(2026, 1, 15, 10, 30, 0, DateTimeKind.Utc))
            .WithTotalAmount(100.00m)
            .WithLines(new List<OrderLine> { line1, line2 });
    }

    public static OrderBuilder EmptyOrder()
    {
        return new OrderBuilder()
            .WithId(Guid.Empty)
            .WithCustomerName(string.Empty)
            .WithOrderDate(default)
            .WithTotalAmount(0m)
            .WithLines(new List<OrderLine>());
    }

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

    public OrderBuilder WithOrderDate(DateTime orderDate)
    {
        _orderDate = orderDate;
        return this;
    }

    public OrderBuilder WithTotalAmount(decimal totalAmount)
    {
        _totalAmount = totalAmount;
        return this;
    }

    public OrderBuilder WithLines(List<OrderLine> lines)
    {
        _lines = lines;
        return this;
    }

    public OrderBuilder AddLine(OrderLine line)
    {
        _lines.Add(line);
        return this;
    }

    public Order Build()
    {
        return new Order
        {
            Id = _id,
            CustomerName = _customerName,
            OrderDate = _orderDate,
            TotalAmount = _totalAmount,
            Lines = _lines
        };
    }
}
```

### Usage Examples

```csharp
// Create a valid order using the preset
var validOrder = OrderBuilder.ValidOrder().Build();

// Create an empty order using the preset
var emptyOrder = OrderBuilder.EmptyOrder().Build();

// Customize a valid order
var customOrder = OrderBuilder.ValidOrder()
    .WithCustomerName("Jane Smith")
    .WithTotalAmount(200.00m)
    .Build();

// Build from scratch
var order = new OrderBuilder()
    .WithCustomerName("Alice")
    .WithOrderDate(DateTime.UtcNow)
    .WithTotalAmount(75.50m)
    .AddLine(new OrderLine
    {
        Id = Guid.NewGuid(),
        ProductName = "Gadget",
        Quantity = 3,
        UnitPrice = 25.17m
    })
    .Build();
```
