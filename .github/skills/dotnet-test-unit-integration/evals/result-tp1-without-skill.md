# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm building a healthcare API with a Patient entity that has properties like FirstName (string), LastName (string), DateOfBirth (DateTime), Email (string), and InsuranceNumber (string). The Patient resource lives at /api/patients/ and supports POST to create a new patient. The endpoint requires Admin role authorization and calls an external validation service to verify the insurance number. Set up the full unit integration test class covering the create operation, including all edge cases and security checks."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

### Patient.cs (Domain Entity)

```csharp
namespace HealthcareApi.Domain;

public class Patient
{
    public Guid Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public DateTime DateOfBirth { get; set; }
    public string Email { get; set; } = string.Empty;
    public string InsuranceNumber { get; set; } = string.Empty;
}
```

### CreatePatientRequest.cs (DTO)

```csharp
namespace HealthcareApi.Contracts;

public class CreatePatientRequest
{
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public DateTime DateOfBirth { get; set; }
    public string Email { get; set; } = string.Empty;
    public string InsuranceNumber { get; set; } = string.Empty;
}
```

### IInsuranceValidationService.cs (External Service Interface)

```csharp
namespace HealthcareApi.Services;

public interface IInsuranceValidationService
{
    Task<bool> ValidateInsuranceNumberAsync(string insuranceNumber, CancellationToken cancellationToken = default);
}
```

### HealthcareApiFixture.cs (Test Fixture)

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using NSubstitute;
using HealthcareApi.Services;
using System.Net.Http.Headers;
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.TestHost;

namespace HealthcareApi.Tests;

public class HealthcareApiFixture : IAsyncLifetime
{
    private WebApplicationFactory<Program> _factory = null!;
    public HttpClient Client { get; private set; } = null!;
    public IInsuranceValidationService InsuranceValidationService { get; private set; } = null!;

    public Task InitializeAsync()
    {
        InsuranceValidationService = Substitute.For<IInsuranceValidationService>();

        _factory = new WebApplicationFactory<Program>()
            .WithWebHostBuilder(builder =>
            {
                builder.ConfigureTestServices(services =>
                {
                    services.AddSingleton(InsuranceValidationService);

                    services.AddAuthentication("Test")
                        .AddScheme<AuthenticationSchemeOptions, TestAuthHandler>("Test", options => { });
                });
            });

        Client = _factory.CreateClient();
        return Task.CompletedTask;
    }

    public HttpClient CreateClientWithRole(string role)
    {
        var client = _factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureTestServices(services =>
            {
                services.AddAuthentication("Test")
                    .AddScheme<AuthenticationSchemeOptions, TestAuthHandler>("Test", options => { });
            });
        }).CreateClient();

        client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Test");
        client.DefaultRequestHeaders.Add("X-Test-Role", role);
        return client;
    }

    public HttpClient CreateUnauthenticatedClient()
    {
        return _factory.CreateClient();
    }

    public Task DisposeAsync()
    {
        Client.Dispose();
        _factory.Dispose();
        return Task.CompletedTask;
    }
}
```

### TestAuthHandler.cs

```csharp
using System.Security.Claims;
using System.Text.Encodings.Web;
using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;

namespace HealthcareApi.Tests;

public class TestAuthHandler : AuthenticationHandler<AuthenticationSchemeOptions>
{
    public TestAuthHandler(
        IOptionsMonitor<AuthenticationSchemeOptions> options,
        ILoggerFactory logger,
        UrlEncoder encoder)
        : base(options, logger, encoder)
    {
    }

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.ContainsKey("Authorization"))
        {
            return Task.FromResult(AuthenticateResult.NoResult());
        }

        var role = Request.Headers["X-Test-Role"].FirstOrDefault() ?? "User";

        var claims = new List<Claim>
        {
            new(ClaimTypes.Name, "testuser"),
            new(ClaimTypes.Role, role)
        };

        var identity = new ClaimsIdentity(claims, "Test");
        var principal = new ClaimsPrincipal(identity);
        var ticket = new AuthenticationTicket(principal, "Test");

        return Task.FromResult(AuthenticateResult.Success(ticket));
    }
}
```

### CreatePatientTests.cs (Full Test Class)

```csharp
using System.Net;
using System.Net.Http.Headers;
using System.Net.Http.Json;
using FluentAssertions;
using HealthcareApi.Contracts;
using HealthcareApi.Services;
using NSubstitute;
using Xunit;

namespace HealthcareApi.Tests;

public class CreatePatientTests : IClassFixture<HealthcareApiFixture>
{
    private const string Endpoint = "/api/patients";
    private readonly HealthcareApiFixture _fixture;

    public CreatePatientTests(HealthcareApiFixture fixture)
    {
        _fixture = fixture;
    }

    private static CreatePatientRequest CreateValidRequest() => new()
    {
        FirstName = "John",
        LastName = "Doe",
        DateOfBirth = new DateTime(1990, 5, 15),
        Email = "john.doe@example.com",
        InsuranceNumber = "INS-123456"
    };

    #region Happy Path

    [Fact]
    public async Task CreatePatient_WithValidRequest_ReturnsCreated()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();

        _fixture.InsuranceValidationService
            .ValidateInsuranceNumberAsync(request.InsuranceNumber, Arg.Any<CancellationToken>())
            .Returns(true);

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        response.Headers.Location.Should().NotBeNull();
    }

    [Fact]
    public async Task CreatePatient_WithValidRequest_ReturnsPatientInBody()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();

        _fixture.InsuranceValidationService
            .ValidateInsuranceNumberAsync(request.InsuranceNumber, Arg.Any<CancellationToken>())
            .Returns(true);

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);
        var patient = await response.Content.ReadFromJsonAsync<PatientResponse>();

        // Assert
        patient.Should().NotBeNull();
        patient!.FirstName.Should().Be(request.FirstName);
        patient.LastName.Should().Be(request.LastName);
        patient.DateOfBirth.Should().Be(request.DateOfBirth);
        patient.Email.Should().Be(request.Email);
        patient.InsuranceNumber.Should().Be(request.InsuranceNumber);
        patient.Id.Should().NotBeEmpty();
    }

    [Fact]
    public async Task CreatePatient_WithValidRequest_CallsInsuranceValidationService()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();

        _fixture.InsuranceValidationService
            .ValidateInsuranceNumberAsync(request.InsuranceNumber, Arg.Any<CancellationToken>())
            .Returns(true);

        // Act
        await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        await _fixture.InsuranceValidationService
            .Received(1)
            .ValidateInsuranceNumberAsync(request.InsuranceNumber, Arg.Any<CancellationToken>());
    }

    #endregion

    #region Authorization / Security

    [Fact]
    public async Task CreatePatient_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        var client = _fixture.CreateUnauthenticatedClient();
        var request = CreateValidRequest();

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
    }

    [Theory]
    [InlineData("User")]
    [InlineData("Nurse")]
    [InlineData("Doctor")]
    public async Task CreatePatient_WithNonAdminRole_ReturnsForbidden(string role)
    {
        // Arrange
        var client = _fixture.CreateClientWithRole(role);
        var request = CreateValidRequest();

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Forbidden);
    }

    [Fact]
    public async Task CreatePatient_WithAdminRole_DoesNotReturnForbidden()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();

        _fixture.InsuranceValidationService
            .ValidateInsuranceNumberAsync(Arg.Any<string>(), Arg.Any<CancellationToken>())
            .Returns(true);

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().NotBe(HttpStatusCode.Forbidden);
        response.StatusCode.Should().NotBe(HttpStatusCode.Unauthorized);
    }

    #endregion

    #region Validation - FirstName

    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("   ")]
    public async Task CreatePatient_WithInvalidFirstName_ReturnsBadRequest(string? firstName)
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();
        request.FirstName = firstName!;

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    #endregion

    #region Validation - LastName

    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("   ")]
    public async Task CreatePatient_WithInvalidLastName_ReturnsBadRequest(string? lastName)
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();
        request.LastName = lastName!;

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    #endregion

    #region Validation - Email

    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("not-an-email")]
    [InlineData("missing@")]
    [InlineData("@missing.com")]
    public async Task CreatePatient_WithInvalidEmail_ReturnsBadRequest(string? email)
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();
        request.Email = email!;

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    #endregion

    #region Validation - DateOfBirth

    [Fact]
    public async Task CreatePatient_WithDefaultDateOfBirth_ReturnsBadRequest()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();
        request.DateOfBirth = default;

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    [Fact]
    public async Task CreatePatient_WithFutureDateOfBirth_ReturnsBadRequest()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();
        request.DateOfBirth = DateTime.UtcNow.AddDays(1);

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    #endregion

    #region Validation - InsuranceNumber

    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("   ")]
    public async Task CreatePatient_WithMissingInsuranceNumber_ReturnsBadRequest(string? insuranceNumber)
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();
        request.InsuranceNumber = insuranceNumber!;

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    #endregion

    #region Insurance Validation Service

    [Fact]
    public async Task CreatePatient_WhenInsuranceValidationFails_ReturnsUnprocessableEntity()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();

        _fixture.InsuranceValidationService
            .ValidateInsuranceNumberAsync(request.InsuranceNumber, Arg.Any<CancellationToken>())
            .Returns(false);

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.UnprocessableEntity);
    }

    [Fact]
    public async Task CreatePatient_WhenInsuranceValidationThrows_ReturnsInternalServerError()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();

        _fixture.InsuranceValidationService
            .ValidateInsuranceNumberAsync(request.InsuranceNumber, Arg.Any<CancellationToken>())
            .ThrowsAsync(new HttpRequestException("External service unavailable"));

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.InternalServerError);
    }

    #endregion

    #region Edge Cases

    [Fact]
    public async Task CreatePatient_WithExtraLongNames_ReturnsBadRequest()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();
        request.FirstName = new string('A', 501);
        request.LastName = new string('B', 501);

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    [Fact]
    public async Task CreatePatient_WithSpecialCharactersInName_ReturnsCreated()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");
        var request = CreateValidRequest();
        request.FirstName = "Mary-Jane";
        request.LastName = "O'Brien";

        _fixture.InsuranceValidationService
            .ValidateInsuranceNumberAsync(request.InsuranceNumber, Arg.Any<CancellationToken>())
            .Returns(true);

        // Act
        var response = await client.PostAsJsonAsync(Endpoint, request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
    }

    [Fact]
    public async Task CreatePatient_WithEmptyBody_ReturnsBadRequest()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");

        // Act
        var response = await client.PostAsync(Endpoint, new StringContent("{}", System.Text.Encoding.UTF8, "application/json"));

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    [Fact]
    public async Task CreatePatient_WithNullBody_ReturnsBadRequest()
    {
        // Arrange
        var client = _fixture.CreateClientWithRole("Admin");

        // Act
        var response = await client.PostAsync(Endpoint, null);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    #endregion
}

public class PatientResponse
{
    public Guid Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public DateTime DateOfBirth { get; set; }
    public string Email { get; set; } = string.Empty;
    public string InsuranceNumber { get; set; } = string.Empty;
}
```
