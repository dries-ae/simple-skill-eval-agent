# Test Prompt Result

## Metadata
- **Test Prompt:** "Create the unit integration tests for the POST /api/appointments/ endpoint. The Appointment entity has properties Id (Guid), PatientId (Guid), DoctorId (Guid), ScheduledAt (DateTime), Duration (TimeSpan), and Notes (string, optional). The endpoint requires the User role. The handler calls IAppointmentRepository.Create and ISchedulingService.CheckAvailability before persisting. The project is called ClinicApi."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-unit-integration`
- **Skill applied:** `dotnet-test-unit-integration`
- **Generated at:** March 26, 2026

## Skill Selection Reasoning

The prompt explicitly asks to "Create the unit integration tests" for a POST endpoint in a .NET API. This directly matches the `dotnet-test-unit-integration` skill, which is described as "Guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports." The terminology ("unit integration tests"), the architecture (ports and adapters with repository and service interfaces), and the technology (.NET API) all align perfectly. No other skill is a closer match — the other testing skills cover utilities (builders, fakes, validation methods) or integration tests against real infrastructure, not the in-memory unit integration test class itself.

## Generated Output

### File: `ClinicApi.Tests.Unit.Integration/Appointments/Appointment_Create.cs`

```csharp
using System.Net;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using NSubstitute.ReturnsExtensions;
using Xunit.Abstractions;
using ClinicApi.Core.Appointments;
using ClinicApi.Tests.Utils;
using ClinicApi.Tests.Utils.TestData.Builders;
using ClinicApi.Tests.Utils.Validation;

namespace ClinicApi.Tests.Unit.Integration.Appointments;

[Collection(ApiCollectionFixture.Identifier)]
public class Appointment_Create
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;

    public Appointment_Create(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;

        _fixture.FakeAppointmentRepository.Initialise();
        _fixture.FakeSchedulingService.Initialise();

        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/appointments/");
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.User.ToString());
    }

    [Fact]
    public async Task Post_Appointment_CreatesAppointment()
    {
        // Arrange
        var request = AppointmentCreateDtoBuilder.Random.Build();

        _fixture.FakeSchedulingService.Substitute
            .CheckAvailability(Arg.Any<Guid>(), Arg.Any<DateTime>(), Arg.Any<TimeSpan>())
            .Returns(true);

        // Act
        var response = await _requestHelper.PostAsync<Appointment>(request, HttpStatusCode.OK);

        // Assert
        var createdAppointment = _fixture.FakeAppointmentRepository.Get(response.Id);

        await _fixture.FakeSchedulingService.Substitute
            .Received(1).CheckAvailability(request.DoctorId, request.ScheduledAt, request.Duration);
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).Create(Arg.Is<Appointment>(x => x.ValidateContent(request)));

        response.Should().BeEquivalentTo(createdAppointment);
    }

    [Fact]
    public async Task Post_Appointment_WithoutOptionalNotes_CreatesAppointment()
    {
        // Arrange
        var request = AppointmentCreateDtoBuilder.Random
            .With(x => x.Notes = null)
            .Build();

        _fixture.FakeSchedulingService.Substitute
            .CheckAvailability(Arg.Any<Guid>(), Arg.Any<DateTime>(), Arg.Any<TimeSpan>())
            .Returns(true);

        // Act
        var response = await _requestHelper.PostAsync<Appointment>(request, HttpStatusCode.OK);

        // Assert
        var createdAppointment = _fixture.FakeAppointmentRepository.Get(response.Id);

        await _fixture.FakeSchedulingService.Substitute
            .Received(1).CheckAvailability(request.DoctorId, request.ScheduledAt, request.Duration);
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).Create(Arg.Is<Appointment>(x => x.ValidateContent(request)));

        response.Should().BeEquivalentTo(createdAppointment);
    }

    [Fact]
    public async Task Post_Appointment_WithoutRequiredProperties_ReturnsBadRequest()
    {
        // Arrange
        var request = new {};

        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Appointment>());

        response.ValidateContains("PatientId", "The PatientId field is required.");
        response.ValidateContains("DoctorId", "The DoctorId field is required.");
        response.ValidateContains("ScheduledAt", "The ScheduledAt field is required.");
        response.ValidateContains("Duration", "The Duration field is required.");
    }

    [Fact]
    public async Task Post_Appointment_WhenDoctorNotAvailable_ReturnsBadRequest()
    {
        // Arrange
        var request = AppointmentCreateDtoBuilder.Random.Build();

        _fixture.FakeSchedulingService.Substitute
            .CheckAvailability(Arg.Any<Guid>(), Arg.Any<DateTime>(), Arg.Any<TimeSpan>())
            .Returns(false);

        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);

        // Assert
        await _fixture.FakeSchedulingService.Substitute
            .Received(1).CheckAvailability(request.DoctorId, request.ScheduledAt, request.Duration);
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Appointment>());

        response.ValidateBadRequest($"Doctor {request.DoctorId} is not available at the requested time");
    }

    [Fact]
    public async Task Post_Appointment_RepositoryError_ReturnsInternalServerError()
    {
        // Arrange
        var request = AppointmentCreateDtoBuilder.Random.Build();

        _fixture.FakeSchedulingService.Substitute
            .CheckAvailability(Arg.Any<Guid>(), Arg.Any<DateTime>(), Arg.Any<TimeSpan>())
            .Returns(true);

        _fixture.FakeAppointmentRepository.Substitute
            .Create(Arg.Any<Appointment>())
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task Post_Appointment_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        var request = AppointmentCreateDtoBuilder.Random.Build();

        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.Unauthorized);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Appointment>());
    }
}
```
