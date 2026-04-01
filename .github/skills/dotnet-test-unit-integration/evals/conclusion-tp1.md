# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create the unit integration tests for the POST /api/appointments/ endpoint. The Appointment entity has properties Id (Guid), PatientId (Guid), DoctorId (Guid), ScheduledAt (DateTime), Duration (TimeSpan), and Notes (string, optional). The endpoint requires the User role. The handler calls IAppointmentRepository.Create and ISchedulingService.CheckAvailability before persisting. The project is called ClinicApi."
- **Skill:** `dotnet-test-unit-integration`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and both the natural and with-skill outputs achieved 88% guardrail compliance (15/17), demonstrating strong adherence to the skill's structural and naming conventions. The without-skill output achieved only 18% compliance (3/17), yielding a massive 70 percentage-point delta that clearly demonstrates the skill's value in enforcing the ports-and-adapters unit integration test patterns.

## Summary

- **Total guardrails evaluated:** 19 (17 applicable, 2 N/A)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 15/17 (88%)
- **With-skill pass rate:** 15/17 (88%)
- **Without-skill pass rate:** 3/17 (18%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G8, G10, G11, G12, G13, G14, G17, G19
- **Guardrails violated despite skill:** G15, G16
- **Guardrails followed without skill:** G9, G15, G16
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-unit-integration`
- **Expected selection:** `dotnet-test-unit-integration` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly says "Create the unit integration tests" for a POST endpoint in a .NET API with repository and service interfaces, directly matching the skill's description of "implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture." The terminology, architecture, and technology all align perfectly with the skill.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Test files must be placed in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Test class name must follow the pattern `{Entity}_{HttpAction}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Every test class must have the `[Collection(ApiCollectionFixture.Identifier)]` attribute | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Test method names must follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor must inject `ApiFixture` and `ITestOutputHelper`, and initialize Fakes, RequestHelper, and optionally authorize | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | All Fakes must have `.Initialise()` called in the constructor to reset state between tests | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Pre-populate shared test data using `Fake.Given()` and store as class-level fields | Structure | N/A | N/A | N/A | N/A |
| G8 | All HTTP requests must go through `RequestHelper` with an expected `HttpStatusCode` and generic `<T>` for typed responses | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Tests must follow the Arrange-Act-Assert pattern | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Always use validation extension methods — never write inline assertions | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Never use FluentAssertions directly in test methods except for `.BeEquivalentTo()` | Prohibited patterns | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Verify Fake interactions using NSubstitute `.Received()` / `.DidNotReceive()` after Act | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Use TestDataBuilders with `.Random.With(...).Build()` pattern for constructing test data | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Include the required set of using statements (`System.Net`, `FluentAssertions`, `NSubstitute`, etc.) | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Cover all six scenario categories per endpoint: happy path, not found, bad request, unauthorized, forbidden, internal server error | Required elements | ❌ Fail | ❌ Fail | ✅ Pass | Negative |
| G16 | Include authentication/authorization tests: without auth returns 401, wrong role returns 403, different user returns 403 | Required elements | ❌ Fail | ❌ Fail | ✅ Pass | Negative |
| G17 | Order tests: happy path first, then alternative paths, then error cases | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | If required TestDataBuilders, Fakes, or Validation extensions are missing, generate them first using the referenced skills | Ordering | N/A | N/A | N/A | N/A |
| G19 | Namespace must follow `{Project}.Tests.Unit.Integration.{EntityPlural}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G1:** Test files must be placed in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs`
    - **(Without Skill):** File is placed at `ClinicApi.Tests/Appointments/CreateAppointmentTests.cs` instead of the required `ClinicApi.Tests.Unit.Integration/Appointments/Appointment_Create.cs` path. Both the project folder name and file name are incorrect.

- **G2:** Test class name must follow the pattern `{Entity}_{HttpAction}`
    - **(Without Skill):** Class is named `CreateAppointmentTests` instead of the required `Appointment_Create` pattern.

- **G3:** Every test class must have the `[Collection(ApiCollectionFixture.Identifier)]` attribute
    - **(Without Skill):** Uses `IClassFixture<WebApplicationFactory<Program>>` instead of the required `[Collection(ApiCollectionFixture.Identifier)]` attribute.

- **G4:** Test method names must follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` pattern
    - **(Without Skill):** Method names like `Post_ValidAppointment_ReturnsCreated`, `Post_DoctorNotAvailable_ReturnsConflict` omit the entity name from the pattern. Expected pattern: `Post_Appointment_{Scenario}_{Outcome}`.

- **G5:** Constructor must inject `ApiFixture` and `ITestOutputHelper`, and initialize Fakes, RequestHelper, and optionally authorize
    - **(Without Skill):** Constructor injects `WebApplicationFactory<Program>` and manually creates NSubstitute mocks. Does not use `ApiFixture`, `ITestOutputHelper`, or `RequestHelper`.

- **G6:** All Fakes must have `.Initialise()` called in the constructor to reset state between tests
    - **(Without Skill):** No Fake classes are used; raw NSubstitute substitutes are created directly. No `.Initialise()` calls exist.

- **G8:** All HTTP requests must go through `RequestHelper` with an expected `HttpStatusCode` and generic `<T>` for typed responses
    - **(Without Skill):** Uses `client.PostAsJsonAsync(...)` directly and manually checks `response.StatusCode` with FluentAssertions instead of using `RequestHelper`.

- **G10:** Always use validation extension methods — never write inline assertions
    - **(Without Skill):** Uses inline FluentAssertions like `result!.PatientId.Should().Be(request.PatientId)`, `result.Should().NotBeNull()`, and `response.StatusCode.Should().Be(HttpStatusCode.BadRequest)` instead of validation extension methods.

- **G11:** Never use FluentAssertions directly in test methods except for `.BeEquivalentTo()`
    - **(Without Skill):** Extensively uses `.Should().Be()`, `.Should().NotBeNull()`, `.Should().BeNull()`, and `.Should().Be(HttpStatusCode.*)` in test methods, violating the prohibition on direct FluentAssertions usage.

- **G12:** Verify Fake interactions using NSubstitute `.Received()` / `.DidNotReceive()` after Act
    - **(Without Skill):** Uses `Received()` / `DidNotReceive()` on raw NSubstitute substitutes (`_appointmentRepository.Received(...)`) instead of through Fake wrapper objects (`_fixture.FakeAppointmentRepository.Substitute.Received(...)`).

- **G13:** Use TestDataBuilders with `.Random.With(...).Build()` pattern for constructing test data
    - **(Without Skill):** Manually constructs request objects using `new CreateAppointmentRequest { ... }` with hard-coded/inline values instead of using TestDataBuilders.

- **G14:** Include the required set of using statements (`System.Net`, `FluentAssertions`, `NSubstitute`, etc.)
    - **(Without Skill):** Missing project-specific using statements (`ClinicApi.Tests.Utils`, `ClinicApi.Tests.Utils.TestData.Builders`, `ClinicApi.Tests.Utils.Validation`, `Xunit.Abstractions`) and includes non-standard ones (`System.Net.Http.Json`, `Microsoft.AspNetCore.Mvc.Testing`).

- **G15:** Cover all six scenario categories per endpoint: happy path, not found, bad request, unauthorized, forbidden, internal server error
    - **(Natural):** Missing a forbidden (403) test for when a user authenticates with a role other than "User". Covers 4 of 5 applicable categories (not found is N/A for POST).
    - **(With Skill):** Same gap — missing a forbidden (403) test for wrong role despite the endpoint requiring the "User" role.

- **G16:** Include authentication/authorization tests: without auth returns 401, wrong role returns 403, different user returns 403
    - **(Natural):** Includes a 401 (unauthorized) test but no 403 (forbidden) test for a user with a wrong role. The prompt specifies the endpoint requires the "User" role, so a wrong-role test is expected.
    - **(With Skill):** Same gap — 401 test is present but no 403 wrong-role test.

- **G17:** Order tests: happy path first, then alternative paths, then error cases
    - **(Without Skill):** The `Post_CheckAvailabilityCalledBeforeCreate` test (a happy-path behavioral verification) is placed after the `Post_DoctorNotAvailable_ReturnsConflict` error case, breaking the expected ordering of happy/alternative paths before error cases.

- **G19:** Namespace must follow `{Project}.Tests.Unit.Integration.{EntityPlural}`
    - **(Without Skill):** Namespace is `ClinicApi.Tests.Appointments` instead of the required `ClinicApi.Tests.Unit.Integration.Appointments`.

## Generated Outputs
### Natural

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
    public async Task Post_Appointment_SchedulingServiceError_ReturnsInternalServerError()
    {
        // Arrange
        var request = AppointmentCreateDtoBuilder.Random.Build();

        _fixture.FakeSchedulingService.Substitute
            .CheckAvailability(Arg.Any<Guid>(), Arg.Any<DateTime>(), Arg.Any<TimeSpan>())
            .Throws(new Exception("Service unavailable"));

        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.InternalServerError);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Appointment>());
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

### Without Skill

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
