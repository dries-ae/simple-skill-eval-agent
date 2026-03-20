## Detail: TP2 — `ValidateConflict method for ProblemDetailsValidation`

### Test Prompt

"Add a ValidateConflict method to ProblemDetailsValidation. It should validate that the ProblemDetails Type is 'Conflict', Title is 'Resource Conflict', and Status is 409. Provide an overload that also accepts an instance path parameter, and chain it to the base ValidateConflict method."

### Generated Output (With Skill)

```csharp
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;

namespace TodoApi.Tests.Utils.Validation;

public static class ProblemDetailsValidation
{
    // Basic BadRequest validation with detail message
    public static bool ValidateBadRequest(this ProblemDetails actual, string detail)
    {
        actual.Should().NotBeNull();
        actual.Type.Should().Be("BadRequest");
        actual.Title.Should().Be("Bad Request Information");
        actual.Detail.Should().Be(detail);
        return true;
    }

    // BadRequest validation with instance path
    public static bool ValidateBadRequest(this ProblemDetails actual, string detail, string instance)
    {
        actual.Instance.Should().Be(instance);
        return actual.ValidateBadRequest(detail);
    }

    // UnprocessableEntity validation
    public static bool ValidateUnprocessableEntity(this ProblemDetails actual, string detail)
    {
        actual.Should().NotBeNull();
        actual.Type.Should().Be("UnprocessableEntity");
        actual.Title.Should().Be("Operation could not be completed successfully");
        actual.Detail.Should().Be(detail);
        return true;
    }

    // Forbidden validation
    public static bool ValidateForbidden(this ProblemDetails actual, string detail, string instance)
    {
        actual.Type.Should().Be("Forbidden");
        actual.Title.Should().Be("User Action Not Allowed");
        actual.Status.Should().Be(403);
        actual.Detail.Should().Be(detail);
        actual.Instance.Should().Be(instance);
        return true;
    }

    // NotFound validation
    public static bool ValidateNotFound(this ProblemDetails actual, string detail, string instance)
    {
        actual.Type.Should().Be("NotFound");
        actual.Title.Should().Be("Not Found");
        actual.Status.Should().Be(404);
        actual.Detail.Should().Be(detail);
        actual.Instance.Should().Be(instance);
        return true;
    }

    // Conflict validation with detail message
    public static bool ValidateConflict(this ProblemDetails actual, string detail)
    {
        actual.Should().NotBeNull();
        actual.Type.Should().Be("Conflict");
        actual.Title.Should().Be("Resource Conflict");
        actual.Status.Should().Be(409);
        actual.Detail.Should().Be(detail);
        return true;
    }

    // Conflict validation with instance path
    public static bool ValidateConflict(this ProblemDetails actual, string detail, string instance)
    {
        actual.Instance.Should().Be(instance);
        return actual.ValidateConflict(detail);
    }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 16/16 (100%)
- **Without-skill pass rate:** 9/16 (56%)
- **Guardrails uniquely enforced by the skill:** G4 (namespace pattern), G5 (bool return type), G10 (chaining order), G11 (NotBeNull check), G12 (detail parameter), G13 (parameter naming `actual`), G14 (Detail property validation)
- **Guardrails violated despite the skill:** None
