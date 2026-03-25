# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a validation extension method class for our `Invoice` entity. It should validate an Invoice against another Invoice, against an InvoiceCreateDto (checking that Id is generated and CreationDate is recent), and against an InvoicePatchDto. We're using FluentAssertions in the project and the test utils namespace is BillingApi.Tests.Utils.Validation."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-validation-methods`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks to "create a validation extension method class" for a domain entity (`Invoice`), validating it against other entities and DTOs using FluentAssertions, in a test utils validation namespace. This maps directly to the **dotnet-test-utils-validation-methods** skill, whose description states it "enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects" providing "user-friendly, reusable assertions for validating test results." No other skill is a plausible match — the handler, controller, test runner, builder, factory, and fake skills all cover different concerns.

## Generated Output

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
