# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the `Invoice` entity with properties Id (Guid), Amount (decimal), IssuedAt (DateTime), and CustomerId (Guid). I need a fluent builder with a `With` method for each property and a preset for a default invoice."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
public class Invoice
{
    public Guid Id { get; set; }
    public decimal Amount { get; set; }
    public DateTime IssuedAt { get; set; }
    public Guid CustomerId { get; set; }
}
```

```csharp
public class InvoiceBuilder
{
    private Guid _id = Guid.NewGuid();
    private decimal _amount = 100.00m;
    private DateTime _issuedAt = DateTime.UtcNow;
    private Guid _customerId = Guid.NewGuid();

    public static InvoiceBuilder Default() => new InvoiceBuilder();

    public InvoiceBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public InvoiceBuilder WithAmount(decimal amount)
    {
        _amount = amount;
        return this;
    }

    public InvoiceBuilder WithIssuedAt(DateTime issuedAt)
    {
        _issuedAt = issuedAt;
        return this;
    }

    public InvoiceBuilder WithCustomerId(Guid customerId)
    {
        _customerId = customerId;
        return this;
    }

    public Invoice Build()
    {
        return new Invoice
        {
            Id = _id,
            Amount = _amount,
            IssuedAt = _issuedAt,
            CustomerId = _customerId
        };
    }
}
```

### Usage Example

```csharp
// Using the default preset
var invoice = InvoiceBuilder.Default().Build();

// Customizing specific properties
var customInvoice = InvoiceBuilder.Default()
    .WithAmount(250.50m)
    .WithCustomerId(Guid.Parse("a1b2c3d4-e5f6-7890-abcd-ef1234567890"))
    .Build();
```
