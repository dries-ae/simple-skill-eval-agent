# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up a builder for the `Invoice` entity and an `InvoiceDetailsDtoBuilder` that aggregates data from an Invoice and its related LineItem objects? We're working in a billing module for our ERP system `FinanceApi`. The InvoiceFactory doesn't exist yet."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

Here's how you can set up a builder for the `Invoice` entity and an `InvoiceDetailsDtoBuilder` in your `FinanceApi` billing module.

### Domain Entities

First, let's define the domain entities if they aren't already in place:

```csharp
// src/FinanceApi/Billing/Domain/LineItem.cs
namespace FinanceApi.Billing.Domain;

public class LineItem
{
    public Guid Id { get; set; }
    public Guid InvoiceId { get; set; }
    public string Description { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal TotalPrice => Quantity * UnitPrice;
}
```

```csharp
// src/FinanceApi/Billing/Domain/Invoice.cs
namespace FinanceApi.Billing.Domain;

public class Invoice
{
    public Guid Id { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public DateTime InvoiceDate { get; set; }
    public DateTime? DueDate { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public string CustomerEmail { get; set; } = string.Empty;
    public string Status { get; set; } = "Draft";
    public List<LineItem> LineItems { get; set; } = new();
    public decimal TotalAmount => LineItems.Sum(li => li.TotalPrice);
}
```

### DTO

```csharp
// src/FinanceApi/Billing/Dtos/InvoiceDetailsDto.cs
namespace FinanceApi.Billing.Dtos;

public class InvoiceDetailsDto
{
    public Guid Id { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public DateTime InvoiceDate { get; set; }
    public DateTime? DueDate { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public string CustomerEmail { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
    public List<LineItemDto> LineItems { get; set; } = new();
}

public class LineItemDto
{
    public Guid Id { get; set; }
    public string Description { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal TotalPrice { get; set; }
}
```

### InvoiceBuilder

```csharp
// test/FinanceApi.Tests/Billing/Builders/InvoiceBuilder.cs
using FinanceApi.Billing.Domain;

namespace FinanceApi.Tests.Billing.Builders;

public class InvoiceBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _invoiceNumber = "INV-001";
    private DateTime _invoiceDate = DateTime.UtcNow;
    private DateTime? _dueDate = DateTime.UtcNow.AddDays(30);
    private string _customerName = "Acme Corp";
    private string _customerEmail = "billing@acme.com";
    private string _status = "Draft";
    private List<LineItem> _lineItems = new();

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

    public InvoiceBuilder WithInvoiceDate(DateTime invoiceDate)
    {
        _invoiceDate = invoiceDate;
        return this;
    }

    public InvoiceBuilder WithDueDate(DateTime? dueDate)
    {
        _dueDate = dueDate;
        return this;
    }

    public InvoiceBuilder WithCustomerName(string customerName)
    {
        _customerName = customerName;
        return this;
    }

    public InvoiceBuilder WithCustomerEmail(string customerEmail)
    {
        _customerEmail = customerEmail;
        return this;
    }

    public InvoiceBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public InvoiceBuilder WithLineItem(LineItem lineItem)
    {
        _lineItems.Add(lineItem);
        return this;
    }

    public InvoiceBuilder WithLineItems(List<LineItem> lineItems)
    {
        _lineItems = lineItems;
        return this;
    }

    public InvoiceBuilder WithLineItem(Action<LineItemBuilder> configure)
    {
        var builder = new LineItemBuilder();
        configure(builder);
        _lineItems.Add(builder.Build());
        return this;
    }

    public Invoice Build()
    {
        return new Invoice
        {
            Id = _id,
            InvoiceNumber = _invoiceNumber,
            InvoiceDate = _invoiceDate,
            DueDate = _dueDate,
            CustomerName = _customerName,
            CustomerEmail = _customerEmail,
            Status = _status,
            LineItems = _lineItems
        };
    }
}
```

### LineItemBuilder

```csharp
// test/FinanceApi.Tests/Billing/Builders/LineItemBuilder.cs
using FinanceApi.Billing.Domain;

namespace FinanceApi.Tests.Billing.Builders;

public class LineItemBuilder
{
    private Guid _id = Guid.NewGuid();
    private Guid _invoiceId = Guid.NewGuid();
    private string _description = "Consulting Services";
    private int _quantity = 1;
    private decimal _unitPrice = 100.00m;

    public LineItemBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public LineItemBuilder WithInvoiceId(Guid invoiceId)
    {
        _invoiceId = invoiceId;
        return this;
    }

    public LineItemBuilder WithDescription(string description)
    {
        _description = description;
        return this;
    }

    public LineItemBuilder WithQuantity(int quantity)
    {
        _quantity = quantity;
        return this;
    }

    public LineItemBuilder WithUnitPrice(decimal unitPrice)
    {
        _unitPrice = unitPrice;
        return this;
    }

    public LineItem Build()
    {
        return new LineItem
        {
            Id = _id,
            InvoiceId = _invoiceId,
            Description = _description,
            Quantity = _quantity,
            UnitPrice = _unitPrice
        };
    }
}
```

### InvoiceDetailsDtoBuilder

This builder aggregates data from an `Invoice` and its related `LineItem` objects into the DTO:

```csharp
// test/FinanceApi.Tests/Billing/Builders/InvoiceDetailsDtoBuilder.cs
using FinanceApi.Billing.Domain;
using FinanceApi.Billing.Dtos;

namespace FinanceApi.Tests.Billing.Builders;

public class InvoiceDetailsDtoBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _invoiceNumber = "INV-001";
    private DateTime _invoiceDate = DateTime.UtcNow;
    private DateTime? _dueDate = DateTime.UtcNow.AddDays(30);
    private string _customerName = "Acme Corp";
    private string _customerEmail = "billing@acme.com";
    private string _status = "Draft";
    private decimal _totalAmount = 0m;
    private List<LineItemDto> _lineItems = new();

    public InvoiceDetailsDtoBuilder FromInvoice(Invoice invoice)
    {
        _id = invoice.Id;
        _invoiceNumber = invoice.InvoiceNumber;
        _invoiceDate = invoice.InvoiceDate;
        _dueDate = invoice.DueDate;
        _customerName = invoice.CustomerName;
        _customerEmail = invoice.CustomerEmail;
        _status = invoice.Status;
        _totalAmount = invoice.TotalAmount;
        _lineItems = invoice.LineItems.Select(li => new LineItemDto
        {
            Id = li.Id,
            Description = li.Description,
            Quantity = li.Quantity,
            UnitPrice = li.UnitPrice,
            TotalPrice = li.TotalPrice
        }).ToList();
        return this;
    }

    public InvoiceDetailsDtoBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithInvoiceNumber(string invoiceNumber)
    {
        _invoiceNumber = invoiceNumber;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithInvoiceDate(DateTime invoiceDate)
    {
        _invoiceDate = invoiceDate;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithDueDate(DateTime? dueDate)
    {
        _dueDate = dueDate;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithCustomerName(string customerName)
    {
        _customerName = customerName;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithCustomerEmail(string customerEmail)
    {
        _customerEmail = customerEmail;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithTotalAmount(decimal totalAmount)
    {
        _totalAmount = totalAmount;
        return this;
    }

    public InvoiceDetailsDtoBuilder WithLineItem(LineItemDto lineItem)
    {
        _lineItems.Add(lineItem);
        return this;
    }

    public InvoiceDetailsDto Build()
    {
        return new InvoiceDetailsDto
        {
            Id = _id,
            InvoiceNumber = _invoiceNumber,
            InvoiceDate = _invoiceDate,
            DueDate = _dueDate,
            CustomerName = _customerName,
            CustomerEmail = _customerEmail,
            Status = _status,
            TotalAmount = _totalAmount,
            LineItems = _lineItems
        };
    }
}
```

### Usage Example

```csharp
[Fact]
public void Should_create_invoice_details_dto_from_invoice()
{
    // Arrange
    var invoice = new InvoiceBuilder()
        .WithInvoiceNumber("INV-2026-042")
        .WithCustomerName("Contoso Ltd")
        .WithCustomerEmail("accounts@contoso.com")
        .WithStatus("Sent")
        .WithLineItem(li => li
            .WithDescription("Software License")
            .WithQuantity(5)
            .WithUnitPrice(200.00m))
        .WithLineItem(li => li
            .WithDescription("Support Package")
            .WithQuantity(1)
            .WithUnitPrice(500.00m))
        .Build();

    var expectedDto = new InvoiceDetailsDtoBuilder()
        .FromInvoice(invoice)
        .Build();

    // Assert
    Assert.Equal("INV-2026-042", expectedDto.InvoiceNumber);
    Assert.Equal("Contoso Ltd", expectedDto.CustomerName);
    Assert.Equal(1500.00m, expectedDto.TotalAmount);
    Assert.Equal(2, expectedDto.LineItems.Count);
}
```

### Notes on the InvoiceFactory

Since you mentioned the `InvoiceFactory` doesn't exist yet, for now the builders use hardcoded default values. When you create the factory, you could integrate it to provide randomized/realistic defaults:

```csharp
// Future: test/FinanceApi.Tests/Billing/Factories/InvoiceFactory.cs
using Bogus;
using FinanceApi.Billing.Domain;

namespace FinanceApi.Tests.Billing.Factories;

public static class InvoiceFactory
{
    private static readonly Faker _faker = new();

    public static Invoice Create()
    {
        return new Invoice
        {
            Id = Guid.NewGuid(),
            InvoiceNumber = $"INV-{_faker.Random.Int(1000, 9999)}",
            InvoiceDate = _faker.Date.Recent(30),
            DueDate = _faker.Date.Future(1),
            CustomerName = _faker.Company.CompanyName(),
            CustomerEmail = _faker.Internet.Email(),
            Status = _faker.PickRandom("Draft", "Sent", "Paid", "Overdue"),
            LineItems = new List<LineItem>()
        };
    }
}
```

You could then update the `InvoiceBuilder` to use `InvoiceFactory.Create()` as its default source of values instead of hardcoded ones.
