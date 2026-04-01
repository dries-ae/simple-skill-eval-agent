# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up validation methods for ProblemDetails error responses in my HealthCareApi test project? I want methods to validate BadRequest, NotFound, and Forbidden responses, and some of those should accept an optional instance path parameter alongside the detail message."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 25, 2026

## Generated Output

Create a `ProblemDetailsValidation.cs` file in the `Tests.Utils/Validation/` folder of your test project:

```csharp
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;

namespace HealthCareApi.Tests.Utils.Validation;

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

    // Basic NotFound validation with detail message
    public static bool ValidateNotFound(this ProblemDetails actual, string detail)
    {
        actual.Should().NotBeNull();
        actual.Type.Should().Be("NotFound");
        actual.Title.Should().Be("Not Found");
        actual.Status.Should().Be(404);
        actual.Detail.Should().Be(detail);
        return true;
    }

    // NotFound validation with instance path
    public static bool ValidateNotFound(this ProblemDetails actual, string detail, string instance)
    {
        actual.Instance.Should().Be(instance);
        return actual.ValidateNotFound(detail);
    }

    // Basic Forbidden validation with detail message
    public static bool ValidateForbidden(this ProblemDetails actual, string detail)
    {
        actual.Should().NotBeNull();
        actual.Type.Should().Be("Forbidden");
        actual.Title.Should().Be("User Action Not Allowed");
        actual.Status.Should().Be(403);
        actual.Detail.Should().Be(detail);
        return true;
    }

    // Forbidden validation with instance path
    public static bool ValidateForbidden(this ProblemDetails actual, string detail, string instance)
    {
        actual.Instance.Should().Be(instance);
        return actual.ValidateForbidden(detail);
    }
}
```

### File Placement

```
HealthCareApi.Tests.Utils/
  Validation/
    ProblemDetailsValidation.cs
```

### Usage Examples

```csharp
using HealthCareApi.Tests.Utils.Validation;
using Microsoft.AspNetCore.Mvc;

// Validate a BadRequest response without an instance path
var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
problemDetails.ValidateBadRequest("Patient date of birth is required");

// Validate a BadRequest response with an instance path
problemDetails.ValidateBadRequest("Invalid insurance number format", "/api/patients/42");

// Validate a NotFound response without an instance path
problemDetails.ValidateNotFound("Patient not found");

// Validate a NotFound response with an instance path
problemDetails.ValidateNotFound("Patient not found", "/api/patients/999");

// Validate a Forbidden response without an instance path
problemDetails.ValidateForbidden("User is not authorized to access this patient record");

// Validate a Forbidden response with an instance path
problemDetails.ValidateForbidden("User is not authorized to discharge patient", "/api/patients/123/discharge");
```

### Key Patterns Applied

- **Naming Convention:** Class is named `ProblemDetailsValidation` following the `{Type}Validation` pattern.
- **Namespace:** Uses `HealthCareApi.Tests.Utils.Validation` namespace.
- **Static class with extension methods:** All methods are `public static` extensions on `ProblemDetails`.
- **Return type `bool` (always `true`):** Enables fluent chaining and consistent test syntax such as `Assert.True(problemDetails.ValidateBadRequest("..."))`.
- **Method overloading:** Each error type has a base overload accepting `string detail` and a second overload accepting `string detail, string instance` for the optional instance path.
- **Method chaining:** The overload with the instance path validates the `Instance` property first, then delegates to the base overload via `return actual.Validate...(detail)`.
- **FluentAssertions:** All assertions use FluentAssertions (`Should().Be(...)`, `Should().NotBeNull()`).
- **Consistent property validation:** Each method validates `Type`, `Title`, `Status` (where applicable), and `Detail` consistently.
