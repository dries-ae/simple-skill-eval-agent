## Summary Detail: TP1 — `Invoice validation`

### Test Prompt

"Create a validation extension method class for our `Invoice` entity. It should validate an Invoice against another Invoice, against an InvoiceCreateDto (checking that Id is generated and CreationDate is recent), and against an InvoicePatchDto. We're using FluentAssertions in the project and the test utils namespace is BillingApi.Tests.Utils.Validation."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 12/12 (100%)
- **With-skill pass rate:** 12/12 (100%)
- **Without-skill pass rate:** 7/12 (58.3%)
- **Guardrails uniquely enforced by skill:** G1, G2, G6, G8, G10
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G3, G4, G7, G9, G11, G12, G13
- **Natural vs with-skill alignment:** 100%

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-validation-methods`
- **Expected:** `dotnet-test-utils-validation-methods` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks to "create a validation extension method class" for a domain entity, validating against multiple DTOs using FluentAssertions in a test utils validation namespace. This maps directly and unambiguously to the `dotnet-test-utils-validation-methods` skill.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `{Type}Validation` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Method names must be intent-based (`ValidateContent`, etc.) | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class must be `public static class` with `public static` extension methods | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | Namespace must follow `{ProjectName}.Tests.Utils.Validation` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G5 | File must be placed in `Tests.Utils/Validation/` folder | Structure | N/A | N/A | N/A | N/A |
| G6 | Every validation method must return `bool` (always `true`) | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | All assertions must use FluentAssertions library | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G8 | Use method overloading (same method name, different parameter types) | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Methods must be extension methods (`this` keyword) | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Use `BeEquivalentTo` for structural comparison | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Explicitly validate generated/computed properties (`Id`, `CreationDate`) | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G12 | Use `BeCloseTo` with 5-second tolerance for DateTime fields | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G13 | One validation class per entity or DTO type | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G14 | Support method chaining by calling one overload from another | Code style | N/A | N/A | N/A | N/A |

### Guardrail Failure Details

- **G1 (Without Skill):** Class is named `InvoiceValidationExtensions` instead of the required `InvoiceValidation` pattern.
- **G2 (Without Skill):** Methods are named `ShouldMatchInvoice`, `ShouldMatchInvoiceCreateDto`, and `ShouldMatchInvoicePatchDto` instead of using the intent-based `ValidateContent` name with overloading.
- **G6 (Without Skill):** All methods return `void` instead of `bool` (with `return true`), preventing fluent chaining.
- **G8 (Without Skill):** Each validation scenario uses a distinct method name rather than overloading a single `ValidateContent` method with different parameter types.
- **G10 (Without Skill):** Uses individual property-level `.Should().Be()` assertions instead of `BeEquivalentTo` for structural comparison.

## Generated Outputs

### Natural

```csharp
using FluentAssertions;
using BillingApi.Core.Invoices;
using BillingApi.Adapters.HttpControllers.Invoices;

namespace BillingApi.Tests.Utils.Validation;

public static class InvoiceValidation
{
    public static bool ValidateContent(this Invoice actual, Invoice expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    public static bool ValidateContent(this Invoice actual, InvoiceCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        actual.Id.Should().NotBeEmpty();
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        return true;
    }

    public static bool ValidateContent(this Invoice actual, InvoicePatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

### With Skill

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

### Without Skill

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
