# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a FakeInvoiceRepository class for the IInvoiceRepository port. It should use NSubstitute, have an Initialise method to reset state, a Given method to seed data, and a Get method to retrieve entities from the in-memory collection."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### IInvoiceRepository.cs (Port Interface)

```csharp
namespace MyApp.Application.Ports;

public interface IInvoiceRepository
{
    Task<Invoice?> GetByIdAsync(Guid id);
    Task<IReadOnlyList<Invoice>> GetAllAsync();
    Task SaveAsync(Invoice invoice);
    Task DeleteAsync(Guid id);
}
```

### Invoice.cs (Domain Entity)

```csharp
namespace MyApp.Domain;

public class Invoice
{
    public Guid Id { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public DateTime CreatedAt { get; set; }
    public string CustomerName { get; set; } = string.Empty;
}
```

### FakeInvoiceRepository.cs

```csharp
using MyApp.Application.Ports;
using MyApp.Domain;
using NSubstitute;

namespace MyApp.Tests.TestDoubles;

public class FakeInvoiceRepository
{
    private readonly List<Invoice> _invoices = new();

    public IInvoiceRepository Instance { get; }

    public FakeInvoiceRepository()
    {
        Instance = Substitute.For<IInvoiceRepository>();
        SetupSubstitute();
    }

    public void Initialise()
    {
        _invoices.Clear();
        SetupSubstitute();
    }

    public void Given(params Invoice[] invoices)
    {
        _invoices.AddRange(invoices);
    }

    public Invoice? Get(Guid id)
    {
        return _invoices.FirstOrDefault(i => i.Id == id);
    }

    public IReadOnlyList<Invoice> GetAll()
    {
        return _invoices.AsReadOnly();
    }

    private void SetupSubstitute()
    {
        Instance.GetByIdAsync(Arg.Any<Guid>())
            .Returns(callInfo =>
            {
                var id = callInfo.Arg<Guid>();
                return _invoices.FirstOrDefault(i => i.Id == id);
            });

        Instance.GetAllAsync()
            .Returns(callInfo => _invoices.AsReadOnly());

        Instance.SaveAsync(Arg.Any<Invoice>())
            .Returns(callInfo =>
            {
                var invoice = callInfo.Arg<Invoice>();
                var existing = _invoices.FindIndex(i => i.Id == invoice.Id);
                if (existing >= 0)
                {
                    _invoices[existing] = invoice;
                }
                else
                {
                    _invoices.Add(invoice);
                }
                return Task.CompletedTask;
            });

        Instance.DeleteAsync(Arg.Any<Guid>())
            .Returns(callInfo =>
            {
                var id = callInfo.Arg<Guid>();
                _invoices.RemoveAll(i => i.Id == id);
                return Task.CompletedTask;
            });
    }
}
```

### Example Usage in a Test

```csharp
using MyApp.Tests.TestDoubles;
using Xunit;

namespace MyApp.Tests;

public class InvoiceServiceTests
{
    private readonly FakeInvoiceRepository _fakeInvoiceRepository;

    public InvoiceServiceTests()
    {
        _fakeInvoiceRepository = new FakeInvoiceRepository();
    }

    [Fact]
    public async Task GetInvoice_WhenInvoiceExists_ReturnsInvoice()
    {
        // Arrange
        var invoice = new Invoice
        {
            Id = Guid.NewGuid(),
            InvoiceNumber = "INV-001",
            Amount = 150.00m,
            CustomerName = "Acme Corp"
        };

        _fakeInvoiceRepository.Given(invoice);

        var service = new InvoiceService(_fakeInvoiceRepository.Instance);

        // Act
        var result = await service.GetByIdAsync(invoice.Id);

        // Assert
        Assert.NotNull(result);
        Assert.Equal(invoice.Id, result.Id);
        Assert.Equal("INV-001", result.InvoiceNumber);
    }

    [Fact]
    public void Get_ReturnsSeededEntity()
    {
        // Arrange
        var invoice = new Invoice
        {
            Id = Guid.NewGuid(),
            InvoiceNumber = "INV-002",
            Amount = 250.00m
        };

        _fakeInvoiceRepository.Given(invoice);

        // Act
        var result = _fakeInvoiceRepository.Get(invoice.Id);

        // Assert
        Assert.NotNull(result);
        Assert.Equal(invoice.Id, result.Id);
    }

    [Fact]
    public void Initialise_ClearsAllSeededData()
    {
        // Arrange
        _fakeInvoiceRepository.Given(new Invoice { Id = Guid.NewGuid() });

        // Act
        _fakeInvoiceRepository.Initialise();

        // Assert
        Assert.Empty(_fakeInvoiceRepository.GetAll());
    }
}
```
