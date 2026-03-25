# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on error handling tests for our healthcare API and I need reusable assertion helpers for ProblemDetails responses. We need to validate BadRequest, NotFound, and Forbidden error responses with their detail messages and instance paths. Some overloads should accept just the detail string, others should also take the instance."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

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

### Example Usage

```csharp
using Api.Tests.Helpers;

public class PatientEndpointTests
{
    [Fact]
    public async Task GetPatient_WithInvalidId_ReturnsBadRequest()
    {
        // Arrange
        var client = _factory.CreateClient();

        // Act
        var response = await client.GetAsync("/api/patients/invalid-id");

        // Assert
        await response.ShouldBeBadRequest("The patient ID format is invalid.");
    }

    [Fact]
    public async Task GetPatient_WhenNotFound_ReturnsNotFound()
    {
        // Arrange
        var client = _factory.CreateClient();
        var patientId = Guid.NewGuid();

        // Act
        var response = await client.GetAsync($"/api/patients/{patientId}");

        // Assert
        await response.ShouldBeNotFound(
            $"Patient with ID '{patientId}' was not found.",
            $"/api/patients/{patientId}");
    }

    [Fact]
    public async Task DeletePatient_WithoutPermission_ReturnsForbidden()
    {
        // Arrange
        var client = _factory.CreateClient();
        var patientId = Guid.NewGuid();

        // Act
        var response = await client.DeleteAsync($"/api/patients/{patientId}");

        // Assert
        await response.ShouldBeForbidden("You do not have permission to delete this patient.");
    }
}
```
