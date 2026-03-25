# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a TestDataBuilder for the `Invoice` entity with properties Id (Guid), Amount (decimal), IssuedDate (DateTime), and CustomerId (Guid). It should support fluent `With` methods and a `Build()` method."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
public class Invoice
{
    public Guid Id { get; set; }
    public decimal Amount { get; set; }
    public DateTime IssuedDate { get; set; }
    public Guid CustomerId { get; set; }
}

public class InvoiceBuilder
{
    private Guid _id = Guid.NewGuid();
    private decimal _amount = 100.00m;
    private DateTime _issuedDate = DateTime.UtcNow;
    private Guid _customerId = Guid.NewGuid();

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

    public InvoiceBuilder WithIssuedDate(DateTime issuedDate)
    {
        _issuedDate = issuedDate;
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
            IssuedDate = _issuedDate,
            CustomerId = _customerId
        };
    }
}
```

### Usage Example

```csharp
var invoice = new InvoiceBuilder()
    .WithAmount(250.50m)
    .WithIssuedDate(new DateTime(2026, 1, 15))
    .WithCustomerId(Guid.Parse("ab12cd34-ef56-7890-ab12-cd34ef567890"))
    .Build();
```
