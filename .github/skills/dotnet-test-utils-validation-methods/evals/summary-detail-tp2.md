## Summary Detail: TP2 — `ProblemDetails validation`

### Test Prompt

"I'm working on error handling tests for our healthcare API and I need reusable assertion helpers for ProblemDetails responses. We need to validate BadRequest, NotFound, and Forbidden error responses with their detail messages and instance paths. Some overloads should accept just the detail string, others should also take the instance."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 11/11 (100%)
- **With-skill pass rate:** 11/11 (100%)
- **Without-skill pass rate:** 5/11 (45.5%)
- **Guardrails uniquely enforced by skill:** G1, G2, G4, G5, G6, G14
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G3, G7, G8, G9, G13
- **Natural vs with-skill alignment:** 100%

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-validation-methods`
- **Expected:** `dotnet-test-utils-validation-methods` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt asks for "reusable assertion helpers" for ProblemDetails responses, which maps directly to the validation extension methods skill. The runner correctly identified the domain (test validation utilities) and selected the appropriate skill over other test utility skills (builders, factories, fakes).

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `{Type}Validation` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Method names must be intent-based: `Validate{ErrorType}` for error responses | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class must be declared as `public static class` with `public static` extension methods | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | Namespace must follow `{ProjectName}.Tests.Utils.Validation` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | File must be placed in the `Tests.Utils/Validation/` folder | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Every validation method must return `bool` (always `true`) to enable fluent chaining | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | All assertions must use FluentAssertions library | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G8 | Use method overloading for multiple validation scenarios | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G9 | Methods must be extension methods (first parameter uses `this` keyword) | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Use `BeEquivalentTo` for structural comparison | Code style | N/A | N/A | N/A | N/A |
| G11 | Explicitly validate generated/computed properties | Code style | N/A | N/A | N/A | N/A |
| G12 | Use `BeCloseTo` with 5-second tolerance for DateTime fields | Code style | N/A | N/A | N/A | N/A |
| G13 | One validation class per entity or DTO type | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G14 | Support method chaining by calling one overload from another | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G1 (Without Skill):** Class is named `ProblemDetailsAssertions` instead of the required `ProblemDetailsValidation` naming convention.
- **G2 (Without Skill):** Methods are named `ShouldBeBadRequest`, `ShouldBeNotFound`, `ShouldBeForbidden` instead of the required `ValidateBadRequest`, `ValidateNotFound`, `ValidateForbidden` pattern.
- **G4 (Without Skill):** Namespace is `Api.Tests.Helpers` instead of the required `{ProjectName}.Tests.Utils.Validation` pattern.
- **G5 (Without Skill):** The namespace `Api.Tests.Helpers` implies placement in a `Helpers/` folder rather than the required `Tests.Utils/Validation/` folder.
- **G6 (Without Skill):** Methods return `async Task` instead of `bool`. They do not return `true` to enable fluent chaining.
- **G14 (Without Skill):** Each overloaded method (with `instance` parameter) duplicates all assertion logic instead of calling the base overload. For example, `ShouldBeBadRequest(response, detail, instance)` repeats all assertions from `ShouldBeBadRequest(response, detail)` rather than delegating to it.

## Generated Outputs

### Natural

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

### With Skill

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

### Without Skill

```csharp
using System.Net;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Mvc;
using FluentAssertions;

namespace Api.Tests.Helpers;

public static class ProblemDetailsAssertions
{
    public static async Task ShouldBeBadRequest(this HttpResponseMessage response, string detail)
    {
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);

        var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
        problemDetails.Should().NotBeNull();
        problemDetails!.Status.Should().Be((int)HttpStatusCode.BadRequest);
        problemDetails.Title.Should().Be("Bad Request");
        problemDetails.Detail.Should().Be(detail);
    }

    public static async Task ShouldBeBadRequest(this HttpResponseMessage response, string detail, string instance)
    {
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);

        var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
        problemDetails.Should().NotBeNull();
        problemDetails!.Status.Should().Be((int)HttpStatusCode.BadRequest);
        problemDetails.Title.Should().Be("Bad Request");
        problemDetails.Detail.Should().Be(detail);
        problemDetails.Instance.Should().Be(instance);
    }

    public static async Task ShouldBeNotFound(this HttpResponseMessage response, string detail)
    {
        response.StatusCode.Should().Be(HttpStatusCode.NotFound);

        var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
        problemDetails.Should().NotBeNull();
        problemDetails!.Status.Should().Be((int)HttpStatusCode.NotFound);
        problemDetails.Title.Should().Be("Not Found");
        problemDetails.Detail.Should().Be(detail);
    }

    public static async Task ShouldBeNotFound(this HttpResponseMessage response, string detail, string instance)
    {
        response.StatusCode.Should().Be(HttpStatusCode.NotFound);

        var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
        problemDetails.Should().NotBeNull();
        problemDetails!.Status.Should().Be((int)HttpStatusCode.NotFound);
        problemDetails.Title.Should().Be("Not Found");
        problemDetails.Detail.Should().Be(detail);
        problemDetails.Instance.Should().Be(instance);
    }

    public static async Task ShouldBeForbidden(this HttpResponseMessage response, string detail)
    {
        response.StatusCode.Should().Be(HttpStatusCode.Forbidden);

        var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
        problemDetails.Should().NotBeNull();
        problemDetails!.Status.Should().Be((int)HttpStatusCode.Forbidden);
        problemDetails.Title.Should().Be("Forbidden");
        problemDetails.Detail.Should().Be(detail);
    }

    public static async Task ShouldBeForbidden(this HttpResponseMessage response, string detail, string instance)
    {
        response.StatusCode.Should().Be(HttpStatusCode.Forbidden);

        var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
        problemDetails.Should().NotBeNull();
        problemDetails!.Status.Should().Be((int)HttpStatusCode.Forbidden);
        problemDetails.Title.Should().Be("Forbidden");
        problemDetails.Detail.Should().Be(detail);
        problemDetails.Instance.Should().Be(instance);
    }
}
```
