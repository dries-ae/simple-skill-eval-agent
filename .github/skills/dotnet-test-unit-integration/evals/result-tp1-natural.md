# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm building a healthcare API with a Patient entity that has properties like FirstName (string), LastName (string), DateOfBirth (DateTime), Email (string), and InsuranceNumber (string). The Patient resource lives at /api/patients/ and supports POST to create a new patient. The endpoint requires Admin role authorization and calls an external validation service to verify the insurance number. Set up the full unit integration test class covering the create operation, including all edge cases and security checks."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-unit-integration`
- **Skill applied:** `dotnet-test-unit-integration`
- **Generated at:** 2026-03-24

## Skill Selection Reasoning

The prompt explicitly asks to "Set up the full unit integration test class" for a .NET API endpoint. This directly matches the **dotnet-test-unit-integration** skill, which is described as "Guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports." The terminology ("unit integration test class"), the architecture (ports and adapters with external service), and the request (covering edge cases and security checks) all align perfectly with this skill. No other skill comes close — the test utility skills (builders, fakes, validation methods) are supporting utilities, not the primary test class skill. The handler and controller skills are about production code, not tests.

## Generated Output

```csharp
using System.Net;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using NSubstitute.ReturnsExtensions;
using Xunit.Abstractions;
using HealthcareApi.Core.Patients;
using HealthcareApi.Tests.Utils;
using HealthcareApi.Tests.Utils.TestData.Builders;
using HealthcareApi.Tests.Utils.Validation;

namespace HealthcareApi.Tests.Unit.Integration.Patients;

[Collection(ApiCollectionFixture.Identifier)]
public class Patient_Create
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;

    public Patient_Create(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;

        _fixture.FakePatientRepository.Initialise();
        _fixture.FakeInsuranceValidationService.Initialise();

        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/patients/");
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.Admin.ToString());
    }

    [Fact]
    public async Task Post_Patient_CreatesPatient()
    {
        // Arrange
        var request = PatientCreateDtoBuilder.Random.Build();

        _fixture.FakeInsuranceValidationService.Substitute
            .ValidateInsuranceNumber(Arg.Any<string>())
            .Returns(true);

        // Act
        var response = await _requestHelper.PostAsync<Patient>(request, HttpStatusCode.OK);

        // Assert
        var createdPatient = _fixture.FakePatientRepository.Get(response.Id);

        await _fixture.FakeInsuranceValidationService.Substitute
            .Received(1).ValidateInsuranceNumber(request.InsuranceNumber);
        _fixture.FakePatientRepository.Substitute
            .Received(1).Create(Arg.Is<Patient>(x => x.ValidateContent(request)));

        response.Should().BeEquivalentTo(createdPatient);
    }

    [Fact]
    public async Task Post_Patient_WithoutRequiredProperties_ReturnsBadRequest()
    {
        // Arrange
        var request = new { };

        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);

        // Assert
        _fixture.FakePatientRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Patient>());

        response.ValidateContains("FirstName", "The FirstName field is required.");
        response.ValidateContains("LastName", "The LastName field is required.");
        response.ValidateContains("DateOfBirth", "The DateOfBirth field is required.");
        response.ValidateContains("Email", "The Email field is required.");
        response.ValidateContains("InsuranceNumber", "The InsuranceNumber field is required.");
    }

    [Fact]
    public async Task Post_Patient_WithInvalidEmail_ReturnsBadRequest()
    {
        // Arrange
        var request = PatientCreateDtoBuilder.Random
            .With(x => x.Email = "not-a-valid-email")
            .Build();

        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);

        // Assert
        _fixture.FakePatientRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Patient>());

        response.ValidateContains("Email", "The Email field is not a valid e-mail address.");
    }

    [Fact]
    public async Task Post_Patient_WithInvalidInsuranceNumber_ReturnsBadRequest()
    {
        // Arrange
        var request = PatientCreateDtoBuilder.Random.Build();

        _fixture.FakeInsuranceValidationService.Substitute
            .ValidateInsuranceNumber(Arg.Any<string>())
            .Returns(false);

        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);

        // Assert
        await _fixture.FakeInsuranceValidationService.Substitute
            .Received(1).ValidateInsuranceNumber(request.InsuranceNumber);
        _fixture.FakePatientRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Patient>());

        response.ValidateBadRequest($"Invalid data - {request.InsuranceNumber}");
    }

    [Fact]
    public async Task Post_Patient_RepositoryError_ReturnsInternalServerError()
    {
        // Arrange
        var request = PatientCreateDtoBuilder.Random.Build();

        _fixture.FakeInsuranceValidationService.Substitute
            .ValidateInsuranceNumber(Arg.Any<string>())
            .Returns(true);

        _fixture.FakePatientRepository.Substitute
            .Create(Arg.Any<Patient>())
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task Post_Patient_InsuranceValidationServiceError_ReturnsInternalServerError()
    {
        // Arrange
        var request = PatientCreateDtoBuilder.Random.Build();

        _fixture.FakeInsuranceValidationService.Substitute
            .ValidateInsuranceNumber(Arg.Any<string>())
            .Throws(new Exception("External service unavailable"));

        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.InternalServerError);

        // Assert
        _fixture.FakePatientRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Patient>());
    }

    [Fact]
    public async Task Post_Patient_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        var request = PatientCreateDtoBuilder.Random.Build();

        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.Unauthorized);

        // Assert
        _fixture.FakePatientRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Patient>());
    }

    [Fact]
    public async Task Post_Patient_AsUser_ReturnsForbidden()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.User.ToString());
        var request = PatientCreateDtoBuilder.Random.Build();

        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.Forbidden);

        // Assert
        _fixture.FakePatientRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Patient>());
    }
}
```
