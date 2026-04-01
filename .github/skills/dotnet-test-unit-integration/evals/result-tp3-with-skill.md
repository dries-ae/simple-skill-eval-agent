# Test Prompt Result

## Metadata
- **Test Prompt:** "Scaffold unit integration tests for deleting an employee in our HrPlatform solution."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-unit-integration`
- **Generated at:** March 26, 2026

## Generated Output

### File: `HrPlatform.Tests.Unit.Integration/Employees/Employee_Delete.cs`

```csharp
using System.Net;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using NSubstitute.ReturnsExtensions;
using Xunit.Abstractions;
using HrPlatform.Core.Employees;
using HrPlatform.Tests.Utils;
using HrPlatform.Tests.Utils.TestData.Builders;
using HrPlatform.Tests.Utils.Validation;

namespace HrPlatform.Tests.Unit.Integration.Employees;

[Collection(ApiCollectionFixture.Identifier)]
public class Employee_Delete
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;

    private readonly Employee _givenEmployee;

    public Employee_Delete(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;

        _fixture.FakeEmployeeRepository.Initialise();

        _givenEmployee = _fixture.FakeEmployeeRepository
            .Given(EmployeeBuilder.Random.Build());

        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/employees/");
        _requestHelper.AuthorizeHttpClient(_givenEmployee.Id, UserRole.Admin.ToString());
    }

    [Fact]
    public async Task Delete_Employee_DeletesEmployee()
    {
        // Act
        await _requestHelper.DeleteAsync(_givenEmployee.Id, HttpStatusCode.NoContent);

        // Assert
        _fixture.FakeEmployeeRepository.Substitute
            .Received(1).Delete(_givenEmployee.Id);
    }

    [Fact]
    public async Task Delete_Employee_ForUnknownId_ReturnsNotFound()
    {
        // Arrange
        var unknownId = Guid.NewGuid();

        _fixture.FakeEmployeeRepository.Substitute
            .Get(unknownId)
            .ReturnsNull();

        // Act
        var response = await _requestHelper.DeleteAsync<ProblemDetails>(unknownId, HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeEmployeeRepository.Substitute
            .Received(1).Get(unknownId);
        _fixture.FakeEmployeeRepository.Substitute
            .DidNotReceive().Delete(Arg.Any<Guid>());

        response.ValidateNotFound(
            "No resource found with provided GUID",
            $"DELETE /api/employees/{unknownId}");
    }

    [Fact]
    public async Task Delete_Employee_ForInvalidId_ReturnsNotFound()
    {
        // Act
        await _requestHelper.DeleteAsync("InvalidId", HttpStatusCode.NotFound);

        // Assert
        _fixture.FakeEmployeeRepository.Substitute
            .DidNotReceive().Delete(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Delete_Employee_RepositoryError_ReturnsInternalServerError()
    {
        // Arrange
        _fixture.FakeEmployeeRepository.Substitute
            .Delete(_givenEmployee.Id)
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.DeleteAsync(_givenEmployee.Id, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task Delete_Employee_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();

        // Act
        await _requestHelper.DeleteAsync(_givenEmployee.Id, HttpStatusCode.Unauthorized);

        // Assert
        _fixture.FakeEmployeeRepository.Substitute
            .DidNotReceive().Delete(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Delete_Employee_AsUser_ReturnsForbidden()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.User.ToString());

        // Act
        await _requestHelper.DeleteAsync(_givenEmployee.Id, HttpStatusCode.Forbidden);

        // Assert
        _fixture.FakeEmployeeRepository.Substitute
            .DidNotReceive().Delete(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Delete_Employee_ForDifferentUser_ReturnsForbidden()
    {
        // Arrange
        var differentUserId = Guid.NewGuid();
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(differentUserId);

        // Act
        var response = await _requestHelper.DeleteAsync<ProblemDetails>(_givenEmployee.Id, HttpStatusCode.Forbidden);

        // Assert
        _fixture.FakeEmployeeRepository.Substitute
            .Received(1).Get(_givenEmployee.Id);

        response.ValidateForbidden(
            "Resource with provided GUID is not accessible for the current user",
            $"DELETE /api/employees/{_givenEmployee.Id}");
    }
}
```
