## Detail: TP1 — `Customer entity validation with multiple DTO overloads`

### Test Prompt

"Create a validation extension class for a Customer entity that can validate a Customer against another Customer, a CustomerCreateDto, and a CustomerPatchDto. The Customer has an Id (Guid) and a CreatedAt (DateTime) that are generated server-side."

### Generated Output (With Skill)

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 12/12 (100%)
- **Without-skill pass rate:** 5/12 (42%)
- **Guardrails uniquely enforced by the skill:** G1 (class naming), G2 (method naming), G3 (namespace), G6 (bool return type), G7 (FluentAssertions import), G8 (domain using statements), G9 (BeEquivalentTo usage)
- **Guardrails violated despite the skill:** None
