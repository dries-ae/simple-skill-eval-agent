# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a FakeInvoiceRepository class for the Invoice entity. The repository interface IInvoiceRepository has methods GetById, GetAll, Create, Update, and Delete. The Fake should use NSubstitute and support Given/Get/Initialise methods."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-unit-integration`
- **Generated at:** 2026-03-24

## Generated Output

```csharp
using NSubstitute;

namespace ExampleApi.Tests.Utils.TestDoubles;

public class FakeInvoiceRepository
{
    public IInvoiceRepository Substitute { get; private set; }

    public List<Invoice> Invoices { get; private set; } = [];

    public FakeInvoiceRepository()
    {
        Substitute = NSubstitute.Substitute.For<IInvoiceRepository>();
        ConfigureDefaults();
    }

    public void Initialise()
    {
        Invoices = [];
        Substitute.ClearReceivedCalls();
        ConfigureDefaults();
    }

    public Invoice Given(Invoice invoice)
    {
        Invoices.Add(invoice);
        return invoice;
    }

    public Invoice Get(Guid id) => Invoices.Single(x => x.Id == id);

    private void ConfigureDefaults()
    {
        Substitute.GetById(Arg.Any<Guid>())
            .Returns(callInfo =>
            {
                var id = callInfo.Arg<Guid>();
                return Invoices.SingleOrDefault(x => x.Id == id);
            });

        Substitute.GetAll()
            .Returns(callInfo => Invoices.AsEnumerable());

        Substitute.Create(Arg.Any<Invoice>())
            .Returns(callInfo =>
            {
                var invoice = callInfo.Arg<Invoice>();
                Invoices.Add(invoice);
                return invoice;
            });

        Substitute.Update(Arg.Any<Invoice>())
            .Returns(callInfo =>
            {
                var invoice = callInfo.Arg<Invoice>();
                var index = Invoices.FindIndex(x => x.Id == invoice.Id);
                if (index >= 0)
                {
                    Invoices[index] = invoice;
                }
                return invoice;
            });

        Substitute.Delete(Arg.Any<Guid>())
            .Returns(callInfo =>
            {
                var id = callInfo.Arg<Guid>();
                var invoice = Invoices.SingleOrDefault(x => x.Id == id);
                if (invoice != null)
                {
                    Invoices.Remove(invoice);
                }
                return invoice != null;
            });
    }
}
```
