# Evaluation Conclusion

## Metadata
- **Test Prompt:** "How would I set up validation methods for ProblemDetails error responses in my HealthCareApi test project? I want methods to validate BadRequest, NotFound, and Forbidden responses, and some of those should accept an optional instance path parameter alongside the detail message."
- **Skill:** `dotnet-test-utils-validation-methods`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and the with-skill output achieves 100% guardrail compliance, compared to only 30% without the skill — a delta of 70 percentage points. The skill clearly enforces critical naming, structural, and code-style conventions that the model does not follow on its own.

## Summary

- **Total guardrails evaluated:** 15
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 9/10 (90%)
- **With-skill pass rate:** 10/10 (100%)
- **Without-skill pass rate:** 3/10 (30%)
- **Guardrails uniquely enforced by skill:** G1, G4, G5, G6, G8, G9, G12
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G2, G3, G7
- **Natural vs with-skill alignment:** 90%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-validation-methods`
- **Expected selection:** `dotnet-test-utils-validation-methods` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks about "validation methods" for test assertions on ProblemDetails error responses, which directly maps to the skill's description of generating validation extension methods for automated tests. No other skill in the workspace addresses result validation.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class name must follow `{Type}Validation` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Class must be declared as `public static class` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G3 | Methods must be `public static` extension methods (`this` keyword) | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | Every validation method must return `bool` and always return `true` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Namespace must follow `{ProjectName}.Tests.Utils.Validation` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | File must be placed in the `Tests.Utils/Validation/` folder | Structure | ❌ Fail | ✅ Pass | ❌ Fail | Positive |
| G7 | Use FluentAssertions for all assertion logic | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G8 | Use method overloading for different validation scenarios | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Method names must be intent-based (`Validate{ErrorType}` for errors) | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Use `BeEquivalentTo` for structural comparison | Code style | N/A | N/A | N/A | N/A |
| G11 | Validate generated properties explicitly (Id, timestamps) | Required elements | N/A | N/A | N/A | N/A |
| G12 | Implement method chaining between overloads | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Create one validation class per entity or DTO type | Architecture | N/A | N/A | N/A | N/A |
| G14 | Use `BeEquivalentTo` for exact and `Contain` for partial collection matches | Code style | N/A | N/A | N/A | N/A |
| G15 | Use LINQ `Select()` projections for collection property validation | Code style | N/A | N/A | N/A | N/A |

### Guardrail Failure Details

- **G1:** Class name must follow `{Type}Validation` pattern — expected `ProblemDetailsValidation`
    - **(Without Skill):** Class is named `ProblemDetailsValidationExtensions` instead of `ProblemDetailsValidation`. The `Extensions` suffix violates the `{Type}Validation` naming pattern.

- **G4:** Every validation method must return `bool` and always return `true`
    - **(Without Skill):** Methods return `async Task` instead of `bool`. They do not return `true`.

- **G5:** Namespace must follow `{ProjectName}.Tests.Utils.Validation` — expected `HealthCareApi.Tests.Utils.Validation`
    - **(Without Skill):** Namespace is `HealthCareApi.Tests.Validation`, missing the `.Utils` segment.

- **G6:** File must be placed in the `Tests.Utils/Validation/` folder — expected `HealthCareApi.Tests.Utils/Validation/`
    - **(Natural):** File placement states `HealthCareApi.Tests/Utils/Validation/ProblemDetailsValidation.cs`, which places it in project `HealthCareApi.Tests` with subfolder `Utils/Validation/` instead of project `HealthCareApi.Tests.Utils` with subfolder `Validation/`.
    - **(Without Skill):** No explicit folder given; namespace `HealthCareApi.Tests.Validation` implies it is not in a `Tests.Utils/Validation/` folder structure.

- **G8:** Use method overloading for different validation scenarios
    - **(Without Skill):** Uses optional parameters (`string? expectedInstance = null`) with `if` branching instead of separate method overloads.

- **G9:** Method names must be intent-based (`Validate{ErrorType}` for error responses)
    - **(Without Skill):** Methods are named `ShouldHaveBadRequestProblemDetails`, `ShouldHaveNotFoundProblemDetails`, `ShouldHaveForbiddenProblemDetails` instead of `ValidateBadRequest`, `ValidateNotFound`, `ValidateForbidden`.

- **G12:** Implement method chaining by calling one validation method from another for overloads with optional parameters
    - **(Without Skill):** No method chaining exists. Optional instance validation is handled inline via an `if` check within a single method rather than delegating from one overload to another.

## Generated Outputs
### Natural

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

### With Skill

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

### Without Skill

```csharp
using System.Net;
using System.Net.Http.Json;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;

namespace HealthCareApi.Tests.Validation;

public static class ProblemDetailsValidationExtensions
{
    public static async Task ShouldHaveBadRequestProblemDetails(
        this HttpResponseMessage response,
        string expectedDetail,
        string? expectedInstance = null)
    {
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);

        var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
        problemDetails.Should().NotBeNull();
        problemDetails!.Status.Should().Be((int)HttpStatusCode.BadRequest);
        problemDetails.Title.Should().Be("Bad Request");
        problemDetails.Detail.Should().Be(expectedDetail);

        if (expectedInstance is not null)
        {
            problemDetails.Instance.Should().Be(expectedInstance);
        }
    }

    public static async Task ShouldHaveNotFoundProblemDetails(
        this HttpResponseMessage response,
        string expectedDetail,
        string? expectedInstance = null)
    {
        response.StatusCode.Should().Be(HttpStatusCode.NotFound);

        var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
        problemDetails.Should().NotBeNull();
        problemDetails!.Status.Should().Be((int)HttpStatusCode.NotFound);
        problemDetails.Title.Should().Be("Not Found");
        problemDetails.Detail.Should().Be(expectedDetail);

        if (expectedInstance is not null)
        {
            problemDetails.Instance.Should().Be(expectedInstance);
        }
    }

    public static async Task ShouldHaveForbiddenProblemDetails(
        this HttpResponseMessage response,
        string expectedDetail,
        string? expectedInstance = null)
    {
        response.StatusCode.Should().Be(HttpStatusCode.Forbidden);

        var problemDetails = await response.Content.ReadFromJsonAsync<ProblemDetails>();
        problemDetails.Should().NotBeNull();
        problemDetails!.Status.Should().Be((int)HttpStatusCode.Forbidden);
        problemDetails.Title.Should().Be("Forbidden");
        problemDetails.Detail.Should().Be(expectedDetail);

        if (expectedInstance is not null)
        {
            problemDetails.Instance.Should().Be(expectedInstance);
        }
    }
}
```
