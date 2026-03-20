# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a validation extension class for a Customer entity that can validate a Customer against another Customer, a CustomerCreateDto, and a CustomerPatchDto. The Customer has an Id (Guid) and a CreatedAt (DateTime) that are generated server-side."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using FluentAssertions;
using MyProject.Adapters.HttpControllers.Customers;
using MyProject.Core.Customers;

namespace MyProject.Tests.Utils.Validation;

public static class CustomerValidation
{
    public static bool ValidateContent(this Customer actual, Customer expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    public static bool ValidateContent(this Customer actual, CustomerCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        actual.Id.Should().NotBeEmpty();
        actual.CreatedAt.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        return true;
    }

    public static bool ValidateContent(this Customer actual, CustomerPatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```
