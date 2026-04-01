# Test Prompt Result

## Metadata
- **Test Prompt:** "Create the unit integration tests for the POST /api/appointments/ endpoint. The Appointment entity has properties Id (Guid), PatientId (Guid), DoctorId (Guid), ScheduledAt (DateTime), Duration (TimeSpan), and Notes (string, optional). The endpoint requires the User role. The handler calls IAppointmentRepository.Create and ISchedulingService.CheckAvailability before persisting. The project is called ClinicApi."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 26, 2026

## Generated Output

```csharp
// File: ClinicApi.Tests/Appointments/CreateAppointmentTests.cs

using System.Net;
using System.Net.Http.Json;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using NSubstitute;
using Xunit;

namespace ClinicApi.Tests.Appointments;

public class CreateAppointmentTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly IAppointmentRepository _appointmentRepository;
    private readonly ISchedulingService _schedulingService;

    public CreateAppointmentTests(WebApplicationFactory<Program> factory)
    {
        _appointmentRepository = Substitute.For<IAppointmentRepository>();
        _schedulingService = Substitute.For<ISchedulingService>();

        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                services.AddSingleton(_appointmentRepository);
                services.AddSingleton(_schedulingService);
            });
        });
    }

    private HttpClient CreateAuthenticatedClient(string role = "User")
    {
        var client = _factory.CreateClient();
        // Assuming a test auth handler is configured that reads role from a header or similar mechanism
        client.DefaultRequestHeaders.Add("X-Test-Role", role);
        return client;
    }

    private HttpClient CreateUnauthenticatedClient()
    {
        return _factory.CreateClient();
    }

    [Fact]
    public async Task Post_ValidAppointment_ReturnsCreated()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.NewGuid(),
            ScheduledAt = DateTime.UtcNow.AddDays(1),
            Duration = TimeSpan.FromMinutes(30),
            Notes = "Initial consultation"
        };

        _schedulingService
            .CheckAvailability(request.DoctorId, request.ScheduledAt, request.Duration)
            .Returns(true);

        _appointmentRepository
            .Create(Arg.Any<Appointment>())
            .Returns(callInfo =>
            {
                var appointment = callInfo.Arg<Appointment>();
                return appointment;
            });

        var client = CreateAuthenticatedClient();

        // Act
        var response = await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);

        var result = await response.Content.ReadFromJsonAsync<AppointmentResponse>();
        result.Should().NotBeNull();
        result!.PatientId.Should().Be(request.PatientId);
        result.DoctorId.Should().Be(request.DoctorId);
        result.ScheduledAt.Should().Be(request.ScheduledAt);
        result.Duration.Should().Be(request.Duration);
        result.Notes.Should().Be(request.Notes);

        await _appointmentRepository.Received(1).Create(Arg.Is<Appointment>(a =>
            a.PatientId == request.PatientId &&
            a.DoctorId == request.DoctorId &&
            a.ScheduledAt == request.ScheduledAt &&
            a.Duration == request.Duration &&
            a.Notes == request.Notes));
    }

    [Fact]
    public async Task Post_ValidAppointment_WithoutNotes_ReturnsCreated()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.NewGuid(),
            ScheduledAt = DateTime.UtcNow.AddDays(2),
            Duration = TimeSpan.FromMinutes(45),
            Notes = null
        };

        _schedulingService
            .CheckAvailability(request.DoctorId, request.ScheduledAt, request.Duration)
            .Returns(true);

        _appointmentRepository
            .Create(Arg.Any<Appointment>())
            .Returns(callInfo => callInfo.Arg<Appointment>());

        var client = CreateAuthenticatedClient();

        // Act
        var response = await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);

        var result = await response.Content.ReadFromJsonAsync<AppointmentResponse>();
        result.Should().NotBeNull();
        result!.Notes.Should().BeNull();
    }

    [Fact]
    public async Task Post_DoctorNotAvailable_ReturnsConflict()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.NewGuid(),
            ScheduledAt = DateTime.UtcNow.AddDays(1),
            Duration = TimeSpan.FromMinutes(30),
            Notes = "Checkup"
        };

        _schedulingService
            .CheckAvailability(request.DoctorId, request.ScheduledAt, request.Duration)
            .Returns(false);

        var client = CreateAuthenticatedClient();

        // Act
        var response = await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Conflict);

        await _appointmentRepository.DidNotReceive().Create(Arg.Any<Appointment>());
    }

    [Fact]
    public async Task Post_CheckAvailabilityCalledBeforeCreate()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.NewGuid(),
            ScheduledAt = DateTime.UtcNow.AddDays(1),
            Duration = TimeSpan.FromMinutes(60),
            Notes = null
        };

        _schedulingService
            .CheckAvailability(request.DoctorId, request.ScheduledAt, request.Duration)
            .Returns(true);

        _appointmentRepository
            .Create(Arg.Any<Appointment>())
            .Returns(callInfo => callInfo.Arg<Appointment>());

        var client = CreateAuthenticatedClient();

        // Act
        await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        Received.InOrder(() =>
        {
            _schedulingService.CheckAvailability(request.DoctorId, request.ScheduledAt, request.Duration);
            _appointmentRepository.Create(Arg.Any<Appointment>());
        });
    }

    [Fact]
    public async Task Post_MissingPatientId_ReturnsBadRequest()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.Empty,
            DoctorId = Guid.NewGuid(),
            ScheduledAt = DateTime.UtcNow.AddDays(1),
            Duration = TimeSpan.FromMinutes(30),
            Notes = null
        };

        var client = CreateAuthenticatedClient();

        // Act
        var response = await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    [Fact]
    public async Task Post_MissingDoctorId_ReturnsBadRequest()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.Empty,
            ScheduledAt = DateTime.UtcNow.AddDays(1),
            Duration = TimeSpan.FromMinutes(30),
            Notes = null
        };

        var client = CreateAuthenticatedClient();

        // Act
        var response = await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    [Fact]
    public async Task Post_ScheduledAtInPast_ReturnsBadRequest()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.NewGuid(),
            ScheduledAt = DateTime.UtcNow.AddDays(-1),
            Duration = TimeSpan.FromMinutes(30),
            Notes = null
        };

        var client = CreateAuthenticatedClient();

        // Act
        var response = await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    [Fact]
    public async Task Post_ZeroDuration_ReturnsBadRequest()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.NewGuid(),
            ScheduledAt = DateTime.UtcNow.AddDays(1),
            Duration = TimeSpan.Zero,
            Notes = null
        };

        var client = CreateAuthenticatedClient();

        // Act
        var response = await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    [Fact]
    public async Task Post_UnauthenticatedUser_ReturnsUnauthorized()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.NewGuid(),
            ScheduledAt = DateTime.UtcNow.AddDays(1),
            Duration = TimeSpan.FromMinutes(30),
            Notes = null
        };

        var client = CreateUnauthenticatedClient();

        // Act
        var response = await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
    }

    [Fact]
    public async Task Post_UserWithoutUserRole_ReturnsForbidden()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.NewGuid(),
            ScheduledAt = DateTime.UtcNow.AddDays(1),
            Duration = TimeSpan.FromMinutes(30),
            Notes = null
        };

        var client = CreateAuthenticatedClient(role: "Admin");

        // Act
        var response = await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Forbidden);
    }

    [Fact]
    public async Task Post_RepositoryThrows_ReturnsInternalServerError()
    {
        // Arrange
        var request = new CreateAppointmentRequest
        {
            PatientId = Guid.NewGuid(),
            DoctorId = Guid.NewGuid(),
            ScheduledAt = DateTime.UtcNow.AddDays(1),
            Duration = TimeSpan.FromMinutes(30),
            Notes = "Some notes"
        };

        _schedulingService
            .CheckAvailability(request.DoctorId, request.ScheduledAt, request.Duration)
            .Returns(true);

        _appointmentRepository
            .Create(Arg.Any<Appointment>())
            .ThrowsAsync(new Exception("Database error"));

        var client = CreateAuthenticatedClient();

        // Act
        var response = await client.PostAsJsonAsync("/api/appointments", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.InternalServerError);
    }
}
```

```csharp
// File: ClinicApi.Tests/Appointments/CreateAppointmentRequest.cs
// (Reference DTO used by the tests — should match the production DTO)

namespace ClinicApi.Tests.Appointments;

public class CreateAppointmentRequest
{
    public Guid PatientId { get; set; }
    public Guid DoctorId { get; set; }
    public DateTime ScheduledAt { get; set; }
    public TimeSpan Duration { get; set; }
    public string? Notes { get; set; }
}
```

```csharp
// File: ClinicApi.Tests/Appointments/AppointmentResponse.cs
// (Reference DTO used by the tests — should match the production response DTO)

namespace ClinicApi.Tests.Appointments;

public class AppointmentResponse
{
    public Guid Id { get; set; }
    public Guid PatientId { get; set; }
    public Guid DoctorId { get; set; }
    public DateTime ScheduledAt { get; set; }
    public TimeSpan Duration { get; set; }
    public string? Notes { get; set; }
}
```
