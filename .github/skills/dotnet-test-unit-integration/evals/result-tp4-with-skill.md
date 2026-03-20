# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a FakeInvoiceRepository class for the IInvoiceRepository port. It should use NSubstitute, have an Initialise method to reset state, a Given method to seed data, and a Get method to retrieve entities from the in-memory collection."
- **Mode:** With Skill
- **Skill:** `dotnet-test-unit-integration`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using NSubstitute;

namespace ExampleApi.Tests.Utils.TestDoubles;

public class FakeInvoiceRepository
{
    public IInvoiceRepository Substitute { get; private set; } = default!;

    private readonly List<Invoice> _invoices = [];

    public FakeInvoiceRepository()
    {
        Initialise();
    }

    public void Initialise()
    {
        _invoices.Clear();
        Substitute = NSubstitute.Substitute.For<IInvoiceRepository>();

        Substitute
            .Create(Arg.Any<Invoice>())
            .Returns(callInfo =>
            {
                var invoice = callInfo.Arg<Invoice>();
                _invoices.Add(invoice);
                return invoice;
            });

        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(callInfo =>
            {
                var id = callInfo.Arg<Guid>();
                return _invoices.SingleOrDefault(x => x.Id == id);
            });

        Substitute
            .GetAll()
            .Returns(_ => _invoices.AsEnumerable());

        Substitute
            .Update(Arg.Any<Invoice>())
            .Returns(callInfo =>
            {
                var invoice = callInfo.Arg<Invoice>();
                var index = _invoices.FindIndex(x => x.Id == invoice.Id);
                if (index >= 0) _invoices[index] = invoice;
                return invoice;
            });

        Substitute
            .Delete(Arg.Any<Guid>())
            .Returns(callInfo =>
            {
                var id = callInfo.Arg<Guid>();
                var invoice = _invoices.SingleOrDefault(x => x.Id == id);
                if (invoice != null) _invoices.Remove(invoice);
                return invoice != null;
            });
    }

    public Invoice Given(Invoice invoice)
    {
        _invoices.Add(invoice);
        return invoice;
    }

    public Invoice? Get(Guid id)
    {
        return _invoices.SingleOrDefault(x => x.Id == id);
    }
}
```
