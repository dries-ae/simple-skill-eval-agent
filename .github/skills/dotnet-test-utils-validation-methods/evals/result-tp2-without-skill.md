# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I set up validation methods for ProblemDetails error responses in my HealthCareApi test project? I want methods to validate BadRequest, NotFound, and Forbidden responses, and some of those should accept an optional instance path parameter alongside the detail message."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

Here's how you can set up reusable validation methods for `ProblemDetails` error responses in your HealthCareApi test project.

### ProblemDetailsValidationExtensions.cs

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

### Usage Example

```csharp
using HealthCareApi.Tests.Validation;

public class PatientControllerTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public PatientControllerTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task GetPatient_WithInvalidId_ReturnsBadRequest()
    {
        // Act
        var response = await _client.GetAsync("/api/patients/invalid-id");

        // Assert
        await response.ShouldHaveBadRequestProblemDetails(
            "The patient ID format is invalid.");
    }

    [Fact]
    public async Task GetPatient_WhenNotFound_ReturnsNotFound()
    {
        // Act
        var response = await _client.GetAsync("/api/patients/999");

        // Assert
        await response.ShouldHaveNotFoundProblemDetails(
            "Patient with ID 999 was not found.",
            expectedInstance: "/api/patients/999");
    }

    [Fact]
    public async Task DeletePatient_WhenForbidden_ReturnsForbidden()
    {
        // Act
        var response = await _client.DeleteAsync("/api/patients/1");

        // Assert
        await response.ShouldHaveForbiddenProblemDetails(
            "You do not have permission to delete this patient.");
    }
}
```

### Required NuGet Packages

- `FluentAssertions`
- `Microsoft.AspNetCore.Mvc.Testing`
- `Microsoft.AspNetCore.Mvc` (for the `ProblemDetails` type)

Each validation method is an async extension method on `HttpResponseMessage` that:

1. Asserts the HTTP status code matches the expected error type.
2. Deserializes the response body as `ProblemDetails`.
3. Validates `Status`, `Title`, and `Detail` fields.
4. Optionally validates the `Instance` field when a value is provided via the `expectedInstance` parameter.
