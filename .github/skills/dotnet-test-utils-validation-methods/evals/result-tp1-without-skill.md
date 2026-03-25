# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a validation extension method class for our `Invoice` entity. It should validate an Invoice against another Invoice, against an InvoiceCreateDto (checking that Id is generated and CreationDate is recent), and against an InvoicePatchDto. We're using FluentAssertions in the project and the test utils namespace is BillingApi.Tests.Utils.Validation."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** 2026-03-24

## Generated Output

```csharp
using FluentAssertions;

namespace BillingApi.Tests.Utils.Validation;

public static class InvoiceValidationExtensions
{
    /// <summary>
    /// Validates that the actual Invoice matches the expected Invoice.
    /// </summary>
    public static void ShouldMatchInvoice(this Invoice actual, Invoice expected)
    {
        actual.Should().NotBeNull();
        expected.Should().NotBeNull();

        actual.Id.Should().Be(expected.Id);
        actual.InvoiceNumber.Should().Be(expected.InvoiceNumber);
        actual.CustomerId.Should().Be(expected.CustomerId);
        actual.Amount.Should().Be(expected.Amount);
        actual.Currency.Should().Be(expected.Currency);
        actual.Description.Should().Be(expected.Description);
        actual.CreationDate.Should().Be(expected.CreationDate);
        actual.DueDate.Should().Be(expected.DueDate);
        actual.Status.Should().Be(expected.Status);
    }

    /// <summary>
    /// Validates that the actual Invoice was correctly created from the given InvoiceCreateDto.
    /// Checks that the Id was generated (not empty) and that CreationDate is recent.
    /// </summary>
    public static void ShouldMatchInvoiceCreateDto(this Invoice actual, InvoiceCreateDto expected)
    {
        actual.Should().NotBeNull();
        expected.Should().NotBeNull();

        actual.Id.Should().NotBeEmpty("because the Id should be generated upon creation");
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5),
            "because the CreationDate should be set to approximately now upon creation");

        actual.InvoiceNumber.Should().Be(expected.InvoiceNumber);
        actual.CustomerId.Should().Be(expected.CustomerId);
        actual.Amount.Should().Be(expected.Amount);
        actual.Currency.Should().Be(expected.Currency);
        actual.Description.Should().Be(expected.Description);
        actual.DueDate.Should().Be(expected.DueDate);
    }

    /// <summary>
    /// Validates that the actual Invoice was correctly patched using the given InvoicePatchDto.
    /// Only non-null properties on the patch DTO are validated.
    /// </summary>
    public static void ShouldMatchInvoicePatchDto(this Invoice actual, InvoicePatchDto expected)
    {
        actual.Should().NotBeNull();
        expected.Should().NotBeNull();

        if (expected.InvoiceNumber is not null)
            actual.InvoiceNumber.Should().Be(expected.InvoiceNumber);

        if (expected.CustomerId is not null)
            actual.CustomerId.Should().Be(expected.CustomerId);

        if (expected.Amount is not null)
            actual.Amount.Should().Be(expected.Amount.Value);

        if (expected.Currency is not null)
            actual.Currency.Should().Be(expected.Currency);

        if (expected.Description is not null)
            actual.Description.Should().Be(expected.Description);

        if (expected.DueDate is not null)
            actual.DueDate.Should().Be(expected.DueDate.Value);

        if (expected.Status is not null)
            actual.Status.Should().Be(expected.Status.Value);
    }
}
```
