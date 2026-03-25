# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a FakeInvoiceRepository class for the Invoice entity. The repository interface IInvoiceRepository has methods GetById, GetAll, Create, Update, and Delete. The Fake should use NSubstitute and support Given/Get/Initialise methods."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdoubles-fakes`
- **Skill applied:** `dotnet-test-utils-testdoubles-fakes`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks to create a **Fake** class for a repository interface using **NSubstitute**, with **Given/Get/Initialise** helper methods. This maps directly to the `dotnet-test-utils-testdoubles-fakes` skill, which is described as: "Generate TestDoubles, specifically Fakes, to support automated tests in a .NET solution using ports and adapters architecture." Every key term in the prompt — "Fake", "NSubstitute", "Given", "Get", "Initialise", and the repository pattern — is a core concept covered by this skill. No other skill comes close:

- `dotnet-test-unit-integration` covers writing integration tests, not generating Fake classes themselves.
- `dotnet-test-utils-testdata-builders` and `dotnet-test-utils-testdata-factories` deal with test data construction, not test doubles.
- `dotnet-test-utils-validation-methods` deals with assertion helpers, not mocking.
- The remaining skills (`dotnet-dev-handler`, `dotnet-dev-http-controller`, `skill-evals`, `agent-customization`) are unrelated to test doubles.

## Generated Output

```csharp
using NSubstitute;
using NSubstitute.ClearExtensions;

namespace Api.Tests.Utils.TestDoubles.Fakes;

public class FakeInvoiceRepository
{
    public IInvoiceRepository Substitute { get; private set; }
    public List<Invoice> Invoices { get; private set; }

    public FakeInvoiceRepository()
    {
        Substitute = NSubstitute.Substitute.For<IInvoiceRepository>();
        Initialise();
    }

    public void Initialise()
    {
        Invoices = [];

        Substitute.ClearSubstitute();

        Substitute
            .Create(Arg.Any<Invoice>())
            .Returns(x =>
            {
                var invoice = x.Arg<Invoice>();
                Invoices.Add(invoice);
                return invoice;
            });

        Substitute
            .GetById(Arg.Any<Guid>())
            .Returns(x => Invoices.SingleOrDefault(i => i.Id == x.Arg<Guid>()));

        Substitute
            .GetAll()
            .Returns(Invoices);

        Substitute
            .Update(Arg.Any<Invoice>())
            .Returns(x =>
            {
                var updated = x.Arg<Invoice>();
                var existing = Invoices.SingleOrDefault(i => i.Id == updated.Id);
                if (existing != null)
                {
                    Invoices.Remove(existing);
                    Invoices.Add(updated);
                }
                return updated;
            });

        Substitute
            .Delete(Arg.Do<Invoice>(x => Invoices.Remove(x)));
    }

    public Invoice Given(Invoice invoice)
    {
        Invoices.Add(invoice);
        return invoice;
    }

    public Invoice Get(Guid id)
    {
        return Invoices.Single(i => i.Id == id);
    }
}
```
