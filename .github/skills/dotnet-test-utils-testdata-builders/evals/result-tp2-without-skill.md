# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a builder for `OrderCreateDto` that maps from our `Order` domain entity. The DTO has CustomerId, ProductIds, and TotalPrice. Also create the generic TestDataBuilder<T> base class if it doesn't exist yet."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### TestDataBuilder\<T\> Base Class

```csharp
public abstract class TestDataBuilder<T>
{
    public abstract T Build();

    public static implicit operator T(TestDataBuilder<T> builder) => builder.Build();
}
```

### OrderCreateDto

```csharp
public class OrderCreateDto
{
    public Guid CustomerId { get; set; }
    public List<Guid> ProductIds { get; set; } = new();
    public decimal TotalPrice { get; set; }
}
```

### Order Domain Entity

```csharp
public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public List<Guid> ProductIds { get; set; } = new();
    public decimal TotalPrice { get; set; }
}
```

### OrderCreateDtoBuilder

```csharp
public class OrderCreateDtoBuilder : TestDataBuilder<OrderCreateDto>
{
    private Guid _customerId = Guid.NewGuid();
    private List<Guid> _productIds = new() { Guid.NewGuid() };
    private decimal _totalPrice = 99.99m;

    public OrderCreateDtoBuilder WithCustomerId(Guid customerId)
    {
        _customerId = customerId;
        return this;
    }

    public OrderCreateDtoBuilder WithProductIds(List<Guid> productIds)
    {
        _productIds = productIds;
        return this;
    }

    public OrderCreateDtoBuilder WithTotalPrice(decimal totalPrice)
    {
        _totalPrice = totalPrice;
        return this;
    }

    public OrderCreateDtoBuilder FromOrder(Order order)
    {
        _customerId = order.CustomerId;
        _productIds = order.ProductIds;
        _totalPrice = order.TotalPrice;
        return this;
    }

    public override OrderCreateDto Build()
    {
        return new OrderCreateDto
        {
            CustomerId = _customerId,
            ProductIds = _productIds,
            TotalPrice = _totalPrice
        };
    }
}
```

### Usage Example

```csharp
// Build with defaults
var dto = new OrderCreateDtoBuilder().Build();

// Build from an existing Order domain entity
var order = new Order
{
    Id = Guid.NewGuid(),
    CustomerId = Guid.NewGuid(),
    ProductIds = new List<Guid> { Guid.NewGuid(), Guid.NewGuid() },
    TotalPrice = 250.00m
};

var dtoFromOrder = new OrderCreateDtoBuilder()
    .FromOrder(order)
    .Build();

// Build with custom values
var customDto = new OrderCreateDtoBuilder()
    .WithCustomerId(Guid.Parse("aaaa-bbbb-cccc-dddd"))
    .WithProductIds(new List<Guid> { Guid.NewGuid() })
    .WithTotalPrice(49.95m)
    .Build();
```
