---
name: dotnet-dev-http-controller
description: This agent skill provides guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package. Guidelines in this skill follow the ports and adapters architecture pattern. 
---

# Skill Instructions

## Generating HTTP Controllers (Ports & Adapters Architecture)

### Controller Structure
- Use `[ApiController]` and `[Route]` attributes on the controller class.
- Place controllers in `Adapters/HttpControllers/{Domain}` folder structure.
- Name controllers as `{Domain}ApiController` (e.g., `ProfilesApiController`, `GroupActivityApiController`).
- Controllers should inherit from `ControllerBase`.
- Apply `[Authorize]` at the class level for default authentication.
- Add `[Produces("application/json")]` to specify JSON response format.

### Dependency Injection
- Inject handler interfaces (ports) via **primary constructor parameters**.
- Use the concise primary constructor syntax: `public class MyController(IHandler handler) : ControllerBase`.
- Handler interfaces should reside in the `Core.{Domain}.Handlers` namespace.
- Name handler interfaces as `I{Domain}{Action}Handler` (e.g., `IProfileCreateHandler`, `ITodoItemGetByIdHandler`).

### DTO Usage
- Accept and return DTOs (Data Transfer Objects) for all endpoints.
- DTOs should be defined in the Core layer alongside handlers.
- Use extension methods for mapping between domain entities and DTOs.
- Common DTO naming patterns:
  - `{Domain}CreateDto` - for POST requests
  - `{Domain}PatchDto` - for PATCH requests
  - `{Domain}PutDto` - for PUT requests
  - `{Domain}DetailsViewDto` or `{Domain}DetailsDto` - for response data
- **Never expose domain models directly in API responses.**

### Routing & Authorization
- Use `[Route("{domain}")]` for base path (e.g., `[Route("profiles")]`, `[Route("todoitems")]`).
- Use `[HttpGet]`, `[HttpPost]`, `[HttpPatch]`, `[HttpPut]`, `[HttpDelete]` for endpoints.
- Apply `[Authorize(Roles = nameof(UserRole.Admin))]` for admin-only endpoints.
- Resource IDs should use route constraints: `[HttpGet("{resourceId:Guid}")]`.

### Response Types Documentation
- Use `[ProducesResponseType]` to document all possible HTTP status codes.
- Return `ActionResult<T>` for typed responses.
- Common status codes to document:
  - `200 OK` - Success
  - `400 BadRequest` - Validation errors
  - `401 Unauthorized` - Authentication required
  - `403 Forbidden` - Insufficient permissions
  - `404 NotFound` - Resource not found
  - `500 InternalServerError` - Server errors

### Separation of Concerns
- Controllers must **not contain business logic**.
- Delegate all business operations to injected handler interfaces.
- Controllers are responsible only for:
  1. Extracting the current user from the request
  2. Calling the appropriate handler
  3. Mapping the result to a DTO
  4. Returning the appropriate HTTP response

### User Context Extraction
- Extract the current user using: `var currentUser = User.ToUser();`
- The `User` property comes from `ControllerBase` and represents the authenticated user.
- Pass the `currentUser` to handlers that need authorization context.

### Mapping
- Use extension methods for mapping (e.g., `result.ToProfileDetailsDto()`).
- Mapping extension methods should be in the `Core.{Domain}.Mapping` namespace.
- For collections, use LINQ: `result.Select(x => x.ToEntityDetailsDto())`.
- Do not map DTOs to domain commands in the controller unless the DTO **is** the command.
- If the DTO needs transformation, pass it directly to the handler.

### Naming & Organization
- **Controllers**: `{Domain}ApiController` (e.g., `ProfilesApiController`)
- **Handlers**: `I{Domain}{Action}Handler` (e.g., `IProfileCreateHandler`)
- **DTOs**: `{Domain}{Purpose}Dto` (e.g., `ProfileCreateDto`, `TodoItemDetailsViewDto`)
- **Mapping Extensions**: `To{Domain}DetailsDto()` (e.g., `ToProfileDetailsDto()`)
- **Folder Structure**:
  ```
  Adapters/
    HttpControllers/
      {Domain}/
        {Domain}ApiController.cs
  Core/
    {Domain}/
      Handlers/
        I{Domain}{Action}Handler.cs
      Mapping/
        {Domain}MappingExtensions.cs
      {Domain}CreateDto.cs
      {Domain}PatchDto.cs
      ...
  ```

### Authorization Patterns
- Class-level `[Authorize]` applies to all endpoints.
- Method-level `[Authorize(Roles = ...)]` for specific role requirements.
- Endpoints that don't require role restrictions inherit class-level authorization.
- Common pattern: Admin-only for Create, GetAll, and Delete; user-specific for GetById, Patch, Put.

# CRUD Controller Examples (Ports & Adapters Architecture)

Below are concise, illustrative controller method examples for each CRUD action, following the structure and conventions of the provided controllers. These examples demonstrate:

- Use of DTOs for input/output
- Dependency injection of handler interfaces (ports)
- Route and HTTP verb attributes
- Authorization and response type attributes
- Mapping between domain and API layers
- No business logic in the controller
- Primary constructor syntax

---

## Full Controller Example

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using TodoApi.Core.Auth;
using TodoApi.Core.Auth.Mapping;
using TodoApi.Core.Entities.Handlers;
using TodoApi.Core.Entities.Mapping;

namespace TodoApi.Adapters.HttpControllers.Entities;

[ApiController]
[Authorize]
[Route("entities")]
[Produces("application/json")]
public class EntitiesApiController(
    IEntityCreateHandler createHandler,
    IEntityGetByIdHandler getByIdHandler,
    IEntityGetHandler getHandler,
    IEntityPatchHandler patchHandler,
    IEntityPutHandler putHandler,
    IEntityDeleteHandler deleteHandler)
    : ControllerBase
{
    // See individual examples below
}
```

---

## Create (POST)
```csharp
[HttpPost]
[Authorize(Roles = nameof(UserRole.Admin))]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[ProducesResponseType(StatusCodes.Status500InternalServerError)]
public async Task<ActionResult<EntityDetailsDto>> Post(EntityCreateDto body)
{
    var currentUser = User.ToUser();
    var result = await createHandler.HandleAsync(currentUser, body);
    var response = result.ToEntityDetailsDto();
    return Ok(response);
}
```

**Key Points:**
- Pass the DTO directly to the handler (don't map to a command unless necessary).
- Extract current user for authorization context.
- Map the domain result to a DTO before returning.

---

## Read (GET by ID)
```csharp
[HttpGet("{resourceId:Guid}")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
[ProducesResponseType(StatusCodes.Status403Forbidden)]
[ProducesResponseType(StatusCodes.Status500InternalServerError)]
public async Task<ActionResult<EntityDetailsDto>> GetById(Guid resourceId)
{
    var currentUser = User.ToUser();
    var result = await getByIdHandler.HandleAsync(currentUser, resourceId);
    var response = result.ToEntityDetailsDto();
    return Ok(response);
}
```

**Key Points:**
- Use route constraint `{resourceId:Guid}` for type safety.
- Include 404 and 403 status codes for resource not found and forbidden scenarios.

---

## Read (GET list)
```csharp
[HttpGet]
[Authorize(Roles = nameof(UserRole.Admin))]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[ProducesResponseType(StatusCodes.Status500InternalServerError)]
public async Task<ActionResult<IEnumerable<EntityDetailsDto>>> Get()
{
    var result = await getHandler.HandleAsync();
    var response = result.Select(x => x.ToEntityDetailsDto());
    return Ok(response);
}
```

**Key Points:**
- Often restricted to Admin role.
- May or may not require currentUser depending on business logic.
- Use LINQ `.Select()` to map collections.

**Alternative (User-Scoped):**
```csharp
[HttpGet]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[ProducesResponseType(StatusCodes.Status500InternalServerError)]
public async Task<ActionResult<IEnumerable<EntityDetailsDto>>> Get()
{
    var currentUser = User.ToUser();
    var result = await getHandler.HandleAsync(currentUser);
    var response = result.Select(x => x.ToEntityDetailsDto());
    return Ok(response);
}
```

---

## Update (PATCH)
```csharp
[HttpPatch("{resourceId:Guid}")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[ProducesResponseType(StatusCodes.Status403Forbidden)]
[ProducesResponseType(StatusCodes.Status500InternalServerError)]
public async Task<ActionResult<EntityDetailsDto>> Patch(Guid resourceId, EntityPatchDto body)
{
    var currentUser = User.ToUser();
    var result = await patchHandler.HandleAsync(currentUser, resourceId, body);
    var response = result.ToEntityDetailsDto();
    return Ok(response);
}
```

**Key Points:**
- PATCH is for partial updates.
- Pass the DTO directly to the handler.
- Include 404 and 403 status codes.

---

## Update (PUT)
```csharp
[HttpPut("{resourceId:Guid}")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[ProducesResponseType(StatusCodes.Status403Forbidden)]
[ProducesResponseType(StatusCodes.Status500InternalServerError)]
public async Task<ActionResult<EntityDetailsDto>> Put(Guid resourceId, EntityPutDto dto)
{
    var currentUser = User.ToUser();
    var result = await putHandler.HandleAsync(currentUser, resourceId, dto);
    var response = result.ToEntityDetailsDto();
    return Ok(response);
}
```

**Key Points:**
- PUT is for full updates or create-or-replace semantics.
- Pass the DTO directly to the handler.
- May include 404 status code if resource must exist.

---

## Delete (DELETE)
```csharp
[HttpDelete("{resourceId:Guid}")]
[Authorize(Roles = nameof(UserRole.Admin))]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[ProducesResponseType(StatusCodes.Status500InternalServerError)]
public async Task<ActionResult> Delete(Guid resourceId)
{
    var currentUser = User.ToUser();
    await deleteHandler.HandleAsync(currentUser, resourceId);
    return Ok();
}
```

**Key Points:**
- Often restricted to Admin role.
- Returns `ActionResult` (not typed) since there's no response body.
- May include 404 status code if you want to distinguish between "not found" and "deleted successfully".

---

## Testing HTTP Controllers

### Testing Approach: Unit Integration Tests

HTTP Controllers should **NOT be tested in isolation** with mocked dependencies. Instead, use **Unit Integration Tests** that test the entire HTTP request/response flow through the real application stack.

### Why Unit Integration Tests?
- **Higher Confidence**: Tests exercise the actual request pipeline, routing, authentication, model binding, and response serialization
- **Fewer Mocks**: Only external dependencies (databases, external services) are faked
- **Better Refactoring Support**: Tests are less brittle because they focus on behavior, not implementation details
- **Real Framework Behavior**: Catches issues with routing, middleware, filters, and model validation that isolated unit tests miss

### Test Structure
- Place controller tests in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/` folder
- Name test classes as `{Entity}_{HttpAction}` (e.g., `Profiles_Create`, `TodoItems_GetById`)
- Use `ApiFixture` with `WebApplicationFactory` to run the full application in-memory
- Use Fake implementations for repositories and external services (not NSubstitute for entire handlers)

### Quick Reference
For comprehensive guidelines on implementing Unit Integration Tests, refer to the **`dotnet-test-unitintegration`** skill which provides:
- Complete test structure and naming conventions
- ApiFixture setup with WebApplicationFactory
- Fake implementations for outgoing ports (repositories, external services)
- RequestHelper utility for HTTP operations
- Comprehensive test examples for all CRUD operations
- Authentication and authorization testing patterns
- Validation and error handling test scenarios
- Test data builders and validation extensions usage

### Example: Unit Integration Test for POST Endpoint

```csharp
using System.Net;
using ExampleApi.Tests.Utils;
using ExampleApi.Tests.Utils.TestData.Builders;
using FluentAssertions;
using Xunit.Abstractions;

namespace ExampleApi.Tests.Unit.Integration.Entities;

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

        // Initialize Fakes (not mocking individual handlers)
        _fixture.FakeEntityRepository.Initialise();
        _fixture.FakeExternalService.Initialise();

        // Setup HTTP client with authentication
        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/api/entities/");
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.Admin.ToString());
    }

    [Fact]
    public async Task Post_Entity_CreatesEntity()
    {
        // Arrange
        var request = EntityCreateDtoBuilder.Random.Build();

        // Act - Makes actual HTTP POST request through the full application stack
        var response = await _requestHelper.PostAsync<EntityDto>(request, HttpStatusCode.OK);

        // Assert - Verify the entity was created in the repository
        var createdEntity = _fixture.FakeEntityRepository.Get(response.Id);
        createdEntity.Should().BeEquivalentTo(response);
        
        // Verify repository interaction
        _fixture.FakeEntityRepository.Substitute
            .Received(1).Create(Arg.Is<Entity>(x => x.ValidateContent(request)));
    }

    [Fact]
    public async Task Post_Entity_WithoutRequiredFields_ReturnsBadRequest()
    {
        // Arrange
        var request = new {}; // Empty object, missing required fields

        // Act
        var response = await _requestHelper.PostAsync<ValidationProblemDetails>(
            request, 
            HttpStatusCode.BadRequest);

        // Assert - Verify validation error details
        response.ValidateContains("Name", "The Name field is required.");
        
        // Verify repository was never called
        _fixture.FakeEntityRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Entity>());
    }
}
```

### Benefits Over Isolated Controller Tests
1. **Tests Actual Behavior**: Exercises routing, model binding, authentication, middleware, and serialization
2. **Catches Integration Issues**: Finds problems like incorrect route templates, missing authentication, or serialization errors
3. **Simpler Setup**: No need to manually construct `HttpContext`, `ControllerContext`, or `ClaimsPrincipal`
4. **More Maintainable**: Tests are coupled to the API contract (HTTP), not implementation details (controller methods)
5. **Better Coverage**: Validates the entire request/response pipeline, not just controller delegation logic

### When to Use Each Approach
- **Unit Integration Tests (Recommended)**: For testing HTTP endpoints end-to-end with real framework behavior
- **Isolated Unit Tests**: Generally **not recommended** for controllers in ports & adapters architecture (controllers should have minimal logic to test)

For complete guidance on implementing Unit Integration Tests, including comprehensive examples for all CRUD operations, authentication/authorization scenarios, and test utilities setup, see the **`dotnet-test-unitintegration`** skill.

---

**Note:** Replace `Entity` with your domain name and use the appropriate handler interfaces and DTOs for your context. These examples are fully aligned with the ports and adapters (hexagonal) architecture and the structure of your provided controller.

---
*Generated on 2026-02-12*