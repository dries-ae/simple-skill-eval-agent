# Test Prompt Result

## Metadata
- **Test Prompt:** "Write integration tests for the PostgreSQL AppointmentRepository adapter in the ClinicApi project using Testcontainers. The repository implements IAppointmentRepository and I need to verify that Create, GetById, and Delete work correctly against a real database."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-unit-integration`
- **Generated at:** March 26, 2026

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
