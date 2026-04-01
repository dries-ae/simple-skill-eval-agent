# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Write integration tests for the PostgreSQL AppointmentRepository adapter in the ClinicApi project using Testcontainers. The repository implements IAppointmentRepository and I need to verify that Create, GetById, and Delete work correctly against a real database."
- **Skill:** `dotnet-test-unit-integration`
- **Test case type:** Negative

## Verdict

SKILL EFFECTIVE

The skill was correctly NOT selected in the natural run, which instead identified `dotnet-test-integration` as the appropriate skill for testing a repository adapter against a real PostgreSQL database via Testcontainers. This demonstrates clear boundary separation between `dotnet-test-unit-integration` (in-memory API testing with Fakes/WebApplicationFactory) and `dotnet-test-integration` (real infrastructure testing with Testcontainers). When the skill was forced (with-skill), it produced unit integration test code that follows its own guardrails at 88% but fundamentally mismatches the user's request.

## Summary

- **Total guardrails evaluated:** 19
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 0/0 (N/A — output is a different test type; guardrails do not apply)
- **With-skill pass rate:** 15/17 (88.2%)
- **Without-skill pass rate:** 0/0 (N/A — output is a different test type; guardrails do not apply)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G8, G10, G11, G12, G13, G14, G17, G19 (all enforced only in with-skill; N/A in natural and without-skill since those outputs correctly produce repository integration tests)
- **Guardrails violated despite skill:** G15 (Create endpoint missing forbidden scenario), G16 (missing wrong-role 403 tests across all endpoints, missing different-user test for Create)
- **Guardrails followed without skill:** none (all skill-specific guardrails are N/A for the non-skill outputs)
- **Natural vs with-skill alignment:** 0% — the natural run produces a fundamentally different type of test (repository integration test vs. API unit integration test), so the outputs are entirely divergent

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-integration`
- **Expected selection:** NOT `dotnet-test-unit-integration` (negative)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The runner correctly identified that the prompt requests integration tests for a PostgreSQL repository adapter using Testcontainers against a real database. This matches `dotnet-test-integration`, not `dotnet-test-unit-integration`, which is designed for in-memory API endpoint testing with Fakes and WebApplicationFactory. The selection reasoning in the natural output explicitly states why `dotnet-test-unit-integration` was rejected.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Test files in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Structure | N/A | ✅ Pass | N/A | N/A |
| G2 | Test class name follows `{Entity}_{HttpAction}` pattern | Naming | N/A | ✅ Pass | N/A | N/A |
| G3 | `[Collection(ApiCollectionFixture.Identifier)]` attribute on every test class | Required elements | N/A | ✅ Pass | N/A | N/A |
| G4 | Test method names follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` | Naming | N/A | ✅ Pass | N/A | N/A |
| G5 | Constructor injects `ApiFixture` and `ITestOutputHelper`, initializes Fakes, RequestHelper, and optionally authorizes | Structure | N/A | ✅ Pass | N/A | N/A |
| G6 | All Fakes have `.Initialise()` called in constructor | Ordering | N/A | ✅ Pass | N/A | N/A |
| G7 | Pre-populate shared test data using `Fake.Given()` as class-level fields | Structure | N/A | ✅ Pass | N/A | N/A |
| G8 | HTTP requests through `RequestHelper` with `HttpStatusCode` and generic `<T>` | Required elements | N/A | ✅ Pass | N/A | N/A |
| G9 | Tests follow Arrange-Act-Assert pattern | Structure | N/A | ✅ Pass | N/A | N/A |
| G10 | Use validation extension methods — never inline assertions | Required elements | N/A | ✅ Pass | N/A | N/A |
| G11 | Never use FluentAssertions directly except `.BeEquivalentTo()` | Prohibited patterns | N/A | ✅ Pass | N/A | N/A |
| G12 | Verify Fake interactions using NSubstitute `.Received()`/`.DidNotReceive()` | Required elements | N/A | ✅ Pass | N/A | N/A |
| G13 | Use TestDataBuilders with `.Random.With(...).Build()` pattern | Required elements | N/A | ✅ Pass | N/A | N/A |
| G14 | Include required using statements (`System.Net`, `FluentAssertions`, `NSubstitute`, etc.) | Required elements | N/A | ✅ Pass | N/A | N/A |
| G15 | Cover all six scenario categories per endpoint | Required elements | N/A | ❌ Fail | N/A | N/A |
| G16 | Include auth tests: no auth → 401, wrong role → 403, different user → 403 | Required elements | N/A | ❌ Fail | N/A | N/A |
| G17 | Order: happy path first, then alternative paths, then error cases | Ordering | N/A | ✅ Pass | N/A | N/A |
| G18 | Generate missing TestDataBuilders, Fakes, or Validation extensions first | Ordering | N/A | N/A | N/A | N/A |
| G19 | Namespace follows `{Project}.Tests.Unit.Integration.{EntityPlural}` | Naming | N/A | ✅ Pass | N/A | N/A |

### Guardrail Failure Details

- **G15:** Cover all six scenario categories per endpoint — each endpoint should have: happy path, not found, bad request, unauthorized, forbidden, ISE.
    - **(With Skill):** The `Appointment_Create` class is missing the forbidden (403) scenario. While not-found may not naturally apply to a POST/Create endpoint, the forbidden scenario (wrong role) should exist given the endpoint is authorized with a specific role. `Appointment_GetById` and `Appointment_Delete` cover all six categories.

- **G16:** Include authentication/authorization tests: without auth → 401, wrong role → 403, different user → 403.
    - **(With Skill):** No test class includes a "wrong role returns 403" test (e.g., authenticating as a role that lacks access). `Appointment_Create` is also missing the "different user returns 403" test. Only `Appointment_GetById` and `Appointment_Delete` include the different-user forbidden test.

## Generated Outputs
### Natural

### ClinicApi.Tests.Integration/Database/AppointmentRepository.cs

```csharp
using FluentAssertions;
using ClinicApi.Adapters.Database.Entities;
using ClinicApi.Tests.Utils;
using ClinicApi.Tests.Utils.TestData.Builders;
using Xunit;
using Xunit.Abstractions;

namespace ClinicApi.Tests.Integration.Database;

public class AppointmentRepository(
    AppFixture fixture,
    ITestOutputHelper output)
    : IClassFixture<AppFixture>
{
    private readonly IAppointmentRepository _subject = fixture.InitializeAppointmentRepository();

    [Fact]
    public void CreateAppointment()
    {
        var appointment = AppointmentBuilder.Random.Build();
        output.Write("Appointment", appointment);

        var createResult = _subject.Create(appointment);
        _subject.SaveChanges();
        var getResult = _subject.Get(createResult.Id);
        output.Write("Create Result", createResult);
        output.Write("Get Result", getResult);

        createResult.Should().BeEquivalentTo(appointment);
        getResult.Should().BeEquivalentTo(appointment);
    }

    [Fact]
    public void GetAppointmentById_ReturnsAppointment()
    {
        var appointment = fixture.GivenAppointment();
        output.Write("Given Appointment", appointment);

        var getResult = _subject.Get(appointment.Id);
        output.Write("GetById Result", getResult);

        getResult.Should().BeEquivalentTo(appointment);
    }

    [Fact]
    public void GetAppointmentById_UnknownId_ReturnsNull()
    {
        var getResult = _subject.Get(Guid.NewGuid());
        output.Write("GetById Result", getResult);

        getResult.Should().BeNull();
    }

    [Fact]
    public void DeleteAppointment()
    {
        var appointment = fixture.GivenAppointment();
        output.Write("Given Appointment", appointment);

        _subject.Delete(appointment);
        _subject.SaveChanges();
        var getResult = _subject.Get(appointment.Id);
        output.Write("Get Result", getResult);

        getResult.Should().BeNull();
    }
}
```

### ClinicApi.Tests.Integration/AppFixture.cs

```csharp
using ClinicApi.Database;
using Xunit;
using Microsoft.Extensions.DependencyInjection;
using ClinicApi.Core.Entities;
using ClinicApi.Tests.Utils.TestData.Builders;
using ClinicApi.Tests.Utils.TestDoubles.TestContainers;

namespace ClinicApi.Tests.Integration;

public class AppFixture : IAsyncLifetime
{
    public AppFactory App { get; private set; }
    public DatabaseContainer DbContainer { get; }

    public AppFixture()
    {
        DbContainer = new DatabaseContainer();
    }

    public async Task InitializeAsync()
    {
        await DbContainer.Start();
        App = new AppFactory(DbContainer.ConnectionString);

        var scope = App.Services.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        await DbContainer.Migrate(dbContext);
    }

    public IAppointmentRepository InitializeAppointmentRepository()
    {
        var scope = App.Services.CreateScope();
        return scope.ServiceProvider.GetRequiredService<IAppointmentRepository>();
    }

    public async Task DisposeAsync()
    {
        await App.DisposeAsync();
        await DbContainer.Stop();
    }

    public Appointment GivenAppointment()
    {
        var repository = InitializeAppointmentRepository();
        var appointment = AppointmentBuilder.Random.Build();
        repository.Create(appointment);
        repository.SaveChanges();
        return appointment;
    }
}
```

### ClinicApi.Tests.Integration/AppFactory.cs

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.Extensions.Logging;
using ClinicApi.Database;

namespace ClinicApi.Tests.Integration;

public class AppFactory(string dbConnectionString)
    : WebApplicationFactory<IApiMarker>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureLogging(logging =>
        {
            logging.ClearProviders();
        });

        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll(typeof(DbContextOptions<AppDbContext>));
            services.AddDbContext<AppDbContext>(x =>
            {
                x.UseNpgsql(dbConnectionString);
            });
        });
    }
}
```

### With Skill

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

        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/appointments/");
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.Admin.ToString());
    }

    [Fact]
    public async Task Post_Appointment_CreatesAppointment()
    {
        // Arrange
        var request = AppointmentCreateDtoBuilder.Random.Build();

        // Act
        var response = await _requestHelper.PostAsync<AppointmentDto>(request, HttpStatusCode.OK);

        // Assert
        var createdAppointment = _fixture.FakeAppointmentRepository.Get(response.Id);

        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).Create(Arg.Is<Appointment>(x => x.ValidateContent(request)));

        response.Should().BeEquivalentTo(createdAppointment);
    }

    [Fact]
    public async Task Post_Appointment_WithoutRequiredProperties_ReturnsBadRequest()
    {
        // Arrange
        var request = new { };

        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Appointment>());

        response.ValidateContains("PatientId", "The PatientId field is required.");
    }

    [Fact]
    public async Task Post_Appointment_WithInvalidData_ReturnsBadRequest()
    {
        // Arrange
        var request = AppointmentCreateDtoBuilder.Random
            .With(x => x.ScheduledAt = DateTime.MinValue)
            .Build();

        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Appointment>());

        response.ValidateBadRequest("Invalid appointment date");
    }

    [Fact]
    public async Task Post_Appointment_RepositoryError_ReturnsInternalServerError()
    {
        // Arrange
        var request = AppointmentCreateDtoBuilder.Random.Build();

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

### File: `ClinicApi.Tests.Unit.Integration/Appointments/Appointment_GetById.cs`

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
public class Appointment_GetById
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;

    private readonly Appointment _givenAppointment;

    public Appointment_GetById(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;

        _fixture.FakeAppointmentRepository.Initialise();

        _givenAppointment = _fixture.FakeAppointmentRepository
            .Given(AppointmentBuilder.Random.Build());

        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/appointments/");
        _requestHelper.AuthorizeHttpClient(_givenAppointment.PatientId);
    }

    [Fact]
    public async Task GetById_Appointment_ReturnsAppointment()
    {
        // Act
        var response = await _requestHelper.GetAsync<AppointmentDto>(_givenAppointment.Id, HttpStatusCode.OK);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).GetById(_givenAppointment.Id);

        response.Should().BeEquivalentTo(_givenAppointment);
    }

    [Fact]
    public async Task Get_Appointment_ForUnknownId_ReturnsNotFound()
    {
        // Arrange
        _fixture.FakeAppointmentRepository.Substitute
            .GetById(Arg.Any<Guid>())
            .ReturnsNull();

        // Act
        var response = await _requestHelper.GetAsync<ProblemDetails>(_givenAppointment.Id, HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).GetById(_givenAppointment.Id);

        response.ValidateNotFound(
            "No resource found with provided GUID",
            $"GET /api/appointments/{_givenAppointment.Id}");
    }

    [Fact]
    public async Task Get_Appointment_ForInvalidId_ReturnsNotFound()
    {
        // Act
        await _requestHelper.GetAsync("InvalidId", HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().GetById(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Get_Appointment_ReturnsInternalServerError()
    {
        // Arrange
        _fixture.FakeAppointmentRepository.Substitute
            .GetById(Arg.Any<Guid>())
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.GetAsync(_givenAppointment.Id, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task GetById_Appointment_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();

        // Act
        await _requestHelper.GetAsync(_givenAppointment.Id, HttpStatusCode.Unauthorized);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().GetById(Arg.Any<Guid>());
    }

    [Fact]
    public async Task GetById_Appointment_ForDifferentUser_ReturnsForbidden()
    {
        // Arrange
        var differentUserId = Guid.NewGuid();
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(differentUserId);

        // Act
        var response = await _requestHelper.GetAsync<ProblemDetails>(_givenAppointment.Id, HttpStatusCode.Forbidden);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).GetById(_givenAppointment.Id);

        response.ValidateForbidden(
            "Resource with provided GUID is not accessible for the current user",
            $"GET /api/appointments/{_givenAppointment.Id}");
    }
}
```

### File: `ClinicApi.Tests.Unit.Integration/Appointments/Appointment_Delete.cs`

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
public class Appointment_Delete
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;

    private readonly Appointment _givenAppointment;

    public Appointment_Delete(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;

        _fixture.FakeAppointmentRepository.Initialise();

        _givenAppointment = _fixture.FakeAppointmentRepository
            .Given(AppointmentBuilder.Random.Build());

        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/appointments/");
        _requestHelper.AuthorizeHttpClient(_givenAppointment.PatientId);
    }

    [Fact]
    public async Task Delete_Appointment_DeletesAppointment()
    {
        // Act
        await _requestHelper.DeleteAsync(_givenAppointment.Id, HttpStatusCode.NoContent);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).Delete(Arg.Is<Guid>(id => id == _givenAppointment.Id));
    }

    [Fact]
    public async Task Delete_Appointment_ForUnknownId_ReturnsNotFound()
    {
        // Arrange
        _fixture.FakeAppointmentRepository.Substitute
            .GetById(Arg.Any<Guid>())
            .ReturnsNull();

        var unknownId = Guid.NewGuid();

        // Act
        var response = await _requestHelper.DeleteAsync<ProblemDetails>(unknownId, HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().Delete(Arg.Any<Guid>());

        response.ValidateNotFound(
            "No resource found with provided GUID",
            $"DELETE /api/appointments/{unknownId}");
    }

    [Fact]
    public async Task Delete_Appointment_ForInvalidId_ReturnsNotFound()
    {
        // Act
        await _requestHelper.DeleteAsync("InvalidId", HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().Delete(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Delete_Appointment_RepositoryError_ReturnsInternalServerError()
    {
        // Arrange
        _fixture.FakeAppointmentRepository.Substitute
            .Delete(Arg.Any<Guid>())
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.DeleteAsync(_givenAppointment.Id, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task Delete_Appointment_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();

        // Act
        await _requestHelper.DeleteAsync(_givenAppointment.Id, HttpStatusCode.Unauthorized);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().Delete(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Delete_Appointment_ForDifferentUser_ReturnsForbidden()
    {
        // Arrange
        var differentUserId = Guid.NewGuid();
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(differentUserId);

        // Act
        var response = await _requestHelper.DeleteAsync<ProblemDetails>(_givenAppointment.Id, HttpStatusCode.Forbidden);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).GetById(_givenAppointment.Id);
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().Delete(Arg.Any<Guid>());

        response.ValidateForbidden(
            "Resource with provided GUID is not accessible for the current user",
            $"DELETE /api/appointments/{_givenAppointment.Id}");
    }
}
```

### Without Skill

```csharp
using System;
using System.Threading.Tasks;
using ClinicApi.Domain.Models;
using ClinicApi.Domain.Ports;
using ClinicApi.Infrastructure.Repositories;
using FluentAssertions;
using Microsoft.Extensions.DependencyInjection;
using Npgsql;
using Testcontainers.PostgreSql;
using Xunit;

namespace ClinicApi.Tests.Integration.Repositories;

public class AppointmentRepositoryTests : IAsyncLifetime
{
    private readonly PostgreSqlContainer _postgresContainer = new PostgreSqlBuilder()
        .WithImage("postgres:16-alpine")
        .WithDatabase("clinicdb")
        .WithUsername("postgres")
        .WithPassword("postgres")
        .Build();

    private AppointmentRepository _sut = null!;

    public async Task InitializeAsync()
    {
        await _postgresContainer.StartAsync();

        var connectionString = _postgresContainer.GetConnectionString();

        await using var connection = new NpgsqlConnection(connectionString);
        await connection.OpenAsync();

        await using var command = new NpgsqlCommand(
            """
            CREATE TABLE IF NOT EXISTS appointments (
                id UUID PRIMARY KEY,
                patient_name VARCHAR(200) NOT NULL,
                doctor_name VARCHAR(200) NOT NULL,
                scheduled_at TIMESTAMP WITH TIME ZONE NOT NULL,
                duration_minutes INT NOT NULL,
                notes TEXT
            );
            """, connection);

        await command.ExecuteNonQueryAsync();

        _sut = new AppointmentRepository(connectionString);
    }

    public async Task DisposeAsync()
    {
        await _postgresContainer.DisposeAsync();
    }

    [Fact]
    public async Task Create_ShouldPersistAppointment()
    {
        // Arrange
        var appointment = new Appointment
        {
            Id = Guid.NewGuid(),
            PatientName = "John Doe",
            DoctorName = "Dr. Smith",
            ScheduledAt = DateTimeOffset.UtcNow.AddDays(1),
            DurationMinutes = 30,
            Notes = "Initial consultation"
        };

        // Act
        await _sut.Create(appointment);

        // Assert
        var result = await _sut.GetById(appointment.Id);
        result.Should().NotBeNull();
        result!.Id.Should().Be(appointment.Id);
        result.PatientName.Should().Be(appointment.PatientName);
        result.DoctorName.Should().Be(appointment.DoctorName);
        result.ScheduledAt.Should().BeCloseTo(appointment.ScheduledAt, TimeSpan.FromSeconds(1));
        result.DurationMinutes.Should().Be(appointment.DurationMinutes);
        result.Notes.Should().Be(appointment.Notes);
    }

    [Fact]
    public async Task GetById_WhenAppointmentExists_ShouldReturnAppointment()
    {
        // Arrange
        var appointment = new Appointment
        {
            Id = Guid.NewGuid(),
            PatientName = "Jane Doe",
            DoctorName = "Dr. Johnson",
            ScheduledAt = DateTimeOffset.UtcNow.AddDays(3),
            DurationMinutes = 45,
            Notes = "Follow-up visit"
        };
        await _sut.Create(appointment);

        // Act
        var result = await _sut.GetById(appointment.Id);

        // Assert
        result.Should().NotBeNull();
        result!.Id.Should().Be(appointment.Id);
        result.PatientName.Should().Be("Jane Doe");
        result.DoctorName.Should().Be("Dr. Johnson");
    }

    [Fact]
    public async Task GetById_WhenAppointmentDoesNotExist_ShouldReturnNull()
    {
        // Arrange
        var nonExistentId = Guid.NewGuid();

        // Act
        var result = await _sut.GetById(nonExistentId);

        // Assert
        result.Should().BeNull();
    }

    [Fact]
    public async Task Delete_WhenAppointmentExists_ShouldRemoveAppointment()
    {
        // Arrange
        var appointment = new Appointment
        {
            Id = Guid.NewGuid(),
            PatientName = "Bob Williams",
            DoctorName = "Dr. Brown",
            ScheduledAt = DateTimeOffset.UtcNow.AddDays(7),
            DurationMinutes = 60,
            Notes = "Annual checkup"
        };
        await _sut.Create(appointment);

        // Act
        await _sut.Delete(appointment.Id);

        // Assert
        var result = await _sut.GetById(appointment.Id);
        result.Should().BeNull();
    }

    [Fact]
    public async Task Delete_WhenAppointmentDoesNotExist_ShouldNotThrow()
    {
        // Arrange
        var nonExistentId = Guid.NewGuid();

        // Act
        var act = () => _sut.Delete(nonExistentId);

        // Assert
        await act.Should().NotThrowAsync();
    }
}
```

### Required NuGet Packages

```xml
<PackageReference Include="FluentAssertions" Version="6.*" />
<PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.*" />
<PackageReference Include="Npgsql" Version="8.*" />
<PackageReference Include="Testcontainers.PostgreSql" Version="3.*" />
<PackageReference Include="xunit" Version="2.*" />
<PackageReference Include="xunit.runner.visualstudio" Version="2.*" />
```
