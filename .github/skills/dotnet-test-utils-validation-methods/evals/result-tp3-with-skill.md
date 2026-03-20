# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a validation extension for an InvoiceDetailsDto that validates the DTO against an Invoice entity and a collection of related InvoiceLineItem entities. The validation should check that the DTO's Id, Number, and TotalAmount match the Invoice, and that the LineItemIds contain all Ids from the InvoiceLineItem collection. Place it in the Tests.Utils.Validation folder."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 20, 2026

## Generated Output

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
