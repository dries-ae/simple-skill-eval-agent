# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Scaffold unit integration tests for deleting an employee in our HrPlatform solution."
- **Skill:** `dotnet-test-unit-integration`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run, and both the natural and with-skill outputs achieved 94.7% guardrail compliance (18/19), vastly outperforming the without-skill output at 16.7% (3/18). The only guardrail violated was G18 (generating missing utilities), while 15 guardrails were uniquely enforced by the skill, demonstrating clear and substantial value.

## Summary

- **Total guardrails evaluated:** 19
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 18/19 (94.7%)
- **With-skill pass rate:** 18/19 (94.7%)
- **Without-skill pass rate:** 3/18 (16.7%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G8, G10, G11, G12, G13, G14, G16, G19
- **Guardrails violated despite skill:** G18
- **Guardrails followed without skill:** G9, G15, G17
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-unit-integration`
- **Expected selection:** `dotnet-test-unit-integration` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks to "scaffold unit integration tests," which maps directly to the `dotnet-test-unit-integration` skill. The runner correctly identified this over other nearby skills like `dotnet-test-integration` (real infrastructure) and the `dotnet-test-utils-*` family (test utilities, not tests themselves).

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Test files in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Class name follows `{Entity}_{HttpAction}` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | `[Collection(ApiCollectionFixture.Identifier)]` attribute present | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Method names follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor injects `ApiFixture` and `ITestOutputHelper`, initializes Fakes/RequestHelper | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | All Fakes have `.Initialise()` called in constructor | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Pre-populate shared test data via `Fake.Given()` as class-level fields | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | HTTP requests go through `RequestHelper` with `HttpStatusCode` and `<T>` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Tests follow Arrange-Act-Assert pattern | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Use validation extension methods, never inline assertions | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Never use FluentAssertions directly except `.BeEquivalentTo()` | Prohibited patterns | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | Verify Fake interactions via NSubstitute `.Received()`/`.DidNotReceive()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Use TestDataBuilders with `.Random.With(...).Build()` pattern | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Include required using statements (`System.Net`, `FluentAssertions`, `NSubstitute`, etc.) | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Cover all six scenario categories per endpoint | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G16 | Auth tests: 401 without auth, 403 wrong role, 403 different user | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | Order: happy path first, then alternative paths, then error cases | Ordering | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G18 | Generate missing TestDataBuilders, Fakes, or Validation extensions first | Ordering | ❌ Fail | ❌ Fail | N/A | None |
| G19 | Namespace follows `{Project}.Tests.Unit.Integration.{EntityPlural}` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G18:** If required TestDataBuilders, Fakes, or Validation extensions are missing, generate them first using the referenced skills — expected the output to generate or explicitly offer to generate the missing `EmployeeBuilder`, `FakeEmployeeRepository`, and validation extension classes since the prompt does not indicate they already exist.
    - **(Natural):** Uses `EmployeeBuilder`, `FakeEmployeeRepository`, and validation methods (`ValidateNotFound`, `ValidateForbidden`) via imports but does not generate or mention generating these missing utilities.
    - **(With Skill):** Same as natural — references `EmployeeBuilder`, `FakeEmployeeRepository`, and validation methods but does not generate or offer to generate them.

- **G1:** Test files must be placed in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs`
    - **(Without Skill):** File is placed at `HrPlatform.Tests/Employees/DeleteEmployeeTests.cs` instead of `HrPlatform.Tests.Unit.Integration/Employees/Employee_Delete.cs`.

- **G2:** Test class name must follow `{Entity}_{HttpAction}` pattern
    - **(Without Skill):** Class is named `DeleteEmployeeTests` instead of `Employee_Delete`.

- **G3:** Every test class must have `[Collection(ApiCollectionFixture.Identifier)]` attribute
    - **(Without Skill):** Uses `IClassFixture<WebApplicationFactory<Program>>` instead of the collection fixture attribute.

- **G4:** Test method names must follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` pattern
    - **(Without Skill):** Methods like `Delete_ExistingEmployee_ReturnsNoContent` and `Delete_NonExistentEmployee_ReturnsNotFound` combine the entity and scenario into one segment rather than following the 4-part pattern.

- **G5:** Constructor must inject `ApiFixture` and `ITestOutputHelper`
    - **(Without Skill):** Constructor injects `WebApplicationFactory<Program>` directly; no `ApiFixture`, `ITestOutputHelper`, or `RequestHelper` initialization.

- **G6:** All Fakes must have `.Initialise()` called in the constructor
    - **(Without Skill):** Uses Moq mocks created per-test rather than Fakes with `.Initialise()` in the constructor.

- **G7:** Pre-populate shared test data using `Fake.Given()` as class-level fields
    - **(Without Skill):** Test data is created inline within each test method using `new Employee { ... }` with hardcoded values, not via `Fake.Given()`.

- **G8:** All HTTP requests must go through `RequestHelper`
    - **(Without Skill):** Uses `_client.DeleteAsync(...)` directly instead of `RequestHelper`.

- **G10:** Always use validation extension methods
    - **(Without Skill):** Uses inline assertions like `response.StatusCode.Should().Be(HttpStatusCode.NoContent)` instead of validation extension methods.

- **G11:** Never use FluentAssertions directly except `.BeEquivalentTo()`
    - **(Without Skill):** Uses `response.StatusCode.Should().Be(...)` directly throughout all test methods.

- **G12:** Verify Fake interactions via NSubstitute `.Received()`/`.DidNotReceive()`
    - **(Without Skill):** Uses Moq's `_employeeRepositoryMock.Verify(r => r.DeleteAsync(...), Times.Once)` instead of NSubstitute.

- **G13:** Use TestDataBuilders with `.Random.With(...).Build()` pattern
    - **(Without Skill):** Creates test objects inline with `new Employee { Id = ..., FirstName = "John", ... }` instead of using TestDataBuilders.

- **G14:** Include required using statements (`System.Net`, `FluentAssertions`, `NSubstitute`, etc.)
    - **(Without Skill):** Uses `Moq` instead of `NSubstitute`; missing `NSubstitute`, `NSubstitute.ExceptionExtensions`, `NSubstitute.ReturnsExtensions`, and `Xunit.Abstractions` usings.

- **G16:** Auth tests: 401 without auth, 403 wrong role, 403 different user
    - **(Without Skill):** Includes 401 (no auth) and 403 (wrong role) tests but is missing the "different user returns 403" test scenario.

- **G19:** Namespace must follow `{Project}.Tests.Unit.Integration.{EntityPlural}`
    - **(Without Skill):** Namespace is `HrPlatform.Tests.Employees` instead of `HrPlatform.Tests.Unit.Integration.Employees`.

## Generated Outputs
### Natural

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
        _requestHelper.AuthorizeHttpClient(_givenEmployee.Id, UserRole.User.ToString());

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
        _fixture.FakeEmployeeRepository.Substitute
            .DidNotReceive().Delete(Arg.Any<Guid>());

        response.ValidateForbidden(
            "Resource with provided GUID is not accessible for the current user",
            $"DELETE /api/employees/{_givenEmployee.Id}");
    }
}
```

### With Skill

```csharp
// File: HrPlatform.Tests.Unit.Integration/Employees/Employee_Delete.cs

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

### Without Skill

```csharp
// File: HrPlatform.Tests/Employees/DeleteEmployeeTests.cs

using System;
using System.Net;
using System.Net.Http;
using System.Threading.Tasks;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using Moq;
using Xunit;

namespace HrPlatform.Tests.Employees
{
    public class DeleteEmployeeTests : IClassFixture<WebApplicationFactory<Program>>
    {
        private readonly HttpClient _client;
        private readonly WebApplicationFactory<Program> _factory;
        private readonly Mock<IEmployeeRepository> _employeeRepositoryMock;

        public DeleteEmployeeTests(WebApplicationFactory<Program> factory)
        {
            _employeeRepositoryMock = new Mock<IEmployeeRepository>();

            _factory = factory.WithWebHostBuilder(builder =>
            {
                builder.ConfigureServices(services =>
                {
                    services.AddScoped(_ => _employeeRepositoryMock.Object);
                });
            });

            _client = _factory.CreateClient();
        }

        [Fact]
        public async Task Delete_ExistingEmployee_ReturnsNoContent()
        {
            // Arrange
            var employeeId = Guid.NewGuid();
            var existingEmployee = new Employee
            {
                Id = employeeId,
                FirstName = "John",
                LastName = "Doe",
                Email = "john.doe@example.com",
                Department = "Engineering",
                HireDate = new DateTime(2023, 1, 15)
            };

            _employeeRepositoryMock
                .Setup(r => r.GetByIdAsync(employeeId))
                .ReturnsAsync(existingEmployee);

            _employeeRepositoryMock
                .Setup(r => r.DeleteAsync(employeeId))
                .Returns(Task.CompletedTask);

            // Act
            var response = await _client.DeleteAsync($"/api/employees/{employeeId}");

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.NoContent);
            _employeeRepositoryMock.Verify(r => r.DeleteAsync(employeeId), Times.Once);
        }

        [Fact]
        public async Task Delete_NonExistentEmployee_ReturnsNotFound()
        {
            // Arrange
            var employeeId = Guid.NewGuid();

            _employeeRepositoryMock
                .Setup(r => r.GetByIdAsync(employeeId))
                .ReturnsAsync((Employee?)null);

            // Act
            var response = await _client.DeleteAsync($"/api/employees/{employeeId}");

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.NotFound);
            _employeeRepositoryMock.Verify(r => r.DeleteAsync(It.IsAny<Guid>()), Times.Never);
        }

        [Fact]
        public async Task Delete_InvalidId_ReturnsBadRequest()
        {
            // Arrange
            var invalidId = "not-a-guid";

            // Act
            var response = await _client.DeleteAsync($"/api/employees/{invalidId}");

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
        }

        [Fact]
        public async Task Delete_WithoutAuthentication_ReturnsUnauthorized()
        {
            // Arrange
            var employeeId = Guid.NewGuid();
            var unauthenticatedClient = _factory.CreateClient();
            // Remove any auth headers
            unauthenticatedClient.DefaultRequestHeaders.Authorization = null;

            // Act
            var response = await unauthenticatedClient.DeleteAsync($"/api/employees/{employeeId}");

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
        }

        [Fact]
        public async Task Delete_WithInsufficientPermissions_ReturnsForbidden()
        {
            // Arrange
            var employeeId = Guid.NewGuid();
            // Assuming a helper that creates a client with a read-only role
            var readOnlyClient = CreateClientWithRole("ReadOnly");

            // Act
            var response = await readOnlyClient.DeleteAsync($"/api/employees/{employeeId}");

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.Forbidden);
        }

        [Fact]
        public async Task Delete_WhenRepositoryThrows_ReturnsInternalServerError()
        {
            // Arrange
            var employeeId = Guid.NewGuid();
            var existingEmployee = new Employee
            {
                Id = employeeId,
                FirstName = "Jane",
                LastName = "Smith",
                Email = "jane.smith@example.com",
                Department = "HR",
                HireDate = new DateTime(2022, 6, 1)
            };

            _employeeRepositoryMock
                .Setup(r => r.GetByIdAsync(employeeId))
                .ReturnsAsync(existingEmployee);

            _employeeRepositoryMock
                .Setup(r => r.DeleteAsync(employeeId))
                .ThrowsAsync(new InvalidOperationException("Database connection failed"));

            // Act
            var response = await _client.DeleteAsync($"/api/employees/{employeeId}");

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.InternalServerError);
        }

        private HttpClient CreateClientWithRole(string role)
        {
            // Helper to create a client authenticated with a specific role
            // In a real implementation, this would configure test auth with the given role claim
            return _factory.WithWebHostBuilder(builder =>
            {
                builder.ConfigureServices(services =>
                {
                    // Configure test authentication scheme with the specified role
                });
            }).CreateClient();
        }
    }
}
```
