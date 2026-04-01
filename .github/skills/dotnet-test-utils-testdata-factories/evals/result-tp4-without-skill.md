# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a TestDataBuilder for my Invoice entity so I can fluently configure test instances with .WithCustomerId() and .WithAmount() methods. The builder should extend a generic base class and include a static Default preset."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

```csharp
public class Invoice
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public decimal Amount { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

```csharp
public abstract class TestDataBuilder<T>
{
    protected abstract T Build();

    public T Create() => Build();

    public static implicit operator T(TestDataBuilder<T> builder) => builder.Build();
}
```

```csharp
public class InvoiceBuilder : TestDataBuilder<Invoice>
{
    private Guid _id = Guid.NewGuid();
    private Guid _customerId = Guid.NewGuid();
    private decimal _amount = 100.00m;
    private DateTime _createdAt = DateTime.UtcNow;

    public static InvoiceBuilder Default => new InvoiceBuilder();

    public InvoiceBuilder WithCustomerId(Guid customerId)
    {
        _customerId = customerId;
        return this;
    }

    public InvoiceBuilder WithAmount(decimal amount)
    {
        _amount = amount;
        return this;
    }

    public InvoiceBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public InvoiceBuilder WithCreatedAt(DateTime createdAt)
    {
        _createdAt = createdAt;
        return this;
    }

    protected override Invoice Build()
    {
        return new Invoice
        {
            Id = _id,
            CustomerId = _customerId,
            Amount = _amount,
            CreatedAt = _createdAt
        };
    }
}
```

### Usage Example

```csharp
// Using the Default preset
var invoice = InvoiceBuilder.Default.Create();

// Fluently configuring specific properties
var customInvoice = InvoiceBuilder.Default
    .WithCustomerId(Guid.Parse("aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"))
    .WithAmount(250.50m)
    .Create();

// Using implicit conversion
Invoice anotherInvoice = InvoiceBuilder.Default
    .WithAmount(999.99m);
```
