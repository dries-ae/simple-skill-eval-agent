## Detail: TP4 — `FakeInvoiceRepository creation`

### Test Prompt

"Create a FakeInvoiceRepository class for the IInvoiceRepository port. It should use NSubstitute, have an Initialise method to reset state, a Given method to seed data, and a Get method to retrieve entities from the in-memory collection."

### Generated Output (With Skill)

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **Expected skill:** `dotnet-test-utils-testdoubles-fakes`
- **With-skill pass rate:** 5/5 applicable (100%)
- **Without-skill pass rate:** 2/5 applicable (40%)
- **Guardrails uniquely enforced by the skill:** G18 (Substitute property name), G20 (Given() returns entity), G21 (Initialise() re-creates Substitute)
- **Guardrails violated despite the skill:** None

Note: 23 of 28 total guardrails were N/A because the prompt targets Fake creation rather than test class authoring — the skill's primary domain. The differentiation is clear but narrow in scope for this prompt.
