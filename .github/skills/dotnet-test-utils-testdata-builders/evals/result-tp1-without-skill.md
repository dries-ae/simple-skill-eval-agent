# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the `Invoice` domain entity in our billing module. The Invoice has properties Id (Guid), InvoiceNumber (string), Amount (decimal), IssuedDate (DateTime), and Status (InvoiceStatus enum). The project namespace is BillingApi. Also create the corresponding InvoiceCreateDtoBuilder that maps from the Invoice entity to InvoiceCreateDto."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

### InvoiceStatus.cs

```csharp
namespace BillingApi;

public enum InvoiceStatus
{
    Draft,
    Sent,
    Paid,
    Overdue,
    Cancelled
}
```

### Invoice.cs

```csharp
namespace BillingApi;

public class Invoice
{
    public Guid Id { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public DateTime IssuedDate { get; set; }
    public InvoiceStatus Status { get; set; }
}
```

### InvoiceCreateDto.cs

```csharp
namespace BillingApi;

public class InvoiceCreateDto
{
    public string InvoiceNumber { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public DateTime IssuedDate { get; set; }
    public InvoiceStatus Status { get; set; }
}
```

### InvoiceBuilder.cs

```csharp
namespace BillingApi.Tests.Builders;

public class InvoiceBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _invoiceNumber = "INV-001";
    private decimal _amount = 100.00m;
    private DateTime _issuedDate = DateTime.UtcNow;
    private InvoiceStatus _status = InvoiceStatus.Draft;

    public InvoiceBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public InvoiceBuilder WithInvoiceNumber(string invoiceNumber)
    {
        _invoiceNumber = invoiceNumber;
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

    public InvoiceBuilder WithStatus(InvoiceStatus status)
    {
        _status = status;
        return this;
    }

    public Invoice Build()
    {
        return new Invoice
        {
            Id = _id,
            InvoiceNumber = _invoiceNumber,
            Amount = _amount,
            IssuedDate = _issuedDate,
            Status = _status
        };
    }

    public static InvoiceBuilder Default() => new();

    public static InvoiceBuilder PaidInvoice() =>
        new InvoiceBuilder()
            .WithStatus(InvoiceStatus.Paid)
            .WithAmount(250.00m);

    public static InvoiceBuilder OverdueInvoice() =>
        new InvoiceBuilder()
            .WithStatus(InvoiceStatus.Overdue)
            .WithIssuedDate(DateTime.UtcNow.AddDays(-60));
}
```

### InvoiceCreateDtoBuilder.cs

```csharp
namespace BillingApi.Tests.Builders;

public class InvoiceCreateDtoBuilder
{
    private string _invoiceNumber = "INV-001";
    private decimal _amount = 100.00m;
    private DateTime _issuedDate = DateTime.UtcNow;
    private InvoiceStatus _status = InvoiceStatus.Draft;

    public InvoiceCreateDtoBuilder WithInvoiceNumber(string invoiceNumber)
    {
        _invoiceNumber = invoiceNumber;
        return this;
    }

    public InvoiceCreateDtoBuilder WithAmount(decimal amount)
    {
        _amount = amount;
        return this;
    }

    public InvoiceCreateDtoBuilder WithIssuedDate(DateTime issuedDate)
    {
        _issuedDate = issuedDate;
        return this;
    }

    public InvoiceCreateDtoBuilder WithStatus(InvoiceStatus status)
    {
        _status = status;
        return this;
    }

    public InvoiceCreateDto Build()
    {
        return new InvoiceCreateDto
        {
            InvoiceNumber = _invoiceNumber,
            Amount = _amount,
            IssuedDate = _issuedDate,
            Status = _status
        };
    }

    public static InvoiceCreateDtoBuilder FromInvoice(Invoice invoice)
    {
        return new InvoiceCreateDtoBuilder()
            .WithInvoiceNumber(invoice.InvoiceNumber)
            .WithAmount(invoice.Amount)
            .WithIssuedDate(invoice.IssuedDate)
            .WithStatus(invoice.Status);
    }

    public static InvoiceCreateDtoBuilder FromInvoiceBuilder(InvoiceBuilder invoiceBuilder)
    {
        var invoice = invoiceBuilder.Build();
        return FromInvoice(invoice);
    }

    public static InvoiceCreateDtoBuilder Default() => new();
}
```
