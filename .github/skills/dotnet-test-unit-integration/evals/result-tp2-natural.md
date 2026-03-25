# Test Prompt Result

## Metadata
- **Test Prompt:** "How would I write unit integration tests for retrieving a single Appointment by ID and for listing all Appointments in our scheduling module? The GET endpoints are at /api/appointments/{id} and /api/appointments/. Both require the user to be authenticated but the GetAll endpoint is admin-only. We already have AppointmentBuilder, FakeAppointmentRepository, and the validation extensions in place."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-unit-integration`
- **Skill applied:** `dotnet-test-unit-integration`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks about writing **unit integration tests** for GET endpoints in a .NET API. It mentions existing test utilities (AppointmentBuilder, FakeAppointmentRepository, validation extensions) which align perfectly with the ports-and-adapters test infrastructure described in the `dotnet-test-unit-integration` skill. No other skill is a closer match:

- `dotnet-dev-handler` and `dotnet-dev-http-controller` are about production code, not tests.
- `dotnet-test-utils-testdata-builders`, `dotnet-test-utils-testdata-factories`, `dotnet-test-utils-testdoubles-fakes`, and `dotnet-test-utils-validation-methods` are about test utilities — the prompt says those already exist.
- `skill-evals` and `agent-customization` are unrelated to writing application tests.

The `dotnet-test-unit-integration` skill is the clear and only appropriate match.

## Generated Output

### File: `Scheduling.Tests.Unit.Integration/Appointments/Appointment_GetById.cs`

```csharp
using System.Net;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using NSubstitute.ReturnsExtensions;
using Xunit.Abstractions;
using Scheduling.Core.Appointments;
using Scheduling.Tests.Utils;
using Scheduling.Tests.Utils.TestData.Builders;
using Scheduling.Tests.Utils.Validation;

namespace Scheduling.Tests.Unit.Integration.Appointments;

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
        _requestHelper.AuthorizeHttpClient(_givenAppointment.Id);
    }

    [Fact]
    public async Task GetById_Appointment_ReturnsAppointment()
    {
        // Act
        var response = await _requestHelper.GetAsync<Appointment>(_givenAppointment.Id, HttpStatusCode.OK);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).Get(_givenAppointment.Id);

        response.Should().BeEquivalentTo(_givenAppointment);
    }

    [Fact]
    public async Task Get_Appointment_ForUnknownId_ReturnsNotFound()
    {
        // Arrange
        _fixture.FakeAppointmentRepository.Substitute
            .Get(Arg.Any<Guid>())
            .ReturnsNull();

        // Act
        var response = await _requestHelper.GetAsync<ProblemDetails>(_givenAppointment.Id, HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).Get(_givenAppointment.Id);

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
            .DidNotReceive().Get(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Get_Appointment_ReturnsInternalServerError()
    {
        // Arrange
        _fixture.FakeAppointmentRepository.Substitute
            .Get(Arg.Any<Guid>())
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
            .DidNotReceive().Get(Arg.Any<Guid>());
    }
}
```

### File: `Scheduling.Tests.Unit.Integration/Appointments/Appointment_GetAll.cs`

```csharp
using System.Net;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using NSubstitute.ReturnsExtensions;
using Xunit.Abstractions;
using Scheduling.Core.Appointments;
using Scheduling.Tests.Utils;
using Scheduling.Tests.Utils.TestData.Builders;
using Scheduling.Tests.Utils.Validation;

namespace Scheduling.Tests.Unit.Integration.Appointments;

[Collection(ApiCollectionFixture.Identifier)]
public class Appointment_GetAll
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;

    private readonly IEnumerable<Appointment> _givenAppointments;

    public Appointment_GetAll(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;

        _fixture.FakeAppointmentRepository.Initialise();

        _givenAppointments =
        [
            _fixture.FakeAppointmentRepository.Given(AppointmentBuilder.Random.Build()),
            _fixture.FakeAppointmentRepository.Given(AppointmentBuilder.Random.Build())
        ];

        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/appointments/");
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.Admin.ToString());
    }

    [Fact]
    public async Task GetAll_Appointment_ReturnsAppointments()
    {
        // Act
        var response = await _requestHelper.GetAsync<IEnumerable<Appointment>>(HttpStatusCode.OK);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).GetAll();

        response.Should().BeEquivalentTo(_givenAppointments);
    }

    [Fact]
    public async Task GetAll_Appointment_WithoutAppointments_ReturnsEmptyList()
    {
        // Arrange
        _fixture.FakeAppointmentRepository.Substitute
            .GetAll()
            .Returns([]);

        // Act
        var response = await _requestHelper.GetAsync<IEnumerable<Appointment>>(HttpStatusCode.OK);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .Received(1).GetAll();

        response.Should().BeEmpty();
    }

    [Fact]
    public async Task GetAll_Appointment_ThrowsInternalServerError()
    {
        // Arrange
        _fixture.FakeAppointmentRepository.Substitute
            .GetAll()
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.GetAsync(HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task GetAll_Appointment_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();

        // Act
        await _requestHelper.GetAsync(HttpStatusCode.Unauthorized);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().GetAll();
    }

    [Fact]
    public async Task GetAll_Appointment_AsUser_ReturnsForbidden()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient();

        // Act
        await _requestHelper.GetAsync(HttpStatusCode.Forbidden);

        // Assert
        _fixture.FakeAppointmentRepository.Substitute
            .DidNotReceive().GetAll();
    }
}
```
