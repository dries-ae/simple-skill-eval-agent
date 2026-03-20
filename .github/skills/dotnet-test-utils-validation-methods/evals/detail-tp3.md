## Detail: TP3 — `InvoiceDetailsDto validation with related entities`

### Test Prompt

"Create a validation extension for an InvoiceDetailsDto that validates the DTO against an Invoice entity and a collection of related InvoiceLineItem entities. The validation should check that the DTO's Id, Number, and TotalAmount match the Invoice, and that the LineItemIds contain all Ids from the InvoiceLineItem collection. Place it in the Tests.Utils.Validation folder."

### Generated Output (With Skill)

```csharp
using FluentAssertions;
using MyProject.Adapters.HttpControllers.Invoices;
using MyProject.Core.Invoices;

namespace MyProject.Tests.Utils.Validation;

public static class InvoiceDetailsDtoValidation
{
    public static bool ValidateContent(
        this InvoiceDetailsDto actual,
        Invoice invoice,
        InvoiceLineItem invoiceLineItem)
    {
        return ValidateContent(actual, invoice, [invoiceLineItem]);
    }

    public static bool ValidateContent(
        this InvoiceDetailsDto actual,
        Invoice invoice,
        IEnumerable<InvoiceLineItem> invoiceLineItems)
    {
        actual.Id.Should().Be(invoice.Id);
        actual.Number.Should().Be(invoice.Number);
        actual.TotalAmount.Should().Be(invoice.TotalAmount);
        actual.LineItemIds.Should().Contain(invoiceLineItems.Select(x => x.Id));
        return true;
    }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 15/15 (100%)
- **Without-skill pass rate:** 8/15 (53%)
- **Guardrails uniquely enforced by the skill:** G1 (class naming pattern), G2 (method naming convention), G3 (namespace with project name), G6 (bool return type), G9 (entity/DTO using directives), G11 (method overloading for single vs. collection), G12 (method chaining delegation)
- **Guardrails violated despite the skill:** None
