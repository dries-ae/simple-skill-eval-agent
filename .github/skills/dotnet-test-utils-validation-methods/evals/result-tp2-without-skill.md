# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a ValidateConflict method to ProblemDetailsValidation. It should validate that the ProblemDetails Type is 'Conflict', Title is 'Resource Conflict', and Status is 409. Provide an overload that also accepts an instance path parameter, and chain it to the base ValidateConflict method."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;

namespace MyProject.Tests.Validation;

public static class ProblemDetailsValidation
{
    public static ProblemDetails ValidateConflict(this ProblemDetails problemDetails)
    {
        problemDetails.Type.Should().Be("Conflict");
        problemDetails.Title.Should().Be("Resource Conflict");
        problemDetails.Status.Should().Be(409);

        return problemDetails;
    }

    public static ProblemDetails ValidateConflict(this ProblemDetails problemDetails, string instance)
    {
        problemDetails.ValidateConflict();
        problemDetails.Instance.Should().Be(instance);

        return problemDetails;
    }
}
```
