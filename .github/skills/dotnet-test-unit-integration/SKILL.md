---
name: dotnet-test-unit-integration
description: This agent skill provides guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports. All examples are generic and adaptable to any domain.
---

# Skill Instructions - Unit Integration Tests

## 1. Test Structure & Naming Conventions

### File Organization
- Place tests in a folder structure organized by domain entity: `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs`
- Example: `TodoApi.Tests.Unit.Integration/Profiles/Profile_Create.cs`

### Class Naming
- Pattern: `{Entity}_{HttpAction}` where HttpAction is one of: `Create`, `Get`, `GetAll`, `Patch`, `Put`, `Delete`, ...
- Examples: `Entity_Create`, `Entity_GetById`, `Entity_Patch`, ...
- Always use `[Collection(ApiCollectionFixture.Identifier)]` attribute

### Test Method Naming
- Pattern: `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}`
- Examples:
  - `Post_Entity_CreatesEntity`
  - `Get_Entity_ForUnknownId_ReturnsNotFound`
  - `Patch_Entity_WithInvalidData_ReturnsBadRequest`
  - `Delete_Entity_WithoutAuthentication_ReturnsUnauthorized`


## 2. Test Class Setup

### Constructor Pattern
Every test class must follow this constructor pattern:

```csharp
public class Entity_Action
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;
    
    // Optional: Given data for the test scenario
    private readonly EntityType _givenEntity;

    public Entity_Action(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;
        
        // Initialize all required Fakes
        _fixture.FakeRepository.Initialise();
        _fixture.FakeExternalService.Initialise();
        
        // Optional: Setup given data using Fake.Given()
        _givenEntity = _fixture.FakeRepository
            .Given(EntityBuilder.Random.Build());
        
        // Initialize RequestHelper with base endpoint
        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/entities/");
        
        // Optional: Authorize if endpoint requires authentication
        _requestHelper.AuthorizeHttpClient(_givenEntity.Id, UserRole.User.ToString());
    }
}
```

### Key Setup Elements
1. **ApiFixture**: Provides access to Fakes and HttpClient
2. **ITestOutputHelper**: For diagnostic output (injected by xUnit)
3. **RequestHelper**: Utility for making HTTP requests with validation
4. **Fake Initialization**: Call `.Initialise()` on all Fakes to reset state between tests
5. **Given Data**: Use `Fake.Given()` to pre-populate data needed across tests
6. **Authorization**: Use `RequestHelper.AuthorizeHttpClient()` for authenticated endpoints

## 3. Arrange-Act-Assert Pattern

### Arrange
- Configure Fake behavior using `.Given()` or NSubstitute's `.Returns()`
- Build request DTOs using TestDataBuilders
- Setup mock responses for external dependencies

```csharp
// Given data in repository
var givenEntity = _fixture.FakeRepository
    .Given(EntityBuilder.Random.Build());

// Build request
var request = EntityCreateDtoBuilder.Random
    .With(x => x.PropertyName = "specific value")
    .Build();

// Configure external service mock
_fixture.FakeExternalService.Substitute
    .ValidateData(Arg.Any<string>())
    .Returns(true);
```

### Act
- Always use `RequestHelper` methods to execute HTTP requests
- Specify expected `HttpStatusCode` in the request call
- Use generic type parameter for typed responses

```csharp
// For typed response
var response = await _requestHelper.PostAsync<EntityDto>(request, HttpStatusCode.OK);

// For no typed response (just status validation)
await _requestHelper.PostAsync(request, HttpStatusCode.Created);

// For error responses
var error = await _requestHelper.GetAsync<ProblemDetails>(entityId, HttpStatusCode.NotFound);
```

### Assert
1. **Verify Response**: Use validation extension methods (never raw assertions)
2. **Verify Fake Interactions**: Check calls to repository/service mocks
3. **Verify State**: Get entity from Fake and validate its state

```csharp
// Verify response content
response.ValidateContent(expectedEntity);

// Verify repository interactions
_fixture.FakeRepository.Substitute
    .Received(1).Create(Arg.Is<Entity>(x => x.ValidateContent(request)));

// Verify state in fake repository
var createdEntity = _fixture.FakeRepository.Get(response.Id);
createdEntity.ValidateContent(request);

// Verify service was NOT called
_fixture.FakeExternalService.Substitute
    .DidNotReceive().SomeMethod(Arg.Any<string>());
```


## 4. Test Utilities & Dependencies

### Required Test Utils
Unit Integration tests depend on several Test Util components. If missing, generate them using the appropriate skills:

1. **TestDataBuilders**: Generate using `[[dotnet-test-testutils-testdata-builders]]` skill
   - Pattern: `{Entity}Builder`, `{Entity}CreateDtoBuilder`, `{Entity}PatchDtoBuilder`
   - Usage: `.Random.With(x => x.Property = value).Build()`

2. **Fakes**: Generate using `[[dotnet-test-testutils-testdoubles-fakes]]` skill
   - Pattern: `Fake{PortName}` (e.g., `FakeEntityRepository`, `FakeExternalService`)
   - Must implement: `Initialise()`, `Given()`, `Get()` methods
   - Expose: `Substitute` property (NSubstitute mock), collection property for data

3. **Validation Extensions**: Generate using `[[dotnet-test-testutils-validation]]` skill
   - Pattern: `{Type}ValidationExtensions` with `ValidateContent()`, `ValidateBadRequest()`, etc.
   - Usage: `entity.ValidateContent(dto)` - returns bool for use in `Arg.Is<T>()`

4. **RequestHelper**: Pre-existing utility for HTTP operations
   - Methods: `GetAsync<T>()`, `PostAsync<T>()`, `PatchAsync<T>()`, `PutAsync<T>()`, `DeleteAsync<T>()`
   - Features: `AuthorizeHttpClient()`, `RemoveAuthorization()`

### Usage Principle
- **Always use Test Utils** - never write inline validation or data creation
- **Generate missing utils** - if a builder, fake, or validation doesn't exist, generate it first
- **Follow established patterns** - maintain consistency across all test utils 



## 5. Complete Test Examples

### Example 1: POST (Create) - Comprehensive Test Suite

```csharp
namespace ExampleApi.Tests.Unit.Integration.Entity

[Collection(ApiCollectionFixture.Identifier)]
public class Entity_Create
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;

    public Entity_Create(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;
        
        _fixture.FakeEntityRepository.Initialise();
        _fixture.FakeValidationService.Initialise();
        
        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/entities/");
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.Admin.ToString());
    }

    [Fact]
    public async Task Post_Entity_CreatesEntity()
    {
        // Arrange
        var request = EntityCreateDtoBuilder.Random.Build();
        
        // Act
        var response = await _requestHelper.PostAsync<Entity>(request, HttpStatusCode.OK);

        // Assert
        var createdEntity = _fixture.FakeEntityRepository.Get(response.Id);
        
        await _fixture.FakeValidationService.Substitute
            .Received(1).ValidateData(request.SomeProperty);
        _fixture.FakeEntityRepository.Substitute
            .Received(1).Create(Arg.Is<Entity>(x => x.ValidateContent(request)));
        
        response.Should().BeEquivalentTo(createdEntity);
    }

    [Fact]
    public async Task Post_Entity_WithoutRequiredProperties_ReturnsBadRequest()
    {
        // Arrange
        var request = new {};
        
        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);
        
        // Assert
        _fixture.FakeEntityRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Entity>());

        response.ValidateContains("PropertyName", "The PropertyName field is required.");
    }

    [Fact]
    public async Task Post_Entity_WithInvalidData_ReturnsBadRequest()
    {
        // Arrange
        var request = EntityCreateDtoBuilder.Random.Build();
        
        _fixture.FakeValidationService.Substitute
            .ValidateData(Arg.Any<string>())
            .Returns(false);
        
        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(request, HttpStatusCode.BadRequest);

        // Assert
        await _fixture.FakeValidationService.Substitute
            .Received(1).ValidateData(request.SomeProperty);
        _fixture.FakeEntityRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Entity>());

        response.ValidateBadRequest($"Invalid data - {request.SomeProperty}");
    }

    [Fact]
    public async Task Post_Entity_RepositoryError_ReturnsInternalServerError()
    {
        // Arrange
        var request = EntityCreateDtoBuilder.Random.Build();
        
        _fixture.FakeEntityRepository.Substitute
            .Create(Arg.Any<Entity>())
            .Throws(new Exception("Database error"));
        
        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task Post_Entity_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        var request = EntityCreateDtoBuilder.Random.Build();
        
        // Act
        await _requestHelper.PostAsync(request, HttpStatusCode.Unauthorized);
        
        // Assert
        _fixture.FakeEntityRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Entity>());
    }
}
```

### Example 2: GET by ID - Comprehensive Test Suite

```csharp
[Collection(ApiCollectionFixture.Identifier)]
public class Entity_GetById
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;
    
    private readonly Entity _givenEntity;

    public Entity_GetById(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;
        
        _fixture.FakeEntityRepository.Initialise();
        
        _givenEntity = _fixture.FakeEntityRepository
            .Given(EntityBuilder.Random.Build());
        
        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/entities/");
        _requestHelper.AuthorizeHttpClient(_givenEntity.OwnerId);
    }

    [Fact]
    public async Task GetById_Entity_ReturnsEntity()
    {
        // Act
        var response = await _requestHelper.GetAsync<Entity>(_givenEntity.Id, HttpStatusCode.OK);
        
        // Assert
        _fixture.FakeEntityRepository.Substitute
            .Received(1).Get(_givenEntity.Id);
        
        response.Should().BeEquivalentTo(_givenEntity);
    }

    [Fact]
    public async Task Get_Entity_ForUnknownId_ReturnsNotFound()
    {
        // Arrange
        _fixture.FakeEntityRepository.Substitute
            .Get(Arg.Any<Guid>())
            .ReturnsNull();
        
        // Act
        var response = await _requestHelper.GetAsync<ProblemDetails>(_givenEntity.Id, HttpStatusCode.NotFound);
        
        // Assert
        _fixture.FakeEntityRepository.Substitute
            .Received(1).Get(_givenEntity.Id);
        
        response.ValidateNotFound(
            "No resource found with provided GUID",
            $"GET /api/entities/{_givenEntity.Id}");
    }

    [Fact]
    public async Task Get_Entity_ForInvalidId_ReturnsNotFound()
    {
        // Act
        await _requestHelper.GetAsync("InvalidId", HttpStatusCode.NotFound);
        
        // Assert - repository should not be called for invalid GUID format
        _fixture.FakeEntityRepository.Substitute
            .DidNotReceive().Get(Arg.Any<Guid>());
    }

    [Fact]
    public async Task Get_Entity_ReturnsInternalServerError()
    {
        // Arrange
        _fixture.FakeEntityRepository.Substitute
            .Get(Arg.Any<Guid>())
            .Throws(new Exception("Database error"));
        
        // Act
        await _requestHelper.GetAsync(_givenEntity.Id, HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task GetById_Entity_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        
        // Act
        await _requestHelper.GetAsync(_givenEntity.Id, HttpStatusCode.Unauthorized);
        
        // Assert
        _fixture.FakeEntityRepository.Substitute
            .DidNotReceive().Get(Arg.Any<Guid>());
    }

    [Fact]
    public async Task GetById_Entity_ForDifferentUser_ReturnsForbidden()
    {
        // Arrange
        var differentUserId = Guid.NewGuid();
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(differentUserId);
        
        // Act
        var response = await _requestHelper.GetAsync<ProblemDetails>(_givenEntity.Id, HttpStatusCode.Forbidden);
        
        // Assert
        _fixture.FakeEntityRepository.Substitute
            .Received(1).Get(_givenEntity.Id);
        
        response.ValidateForbidden(
            "Resource with provided GUID is not accessible for the current user",
            $"GET /api/entities/{_givenEntity.Id}");
    }
}
```

### Example 3: GET All (Collection) - Comprehensive Test Suite

```csharp
[Collection(ApiCollectionFixture.Identifier)]
public class Entity_GetAll
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;
    
    private readonly IEnumerable<Entity> _givenEntities;

    public Entity_GetAll(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;
        
        _fixture.FakeEntityRepository.Initialise();
        
        _givenEntities = 
        [
            _fixture.FakeEntityRepository.Given(EntityBuilder.Random.Build()),
            _fixture.FakeEntityRepository.Given(EntityBuilder.Random.Build())
        ];
        
        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/entities/");
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.Admin.ToString());
    }

    [Fact]
    public async Task GetAll_Entity_ReturnsEntities()
    {
        // Act
        var response = await _requestHelper.GetAsync<IEnumerable<Entity>>(HttpStatusCode.OK);
        
        // Assert
        _fixture.FakeEntityRepository.Substitute
            .Received(1).GetAll();
        
        response.Should().BeEquivalentTo(_givenEntities);
    }

    [Fact]
    public async Task GetAll_Entity_WithoutEntities_ReturnsEmptyList()
    {
        // Arrange
        _fixture.FakeEntityRepository.Substitute
            .GetAll()
            .Returns([]);
        
        // Act
        var response = await _requestHelper.GetAsync<IEnumerable<Entity>>(HttpStatusCode.OK);
        
        // Assert
        _fixture.FakeEntityRepository.Substitute
            .Received(1).GetAll();
        
        response.Should().BeEmpty();
    }

    [Fact]
    public async Task GetAll_Entity_ThrowsInternalServerError()
    {
        // Arrange
        _fixture.FakeEntityRepository.Substitute
            .GetAll()
            .Throws(new Exception("Database error"));

        // Act
        await _requestHelper.GetAsync(HttpStatusCode.InternalServerError);
    }

    [Fact]
    public async Task GetAll_Entity_WithoutAuthentication_ReturnsUnauthorized()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        
        // Act
        await _requestHelper.GetAsync(HttpStatusCode.Unauthorized);
        
        // Assert
        _fixture.FakeEntityRepository.Substitute
            .DidNotReceive().GetAll();
    }

    [Fact]
    public async Task GetAll_Entity_AsUser_ReturnsForbidden()
    {
        // Arrange - change from Admin to regular User
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient();
        
        // Act
        await _requestHelper.GetAsync(HttpStatusCode.Forbidden);
        
        // Assert
        _fixture.FakeEntityRepository.Substitute
            .DidNotReceive().GetAll();
    }
}
```

## 6. Common Test Scenarios

### Authentication & Authorization Tests
Always include these security-related tests:
- `WithoutAuthentication_ReturnsUnauthorized` - No auth token provided
- `AsUser_ReturnsForbidden` - Authenticated but insufficient role
- `AsAdmin_Succeeds` - Admin role can access
- `ForDifferentUser_ReturnsForbidden` - User accessing another user's resource

### Validation Tests
Include tests for data validation:
- `WithoutRequiredProperties_ReturnsBadRequest` - Missing required fields
- `WithInvalidData_ReturnsBadRequest` - Invalid field values
- `WithInvalidFormat_ReturnsBadRequest` - Wrong data format (e.g., invalid email)

### Error Handling Tests
Include tests for error scenarios:
- `RepositoryError_ReturnsInternalServerError` - Database failures
- `ExternalServiceError_ReturnsInternalServerError` - Third-party service failures

### Edge Cases
Include tests for boundary conditions:
- `ForUnknownId_ReturnsNotFound` - Resource doesn't exist
- `ForInvalidId_ReturnsBadRequest` - Malformed ID
- `WithoutOptionalFields_Succeeds` - Optional fields can be omitted
- `WithEmptyCollection_ReturnsEmptyList` - No data scenario

## 7. Best Practices

### Test Organization
- Group tests by HTTP method (Create, Get, Patch, Put, Delete)
- Order tests: happy path first, then alternative, and error cases
- Use descriptive test names that explain what's being tested

### Test Data
- Use `TestDataBuilders` with `.Random` for generating test data
- Use `.With()` to override specific properties when needed
- Store shared "given" data as class fields when used across multiple tests

### Assertions
- **Always** use validation extension methods (e.g., `ValidateContent()`, `ValidateBadRequest()`)
- **Never** use FluentAssertions directly in test methods (except for `.BeEquivalentTo()`)
- Verify both response content AND repository/service interactions

### Fake Management
- Call `.Initialise()` on all Fakes in the constructor
- Use `.Given()` to pre-populate data for tests
- Use `.Substitute` property to configure NSubstitute behavior
- Use `.Get()` to retrieve entities from the Fake's in-memory store

### Request Helper Usage
- Always specify the expected `HttpStatusCode`
- Use generic type parameter `<T>` for typed responses
- Use `RemoveAuthorization()` and `AuthorizeHttpClient()` to test different auth scenarios

### Coverage Goals
Aim to cover these scenarios for each endpoint:
1. Happy path (successful operation)
2. Not found (resource doesn't exist)
3. Bad request (validation failures)
4. Unauthorized (no authentication)
5. Forbidden (insufficient permissions)
6. Internal server error (system failures)

## 8. Required Using Statements

Always include these using statements at the top of test files:

```csharp
using System.Net;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using NSubstitute.ReturnsExtensions;
using Xunit.Abstractions;
using {YourProject}.Core.{Domain};
using {YourProject}.Tests.Utils;
using {YourProject}.Tests.Utils.TestData.Builders;
using {YourProject}.Tests.Utils.Validation;
```

---

**Use these instructions and examples as a comprehensive template for generating Unit Integration Tests for any entity in a ports and adapters architecture. The patterns are generic and can be applied across different domains and applications.**

---
*Generated on 2026-02-12*