# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I write unit integration tests for retrieving a single Appointment by ID and for listing all Appointments in our scheduling module? The GET endpoints are at /api/appointments/{id} and /api/appointments/. Both require the user to be authenticated but the GetAll endpoint is admin-only. We already have AppointmentBuilder, FakeAppointmentRepository, and the validation extensions in place."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
using System.Net;
using System.Net.Http.Json;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc.Testing;
using Xunit;

namespace Scheduling.Tests.Integration.Appointments;

public class GetAppointmentByIdTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;

    public GetAppointmentByIdTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Replace the real appointment repository with the fake
                services.AddSingleton<IAppointmentRepository, FakeAppointmentRepository>();
            });
        });
        _client = _factory.CreateClient();
    }

    [Fact]
    public async Task GetById_WhenNotAuthenticated_ReturnsUnauthorized()
    {
        // Arrange
        var appointmentId = Guid.NewGuid();

        // Act
        var response = await _client.GetAsync($"/api/appointments/{appointmentId}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
    }

    [Fact]
    public async Task GetById_WhenAuthenticated_AndAppointmentExists_ReturnsOkWithAppointment()
    {
        // Arrange
        var appointment = new AppointmentBuilder()
            .WithId(Guid.NewGuid())
            .WithTitle("Checkup")
            .WithStartTime(DateTime.UtcNow.AddDays(1))
            .Build();

        var fakeRepo = _factory.Services.GetRequiredService<IAppointmentRepository>() as FakeAppointmentRepository;
        fakeRepo!.Add(appointment);

        var client = CreateAuthenticatedClient();

        // Act
        var response = await client.GetAsync($"/api/appointments/{appointment.Id}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var result = await response.Content.ReadFromJsonAsync<AppointmentDto>();
        result.Should().NotBeNull();
        result!.Id.Should().Be(appointment.Id);
        result.Title.Should().Be("Checkup");
    }

    [Fact]
    public async Task GetById_WhenAuthenticated_AndAppointmentDoesNotExist_ReturnsNotFound()
    {
        // Arrange
        var nonExistentId = Guid.NewGuid();
        var client = CreateAuthenticatedClient();

        // Act
        var response = await client.GetAsync($"/api/appointments/{nonExistentId}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.NotFound);
    }

    private HttpClient CreateAuthenticatedClient()
    {
        var client = _factory.CreateClient();
        client.DefaultRequestHeaders.Authorization =
            new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", TestAuthTokens.ValidUserToken);
        return client;
    }
}

public class GetAllAppointmentsTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;

    public GetAllAppointmentsTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                services.AddSingleton<IAppointmentRepository, FakeAppointmentRepository>();
            });
        });
        _client = _factory.CreateClient();
    }

    [Fact]
    public async Task GetAll_WhenNotAuthenticated_ReturnsUnauthorized()
    {
        // Act
        var response = await _client.GetAsync("/api/appointments");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
    }

    [Fact]
    public async Task GetAll_WhenAuthenticatedAsRegularUser_ReturnsForbidden()
    {
        // Arrange
        var client = CreateAuthenticatedClient(TestAuthTokens.ValidUserToken);

        // Act
        var response = await client.GetAsync("/api/appointments");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Forbidden);
    }

    [Fact]
    public async Task GetAll_WhenAuthenticatedAsAdmin_ReturnsOkWithAllAppointments()
    {
        // Arrange
        var appointment1 = new AppointmentBuilder()
            .WithId(Guid.NewGuid())
            .WithTitle("Appointment 1")
            .Build();

        var appointment2 = new AppointmentBuilder()
            .WithId(Guid.NewGuid())
            .WithTitle("Appointment 2")
            .Build();

        var fakeRepo = _factory.Services.GetRequiredService<IAppointmentRepository>() as FakeAppointmentRepository;
        fakeRepo!.Add(appointment1);
        fakeRepo.Add(appointment2);

        var client = CreateAuthenticatedClient(TestAuthTokens.ValidAdminToken);

        // Act
        var response = await client.GetAsync("/api/appointments");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var results = await response.Content.ReadFromJsonAsync<List<AppointmentDto>>();
        results.Should().NotBeNull();
        results.Should().HaveCount(2);
        results.Should().Contain(a => a.Title == "Appointment 1");
        results.Should().Contain(a => a.Title == "Appointment 2");
    }

    [Fact]
    public async Task GetAll_WhenAuthenticatedAsAdmin_AndNoAppointments_ReturnsEmptyList()
    {
        // Arrange
        var client = CreateAuthenticatedClient(TestAuthTokens.ValidAdminToken);

        // Act
        var response = await client.GetAsync("/api/appointments");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var results = await response.Content.ReadFromJsonAsync<List<AppointmentDto>>();
        results.Should().NotBeNull();
        results.Should().BeEmpty();
    }

    private HttpClient CreateAuthenticatedClient(string token)
    {
        var client = _factory.CreateClient();
        client.DefaultRequestHeaders.Authorization =
            new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", token);
        return client;
    }
}

// Helper class for test auth tokens
public static class TestAuthTokens
{
    public const string ValidUserToken = "test-user-token";
    public const string ValidAdminToken = "test-admin-token";
}
```
