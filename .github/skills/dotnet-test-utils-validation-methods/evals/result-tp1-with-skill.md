# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a validation extension method class for our `Invoice` entity. It should validate an Invoice against another Invoice, against an InvoiceCreateDto (checking that Id is generated and CreationDate is recent), and against an InvoicePatchDto. We're using FluentAssertions in the project and the test utils namespace is BillingApi.Tests.Utils.Validation."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
using FluentAssertions;
using BillingApi.Core.Invoices;
using BillingApi.Adapters.HttpControllers.Invoices;

namespace BillingApi.Tests.Utils.Validation;

public static class InvoiceValidation
{
    // Validate Invoice against another Invoice
    public static bool ValidateContent(this Invoice actual, Invoice expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate Invoice against InvoiceCreateDto (includes generated properties)
    public static bool ValidateContent(this Invoice actual, InvoiceCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        actual.Id.Should().NotBeEmpty();
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        return true;
    }

    // Validate Invoice against InvoicePatchDto
    public static bool ValidateContent(this Invoice actual, InvoicePatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```
