# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a FakeInvoiceRepository class for the Invoice entity. The repository interface IInvoiceRepository has methods GetById, GetAll, Create, Update, and Delete. The Fake should use NSubstitute and support Given/Get/Initialise methods."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

### IInvoiceRepository.cs

```csharp
public interface IInvoiceRepository
{
    Task<Invoice?> GetById(Guid id);
    Task<IEnumerable<Invoice>> GetAll();
    Task Create(Invoice invoice);
    Task Update(Invoice invoice);
    Task Delete(Guid id);
}
```

### Invoice.cs

```csharp
public class Invoice
{
    public Guid Id { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public DateTime InvoiceDate { get; set; }
    public decimal Amount { get; set; }
    public string CustomerName { get; set; } = string.Empty;
}
```

### FakeInvoiceRepository.cs

```csharp
using NSubstitute;

public class FakeInvoiceRepository
{
    public IInvoiceRepository Mock { get; }

    private readonly List<Invoice> _invoices = new();

    public FakeInvoiceRepository()
    {
        Mock = Substitute.For<IInvoiceRepository>();

        Mock.GetById(Arg.Any<Guid>())
            .Returns(callInfo =>
            {
                var id = callInfo.Arg<Guid>();
                return _invoices.FirstOrDefault(i => i.Id == id);
            });

        Mock.GetAll()
            .Returns(callInfo => _invoices.AsEnumerable());

        Mock.Create(Arg.Any<Invoice>())
            .Returns(callInfo =>
            {
                var invoice = callInfo.Arg<Invoice>();
                _invoices.Add(invoice);
                return Task.CompletedTask;
            });

        Mock.Update(Arg.Any<Invoice>())
            .Returns(callInfo =>
            {
                var invoice = callInfo.Arg<Invoice>();
                var existing = _invoices.FirstOrDefault(i => i.Id == invoice.Id);
                if (existing != null)
                {
                    _invoices.Remove(existing);
                    _invoices.Add(invoice);
                }
                return Task.CompletedTask;
            });

        Mock.Delete(Arg.Any<Guid>())
            .Returns(callInfo =>
            {
                var id = callInfo.Arg<Guid>();
                var existing = _invoices.FirstOrDefault(i => i.Id == id);
                if (existing != null)
                {
                    _invoices.Remove(existing);
                }
                return Task.CompletedTask;
            });
    }

    /// <summary>
    /// Initialises the fake repository with a predefined set of invoices.
    /// </summary>
    public void Initialise(params Invoice[] invoices)
    {
        _invoices.Clear();
        _invoices.AddRange(invoices);
    }

    /// <summary>
    /// Initialises the fake repository with a collection of invoices.
    /// </summary>
    public void Initialise(IEnumerable<Invoice> invoices)
    {
        _invoices.Clear();
        _invoices.AddRange(invoices);
    }

    /// <summary>
    /// Configures GetById to return a specific invoice for a given id.
    /// </summary>
    public void GivenGetByIdReturns(Guid id, Invoice? invoice)
    {
        Mock.GetById(id).Returns(invoice);
    }

    /// <summary>
    /// Configures GetAll to return a specific collection of invoices.
    /// </summary>
    public void GivenGetAllReturns(IEnumerable<Invoice> invoices)
    {
        Mock.GetAll().Returns(invoices);
    }

    /// <summary>
    /// Configures Create to throw an exception.
    /// </summary>
    public void GivenCreateThrows(Exception exception)
    {
        Mock.Create(Arg.Any<Invoice>()).Returns<Task>(_ => throw exception);
    }

    /// <summary>
    /// Configures Update to throw an exception.
    /// </summary>
    public void GivenUpdateThrows(Exception exception)
    {
        Mock.Update(Arg.Any<Invoice>()).Returns<Task>(_ => throw exception);
    }

    /// <summary>
    /// Configures Delete to throw an exception.
    /// </summary>
    public void GivenDeleteThrows(Exception exception)
    {
        Mock.Delete(Arg.Any<Guid>()).Returns<Task>(_ => throw exception);
    }

    /// <summary>
    /// Gets all invoices currently stored in the fake repository.
    /// </summary>
    public IReadOnlyList<Invoice> GetStoredInvoices()
    {
        return _invoices.AsReadOnly();
    }

    /// <summary>
    /// Gets a specific invoice by id from the internal store.
    /// </summary>
    public Invoice? GetStoredInvoice(Guid id)
    {
        return _invoices.FirstOrDefault(i => i.Id == id);
    }
}
```

### Usage Example

```csharp
[TestFixture]
public class InvoiceServiceTests
{
    private FakeInvoiceRepository _fakeInvoiceRepository;

    [SetUp]
    public void SetUp()
    {
        _fakeInvoiceRepository = new FakeInvoiceRepository();
    }

    [Test]
    public async Task GetById_ReturnsInvoice_WhenExists()
    {
        // Arrange
        var invoice = new Invoice
        {
            Id = Guid.NewGuid(),
            InvoiceNumber = "INV-001",
            InvoiceDate = DateTime.UtcNow,
            Amount = 100.00m,
            CustomerName = "Acme Corp"
        };

        _fakeInvoiceRepository.Initialise(invoice);

        // Act
        var result = await _fakeInvoiceRepository.Mock.GetById(invoice.Id);

        // Assert
        Assert.That(result, Is.Not.Null);
        Assert.That(result!.InvoiceNumber, Is.EqualTo("INV-001"));
    }

    [Test]
    public async Task Create_AddsInvoiceToStore()
    {
        // Arrange
        var invoice = new Invoice
        {
            Id = Guid.NewGuid(),
            InvoiceNumber = "INV-002",
            InvoiceDate = DateTime.UtcNow,
            Amount = 250.00m,
            CustomerName = "Test Customer"
        };

        // Act
        await _fakeInvoiceRepository.Mock.Create(invoice);

        // Assert
        var stored = _fakeInvoiceRepository.GetStoredInvoices();
        Assert.That(stored, Has.Count.EqualTo(1));
        Assert.That(stored[0].InvoiceNumber, Is.EqualTo("INV-002"));
    }
}
```
