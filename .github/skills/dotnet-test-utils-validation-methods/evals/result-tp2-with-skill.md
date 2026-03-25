# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on error handling tests for our healthcare API and I need reusable assertion helpers for ProblemDetails responses. We need to validate BadRequest, NotFound, and Forbidden error responses with their detail messages and instance paths. Some overloads should accept just the detail string, others should also take the instance."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;

namespace HealthcareApi.Tests.Utils.Validation;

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

### Usage Examples

```csharp
// In a test method
var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();

// Validate BadRequest with detail only
problemDetails.ValidateBadRequest("Patient ID is required");

// Validate BadRequest with detail and instance path
problemDetails.ValidateBadRequest("Invalid date of birth format", "/api/patients/123");

// Validate NotFound with detail only
problemDetails.ValidateNotFound("Patient not found");

// Validate NotFound with detail and instance path
problemDetails.ValidateNotFound("Appointment not found", "/api/appointments/456");

// Validate Forbidden with detail only
problemDetails.ValidateForbidden("User is not authorized to access this patient record");

// Validate Forbidden with detail and instance path
problemDetails.ValidateForbidden("User not authorized to modify records", "/api/patients/789/records");
```
