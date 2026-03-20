# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the `Invoice` domain entity in our .NET test utils project. The entity has properties like Id, Amount, Currency, and IssuedDate. We already have an InvoiceFactory with Default and Random presets."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using System;

namespace TestUtils.Builders;

public class InvoiceBuilder
{
    private Guid _id = Guid.NewGuid();
    private decimal _amount = 100.00m;
    private string _currency = "EUR";
    private DateTime _issuedDate = DateTime.UtcNow;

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

    public InvoiceBuilder WithCurrency(string currency)
    {
        _currency = currency;
        return this;
    }

    public InvoiceBuilder WithIssuedDate(DateTime issuedDate)
    {
        _issuedDate = issuedDate;
        return this;
    }

    public Invoice Build()
    {
        return new Invoice
        {
            Id = _id,
            Amount = _amount,
            Currency = _currency,
            IssuedDate = _issuedDate
        };
    }

    public static InvoiceBuilder Default()
    {
        return new InvoiceBuilder()
            .WithId(Guid.Parse("00000000-0000-0000-0000-000000000001"))
            .WithAmount(250.00m)
            .WithCurrency("EUR")
            .WithIssuedDate(new DateTime(2025, 1, 15, 0, 0, 0, DateTimeKind.Utc));
    }

    public static InvoiceBuilder Random()
    {
        return new InvoiceBuilder()
            .WithId(Guid.NewGuid())
            .WithAmount(InvoiceFactory.Random().Amount)
            .WithCurrency(InvoiceFactory.Random().Currency)
            .WithIssuedDate(InvoiceFactory.Random().IssuedDate);
    }
}
```

### Usage Examples

```csharp
// Using the Default preset
var invoice = InvoiceBuilder.Default().Build();

// Using the Random preset
var invoice = InvoiceBuilder.Random().Build();

// Customizing specific properties
var invoice = InvoiceBuilder.Default()
    .WithAmount(500.00m)
    .WithCurrency("USD")
    .Build();

// Full customization
var invoice = new InvoiceBuilder()
    .WithId(Guid.NewGuid())
    .WithAmount(1234.56m)
    .WithCurrency("GBP")
    .WithIssuedDate(new DateTime(2026, 3, 20, 0, 0, 0, DateTimeKind.Utc))
    .Build();
```
