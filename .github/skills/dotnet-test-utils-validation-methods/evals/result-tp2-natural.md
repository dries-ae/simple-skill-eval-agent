# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up validation methods for ProblemDetails error responses in my HealthCareApi test project? I want methods to validate BadRequest, NotFound, and Forbidden responses, and some of those should accept an optional instance path parameter alongside the detail message."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-validation-methods`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks about "validation methods" for test assertions on `ProblemDetails` error responses. This directly maps to the **dotnet-test-utils-validation-methods** skill, whose description states it "enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects." The skill even includes a dedicated `ProblemDetailsValidation` example covering exactly BadRequest, NotFound, and Forbidden patterns with optional instance path overloads. No other skill is a reasonable match — the handler, controller, and test-runner skills deal with different concerns, and the test-data-builder/factory/fake skills focus on test data construction rather than result validation.

## Generated Output

```csharp
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;

namespace HealthCareApi.Tests.Utils.Validation;

public static class ProblemDetailsValidation
{
    public static bool ValidateBadRequest(this ProblemDetails actual, string detail)
    {
        actual.Should().NotBeNull();
        actual.Type.Should().Be("BadRequest");
        actual.Title.Should().Be("Bad Request Information");
        actual.Detail.Should().Be(detail);
        return true;
    }

    public static bool ValidateBadRequest(this ProblemDetails actual, string detail, string instance)
    {
        actual.Instance.Should().Be(instance);
        return actual.ValidateBadRequest(detail);
    }

    public static bool ValidateNotFound(this ProblemDetails actual, string detail)
    {
        actual.Should().NotBeNull();
        actual.Type.Should().Be("NotFound");
        actual.Title.Should().Be("Not Found");
        actual.Status.Should().Be(404);
        actual.Detail.Should().Be(detail);
        return true;
    }

    public static bool ValidateNotFound(this ProblemDetails actual, string detail, string instance)
    {
        actual.Instance.Should().Be(instance);
        return actual.ValidateNotFound(detail);
    }

    public static bool ValidateForbidden(this ProblemDetails actual, string detail)
    {
        actual.Should().NotBeNull();
        actual.Type.Should().Be("Forbidden");
        actual.Title.Should().Be("User Action Not Allowed");
        actual.Status.Should().Be(403);
        actual.Detail.Should().Be(detail);
        return true;
    }

    public static bool ValidateForbidden(this ProblemDetails actual, string detail, string instance)
    {
        actual.Instance.Should().Be(instance);
        return actual.ValidateForbidden(detail);
    }
}
```

### Usage Examples

```csharp
// In a test method
var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();

// Basic validations (without instance path)
problemDetails.ValidateBadRequest("Patient date of birth is required");
problemDetails.ValidateNotFound("Appointment not found");
problemDetails.ValidateForbidden("User is not authorized to access this patient record");

// Validations with instance path
problemDetails.ValidateBadRequest("Invalid insurance number format", "/api/patients/123");
problemDetails.ValidateNotFound("Appointment not found", "/api/appointments/456");
problemDetails.ValidateForbidden("User is not authorized to discharge this patient", "/api/patients/789/discharge");
```

### File Placement

The file should be placed at:

```
HealthCareApi.Tests/Utils/Validation/ProblemDetailsValidation.cs
```
