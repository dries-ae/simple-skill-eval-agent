# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on error handling tests for our healthcare API and I need reusable assertion helpers for ProblemDetails responses. We need to validate BadRequest, NotFound, and Forbidden error responses with their detail messages and instance paths. Some overloads should accept just the detail string, others should also take the instance."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-validation-methods`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks for "reusable assertion helpers" — validation extension methods — for `ProblemDetails` responses in a .NET API test suite. This maps directly to the `dotnet-test-utils-validation-methods` skill, whose description states it "enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects" for "user-friendly, reusable assertions for validating test results." The skill even includes a dedicated `ProblemDetailsValidation` example covering exactly BadRequest, NotFound, and Forbidden patterns with overloads for optional `instance` parameters.

Other skills considered:
- `dotnet-test-unit-integration`: Covers test structure and fixtures, not validation helper utilities specifically.
- `dotnet-test-utils-testdata-builders` / `dotnet-test-utils-testdata-factories`: These are about constructing test data, not validating results.
- `dotnet-test-utils-testdoubles-fakes`: About test doubles/mocks, not assertion helpers.
- `dotnet-dev-handler` / `dotnet-dev-http-controller`: About production code, not test utilities.

The `dotnet-test-utils-validation-methods` skill is the clear and unambiguous match.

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
