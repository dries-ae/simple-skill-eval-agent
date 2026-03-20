# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a validation extension for an InvoiceDetailsDto that validates the DTO against an Invoice entity and a collection of related InvoiceLineItem entities. The validation should check that the DTO's Id, Number, and TotalAmount match the Invoice, and that the LineItemIds contain all Ids from the InvoiceLineItem collection. Place it in the Tests.Utils.Validation folder."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using FluentAssertions;

namespace Tests.Utils.Validation;

public static class InvoiceDetailsDtoValidationExtensions
{
    public static void Validate(
        this InvoiceDetailsDto dto,
        Invoice invoice,
        IEnumerable<InvoiceLineItem> lineItems)
    {
        dto.Should().NotBeNull();

        dto.Id.Should().Be(invoice.Id);
        dto.Number.Should().Be(invoice.Number);
        dto.TotalAmount.Should().Be(invoice.TotalAmount);

        var expectedLineItemIds = lineItems.Select(li => li.Id).ToList();
        dto.LineItemIds.Should().Contain(expectedLineItemIds);
    }
}
```
