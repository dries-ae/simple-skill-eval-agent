---
name: dotnet-dev-handler
description: This agent skill provides guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. 
---

# Skill Instructions - Handlers

## 1. Naming Conventions & Structure
- **Handler Interface:** `I<Entity><Action>Handler` (e.g., `IProfileCreateHandler`, `ITodoItemPatchHandler`, `IProfilePutHandler`, ...)
- **Handler Class:** `<Entity><Action>Handler` (e.g., `ProfileCreateHandler`, `TodoItemUpdateHandler`, `TodoItemCreateOrUpdateHandler`, ...)
- **Location:** Place handlers in a `Handlers` folder under the relevant domain/feature `<SolutionName>.Core.<EntityName>.Handlers.<HandlerName>` (e.g., `TodoApi.Core.Profiles.Handlers`, `TodoApi.Core.TodoItems.Handlers`, ...).
- **Namespace:** Use clear namespaces reflecting the folder structure.

## 2. Constructor Injection of Ports
- Inject all dependencies (repositories, services, ...) as interfaces (ports) via the constructor using dependency injection.
- **Always use primary constructor syntax** for brevity and consistency.
- Common port types:
  - `I<Entity>Repository` - Data access
  - `IUserAuthorizationService` - Authorization checks
  - `I<ExternalService>Service` - External service integrations
- Example: `public class ProfileCreateHandler(IGithubService githubService, IProfileRepository profileRepository, IUserAuthorizationService authorizationService) : IProfileCreateHandler`

## 3. Separation of Concerns
- Handlers orchestrate business logic and coordinate interaction with ports.
- Do not include infrastructure or controller logic in handlers.
- Use mapping classes or extension methods for conversions between DTOs and domain models (e.g., `dto.ToProfile()`, `dto.ToTodoItem(x)`).
- Keep private helper methods within handlers for validation or complex logic encapsulation.

## 4. Async Method Signatures & Error Handling
- All handler methods should be `async` and return `Task<T>` or `Task`.
- Standard method signature: `Task<Entity> HandleAsync(User currentUser, [Guid resourceId,] EntityDto dto)`
- Use domain-specific exceptions for error cases:
  - `UserException.Forbidden()` - Authorization failures
  - `UserException.BadRequest(message)` - Invalid input or validation failures
  - `UserException.NotFound()` - Resource not found
  - `UserException.UnprocessableEntity(message)` - Business rule violations
  - `UserException.Unauthorized(message)` - Authentication failures
  - `UserException.InternalProblem(message)` - Unexpected internal errors
- Validate input and authorization **before** performing business actions.

## 5. Common Validation Patterns

### Authorization Checks
Always validate authorization first:
```csharp
if (!authorizationService.HasAccess(currentUser, resourceId))
    throw UserException.Forbidden();
```

### External Service Validation
Use private helper methods for external validations:
```csharp
private Task<bool> ValidateGithubUser(string userName)
    => githubService.IsValidGithubUser(userName);
```

Then call in handler:
```csharp
if (!await ValidateGithubUser(dto.GithubUsername))
    throw UserException.BadRequest($"Invalid Github username - {dto.GithubUsername}");
```

### Resource Existence Checks
```csharp
var original = repository.Get(resourceId);
if (original is null)
    throw UserException.NotFound();
```

### Business Rule Validation
```csharp
var relatedEntities = relatedRepository.Find(x => x.ParentId == resourceId).ToList();
if (relatedEntities.Count > 0)
    throw UserException.UnprocessableEntity("Cannot delete entity with related items");
```

### ID Mismatch Validation (for PUT operations)
```csharp
if (resourceId != dto.Id)
    throw UserException.BadRequest("Mismatch between resource ID in URI and request body");
```

## 6. Handler Operation Order
Follow this standard order in handler methods:
1. **Authorization** - Check user access first
2. **Input Validation** - Validate IDs, required fields, business rules
3. **External Validations** - Call external services if needed
4. **Resource Checks** - Verify resource existence (for updates/deletes)
5. **Business Logic** - Perform the core operation
6. **Persistence** - Save changes to repository
7. **Return Result** - Return created/updated entity or void

## 7. Example Templates

These examples provide all-round templates for the development of Handlers. Follow the structure and reasoning patterns shown below.


### 7.1 Create Handler Example
```csharp
public interface IEntityCreateHandler
{
    Task<Entity> HandleAsync(User currentUser, EntityCreateDto dto);
}

public class EntityCreateHandler(
    IExternalService externalService,
    IEntityRepository repository,
    IUserAuthorizationService authorizationService)
    : IEntityCreateHandler
{
    public async Task<Entity> HandleAsync(User currentUser, EntityCreateDto dto)
    {
        var entity = dto.ToEntity();
        
        // 1. Authorization check first
        if (!authorizationService.HasAccess(currentUser, entity.Id))
            throw UserException.Forbidden();
        
        // 2. External validation
        if (!await ValidateExternalData(dto.ExternalReference))
            throw UserException.BadRequest($"Invalid external reference - {dto.ExternalReference}");
        
        // 3. Create and persist
        var result = repository.Create(entity);
        repository.SaveChanges();
        
        return result;
    }
    
    private Task<bool> ValidateExternalData(string reference)
        => externalService.IsValid(reference);
}
```

**Real-world example:** See `ProfileCreateHandler` and `TodoItemCreateHandler` in attachments.

### 7.2 Update (Patch) Handler Example
```csharp
public interface IEntityPatchHandler
{
    Task<Entity> HandleAsync(User currentUser, Guid resourceId, EntityPatchDto dto);
}

public class EntityUpdateHandler(
    IEntityRepository repository,
    IExternalService externalService,
    IUserAuthorizationService authorizationService)
    : IEntityPatchHandler
{
    public async Task<Entity> HandleAsync(User currentUser, Guid resourceId, EntityPatchDto dto)
    {
        // 1. Get existing resource first for authorization
        var original = repository.Get(resourceId);
        if (original is null)
            throw UserException.NotFound();
        
        // 2. Authorization check with resource-specific context
        if (!authorizationService.HasAccess(currentUser, original.ProfileId))
            throw UserException.Forbidden();
        
        // 3. Validate only changed fields
        if (dto.ExternalReference != null && !await ValidateExternalData(dto.ExternalReference))
            throw UserException.BadRequest($"Invalid external reference - {dto.ExternalReference}");
        
        // 4. Additional business rules (e.g., prevent changing ownership)
        if (dto.ProfileId is not null && dto.ProfileId != original.ProfileId)
            throw UserException.Forbidden();
        
        // 5. Update and persist
        var result = repository.Update(resourceId, x => dto.ToEntity(x));
        repository.SaveChanges();
        
        return result;
    }
    
    private Task<bool> ValidateExternalData(string reference)
        => externalService.IsValid(reference);
}
```

**Real-world example:** See `TodoItemUpdateHandler` in attachments.

### 7.3 Create or Update (Put) Handler Example
```csharp
public interface IEntityPutHandler
{
    Task<Entity> HandleAsync(User currentUser, Guid resourceId, EntityPutDto dto);
}

public class EntityCreateOrUpdateHandler(
    IEntityRepository repository,
    IRelatedRepository relatedRepository,
    IExternalService externalService,
    IUserAuthorizationService authorizationService)
    : IEntityPutHandler
{
    public async Task<Entity> HandleAsync(User currentUser, Guid resourceId, EntityPutDto dto)
    {
        // 1. Authorization check first
        if (!authorizationService.HasAccess(currentUser, dto.ProfileId))
            throw UserException.Forbidden();
        
        // 2. ID mismatch validation
        if (resourceId != dto.Id)
            throw UserException.BadRequest("Mismatch between resource ID in URI and request body");
        
        // 3. External validation
        if (!await ValidateExternalData(dto.ExternalReference))
            throw UserException.BadRequest($"Invalid external reference - {dto.ExternalReference}");
        
        // 4. Check if resource exists
        var original = repository.Get(resourceId);
        
        if (original == null)
        {
            // Create new resource
            return CreateEntity(dto);
        }
        
        // 5. Additional validation for updates (e.g., prevent ownership change)
        if (original.ProfileId != dto.ProfileId)
            throw UserException.Forbidden();
        
        // 6. Update existing resource
        var result = repository.Update(resourceId, x => dto.ToEntity(x));
        repository.SaveChanges();
        
        return result;
    }
    
    private Entity CreateEntity(EntityPutDto dto)
    {
        // Validate related resources exist
        var related = relatedRepository.Get(dto.RelatedId);
        if (related == null)
            throw UserException.UnprocessableEntity("Related resource not found");
        
        var entity = dto.ToNewEntity();
        return repository.Create(entity);
    }
    
    private Task<bool> ValidateExternalData(string reference)
        => externalService.IsValid(reference);
}
```

**Real-world examples:** See `ProfileCreateOrUpdateHandler` and `TodoItemCreateOrUpdateHandler` in attachments.

### 7.4 Delete Handler Example
```csharp
public interface IEntityDeleteHandler
{
    Task HandleAsync(User currentUser, Guid resourceId);
}

public class EntityDeleteHandler(
    IEntityRepository repository,
    IRelatedRepository relatedRepository,
    IUserAuthorizationService authorizationService)
    : IEntityDeleteHandler
{
    public async Task HandleAsync(User currentUser, Guid resourceId)
    {
        // 1. Get the resource
        var entity = repository.Get(resourceId);
        
        // 2. Silently succeed if not found (idempotent delete)
        if (entity is null)
            return;
        
        // 3. Authorization check
        if (!authorizationService.HasAccess(currentUser, entity.ProfileId))
            return; // Or throw UserException.Forbidden() - depends on requirements
        
        // 4. Check for related entities (business rule)
        var relatedEntities = relatedRepository.Find(x => x.EntityId == resourceId).ToList();
        if (relatedEntities.Count > 0)
            throw UserException.UnprocessableEntity("Cannot delete entity with related items");
        
        // 5. Delete and persist
        repository.Delete(entity);
        repository.SaveChanges();
    }
}
```

**Real-world example:** See `TodoItemDeleteHandler` in attachments.

### 7.5 Get/Query Handler Example
```csharp
public interface IEntityGetHandler
{
    Task<IEnumerable<Entity>> HandleAsync(User currentUser);
}

public class EntityGetAllHandler(
    IEntityRepository repository,
    IUserAuthorizationService authorizationService)
    : IEntityGetHandler
{
    public async Task<IEnumerable<Entity>> HandleAsync(User currentUser)
    {
        // Option 1: Get all (if no authorization needed)
        return repository.GetAll();
        
        // Option 2: Filter by user access
        // return repository.Find(x => authorizationService.HasAccess(currentUser, x.ProfileId));
    }
}
```

### 7.6 Authentication Handler Example
```csharp
public interface IAuthenticationHandler
{
    Task<AuthToken> HandleAsync(string email, string password);
}

public class AuthenticationHandler(
    IAuthenticationService authenticationService,
    IAuthTokenService authTokenService,
    IProfileRepository profileRepository)
    : IAuthenticationHandler
{
    public async Task<AuthToken> HandleAsync(string email, string password)
    {
        // 1. Validate credentials
        var authenticated = await authenticationService.ValidateCredentialsAsync(email, password);
        if (!authenticated)
            throw UserException.Unauthorized("Invalid email or password");
        
        // 2. Get user profile
        var profiles = profileRepository.Find(x => x.Email == email);
        
        if (!profiles.Any())
            throw UserException.InternalProblem("No profile found for this email");
        if (profiles.Count() > 1)
            throw UserException.InternalProblem("Multiple profiles found for this email");
        
        // 3. Get roles and generate token
        var userRoles = await authenticationService.GetUserRolesAsync(email);
        var accessToken = authTokenService.GenerateJwtToken(email, profiles.Single().Id, userRoles.ToArray());
        
        return accessToken;
    }
}
```

**Real-world example:** See `AuthenticationHandler` in attachments.

### 7.7 Complex Multi-Entity Handler Example
```csharp
public interface IGroupActivityCreateHandler
{
    Task<GroupActivityDetails> HandleAsync(User currentUser, GroupActivityCreateDto dto);
}

public class GroupActivityCreateHandler(
    IProfileRepository profileRepository,
    ITodoItemRepository todoItemRepository,
    IGroupActivityRepository groupActivityRepository,
    IGroupActivityItemRepository groupActivityItemRepository)
    : IGroupActivityCreateHandler
{
    public async Task<GroupActivityDetails> HandleAsync(User currentUser, GroupActivityCreateDto dto)
    {
        // 1. Validate all profile IDs exist
        await CheckProfileIds(dto.ProfileIds);
        
        // 2. Business rule validation (availability check)
        await CheckAvailability(dto.ProfileIds, dto.DueDate);
        
        // 3. Create main entity
        var groupActivity = CreateGroupActivity(dto);
        
        // 4. Create related entities
        var todoItems = CreateTodoItems(dto);
        
        // 5. Create join entities
        CreateGroupActivityItems(groupActivity, todoItems);
        
        // 6. Persist all changes
        todoItemRepository.SaveChanges();
        groupActivityRepository.SaveChanges();
        groupActivityItemRepository.SaveChanges();
        
        // 7. Return detailed result
        return new GroupActivityDetails
        {
            Id = groupActivity.Id,
            Title = groupActivity.Title,
            Description = groupActivity.Description,
            DueDate = groupActivity.DueDate,
            ProfileIds = todoItems.Select(x => x.ProfileId),
            TodoItemIds = todoItems.Select(x => x.Id),
            CreationDate = groupActivity.CreationDate,
        };
    }
    
    private async Task CheckProfileIds(IEnumerable<Guid> profileIds)
    {
        var invalidProfiles = profileIds.Where(id => profileRepository.Get(id) == null);
        if (invalidProfiles.Any())
            throw UserException.BadRequest("One or more Profile IDs are invalid.");
    }
    
    private async Task CheckAvailability(IEnumerable<Guid> profileIds, DateTime dueDate)
    {
        var unavailableProfiles = profileIds
            .Where(id => !HasAvailability(id, dueDate))
            .ToArray();
        
        if (unavailableProfiles.Length > 0)
            throw UserException.UnprocessableEntity($"Profiles {string.Join(", ", unavailableProfiles)} are not available on {dueDate:yyyy-MM-dd}");
    }
    
    private bool HasAvailability(Guid profileId, DateTime dueDate)
    {
        var existingItems = todoItemRepository.Find(x => 
            x.DueDate.Date == dueDate.Date && x.ProfileId == profileId);
        return !existingItems.Any();
    }
    
    private GroupActivity CreateGroupActivity(GroupActivityCreateDto dto)
    {
        var groupActivity = dto.ToGroupActivity();
        return groupActivityRepository.Create(groupActivity);
    }
    
    private List<TodoItem> CreateTodoItems(GroupActivityCreateDto dto)
    {
        return dto.ProfileIds
            .Select(profileId => CreateTodoItem(dto, profileId))
            .ToList();
    }
    
    private TodoItem CreateTodoItem(GroupActivityCreateDto dto, Guid profileId)
    {
        var todoItem = dto.ToTodoItem(profileId);
        return todoItemRepository.Create(todoItem);
    }
    
    private List<GroupActivityItem> CreateGroupActivityItems(GroupActivity groupActivity, IEnumerable<TodoItem> todoItems)
    {
        return todoItems
            .Select(item => CreateGroupActivityItem(groupActivity, item))
            .ToList();
    }
    
    private GroupActivityItem CreateGroupActivityItem(GroupActivity groupActivity, TodoItem todoItem)
    {
        var groupActivityItem = new GroupActivityItem
        {
            Id = Guid.NewGuid(),
            GroupActivityId = groupActivity.Id,
            ProfileId = todoItem.ProfileId,
            TodoItemId = todoItem.Id
        };
        return groupActivityItemRepository.Create(groupActivityItem);
    }
}
```

**Real-world example:** See `GroupActivityCreateHandler` in attachments for this complex orchestration pattern.


## 8. Testing Handlers

### Unit Integration Test Approach
Handlers should be tested using **unit integration tests** rather than low-level unit tests. This approach:
- Tests handlers through the HTTP API layer using `WebApplicationFactory`
- Uses **Fake repositories** instead of mocks for in-memory data storage
- Provides better coverage of the entire request pipeline
- Tests realistic scenarios while maintaining fast execution
- Validates integration between controllers, handlers, and authorization

### Test Infrastructure Setup

#### AppFactory
Create an `AppFactory` that configures the test web host with Fake dependencies:

```csharp
public class AppFactory: WebApplicationFactory<IApiMarker>
{
    public FakeGithubService FakeGithubService { get; } = new();
    public FakeProfileRepository FakeProfileRepository { get; } = new();
    public FakeEntityRepository FakeEntityRepository { get; } = new();
    
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureLogging(logging =>
        {
            logging.ClearProviders(); // Disable logging in tests
        });

        builder.ConfigureTestServices(services =>
        {
            // Replace real services with fakes
            services.RemoveAll(typeof(IGithubService));
            services.AddTransient<IGithubService>(_ => FakeGithubService.Substitute);

            services.RemoveAll(typeof(IProfileRepository));
            services.AddSingleton<IProfileRepository>(_ => FakeProfileRepository.Substitute);

            services.RemoveAll(typeof(IEntityRepository));
            services.AddSingleton<IEntityRepository>(_ => FakeEntityRepository.Substitute);
            
            // Add controllers for testing
            services.AddTransient<EntityController>();
        });
    }
}
```

#### ApiFixture
Create an `ApiFixture` to manage the test lifecycle:

```csharp
[CollectionDefinition(Identifier)]
public class ApiCollectionFixture : ICollectionFixture<ApiFixture>
{
    public const string Identifier = "ApiCollectionFixture";
}

public class ApiFixture : IAsyncLifetime
{
    private AppFactory App { get; set; }
    private HttpMessageHandler HttpMessageHandler { get; set; }
    
    public FakeGithubService FakeGithubService => App.FakeGithubService;
    public FakeProfileRepository FakeProfileRepository => App.FakeProfileRepository;
    public FakeEntityRepository FakeEntityRepository => App.FakeEntityRepository;
    
    public HttpClient HttpClient => new(HttpMessageHandler, disposeHandler: false)
    {
        BaseAddress = App.Server.BaseAddress
    };

    public Task InitializeAsync()
    {
        App = new AppFactory();
        HttpMessageHandler = App.Server.CreateHandler();
        return Task.CompletedTask;
    }

    public async Task DisposeAsync()
    {
        await App.DisposeAsync();
    }
}
```

#### Fake Repository Pattern
Create Fake repositories that wrap NSubstitute mocks with in-memory storage:

```csharp
public class FakeEntityRepository
{
    public IEntityRepository Substitute { get; private set; }
    public List<Entity> Entities { get; private set; }

    public FakeEntityRepository()
    {
        Substitute = NSubstitute.Substitute.For<IEntityRepository>();
        Initialise();
    }

    public void Initialise()
    {
        Entities = [];
        
        Substitute.ClearSubstitute();
        
        Substitute
            .Create(Arg.Any<Entity>())
            .Returns(x =>
            {
                var entity = x.Arg<Entity>();
                Entities.Add(entity);
                return entity;
            });
            
        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(x => Entities.SingleOrDefault(e => e.Id == x.Arg<Guid>()));
            
        Substitute
            .GetAll()
            .Returns(Entities);
            
        Substitute
            .Find(Arg.Any<Expression<Func<Entity, bool>>>())
            .Returns(x => Entities.Where(x.Arg<Expression<Func<Entity, bool>>>().Compile()));
            
        Substitute
            .Update(Arg.Any<Guid>(), Arg.Any<Action<Entity>>())
            .Returns(x =>
            {
                var update = x.Arg<Action<Entity>>();
                var entity = Entities.SingleOrDefault(e => e.Id == x.Arg<Guid>());
                update(entity);
                return entity;
            });
            
        Substitute
            .Delete(Arg.Do<Entity>(x => Entities.Remove(x)));
    }

    public Entity Given(Entity entity)
    {
        Entities.Add(entity);
        return entity;
    }

    public Entity Get(Guid id)
    {
        return Entities.Single(e => e.Id == id);
    }
}
```

### Test Class Structure
Follow this pattern for unit integration tests:

```csharp
[Collection(ApiCollectionFixture.Identifier)]
public class Entity_Create
{
    private readonly ApiFixture _fixture;
    private readonly ITestOutputHelper _output;
    private readonly RequestHelper _requestHelper;
    private readonly Profile _givenProfile;

    public Entity_Create(ApiFixture fixture, ITestOutputHelper output)
    {
        _fixture = fixture;
        _output = output;

        // Initialize fake repositories
        _fixture.FakeProfileRepository.Initialise();
        _fixture.FakeEntityRepository.Initialise();

        // Setup test data
        _givenProfile = _fixture.FakeProfileRepository
            .Given(ProfileBuilder.Random.Build());

        // Setup HTTP client with authorization
        _requestHelper = new RequestHelper(_output, _fixture.HttpClient, "/entities/");
        _requestHelper.AuthorizeHttpClient(_givenProfile.Id);
    }

    [Fact]
    public async Task Post_Entities_CreatesEntity()
    {
        // Arrange
        var request = EntityCreateDtoBuilder.Random
            .With(x => x.ProfileId = _givenProfile.Id)
            .Build();

        // Act
        var response = await _requestHelper.PostAsync<Entity>(request, HttpStatusCode.OK);

        // Assert
        var createdEntity = _fixture.FakeEntityRepository.Get(response.Id);
        
        _fixture.FakeEntityRepository.Substitute
            .Received(1).Create(Arg.Is<Entity>(x => x.ValidateContent(request)));

        response.ValidateContent(createdEntity);
    }

    [Fact]
    public async Task Post_Entities_WithInvalidExternalReference_ReturnsBadRequest()
    {
        // Arrange
        var request = EntityCreateDtoBuilder.Random
            .With(x => x.ProfileId = _givenProfile.Id)
            .With(x => x.GithubUsername = "invalid")
            .Build();
        
        _fixture.FakeGithubService.Substitute
            .IsValidGithubUser(Arg.Any<string>())
            .Returns(false);

        // Act
        var response = await _requestHelper.PostAsync<ProblemDetails>(
            request, 
            HttpStatusCode.BadRequest);

        // Assert
        response.Title.Should().Be("BadRequest");
        response.Detail.Should().Contain("Invalid Github username");
        
        _fixture.FakeEntityRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Entity>());
    }

    [Fact]
    public async Task Post_Entities_WithoutAccess_ReturnsForbidden()
    {
        // Arrange
        var otherProfile = _fixture.FakeProfileRepository
            .Given(ProfileBuilder.Random.Build());
        
        var request = EntityCreateDtoBuilder.Random
            .With(x => x.ProfileId = otherProfile.Id) // Different profile
            .Build();

        // Act
        var response = await _requestHelper.PostAsync<ProblemDetails>(
            request, 
            HttpStatusCode.Forbidden);

        // Assert
        response.Title.Should().Be("Forbidden");
        
        _fixture.FakeEntityRepository.Substitute
            .DidNotReceive().Create(Arg.Any<Entity>());
    }

    [Fact]
    public async Task Post_Entities_AsAdmin_CreatesEntityForAnyProfile()
    {
        // Arrange
        _requestHelper.RemoveAuthorization();
        _requestHelper.AuthorizeHttpClient(Guid.NewGuid(), UserRole.Admin.ToString());
        
        var request = EntityCreateDtoBuilder.Random
            .With(x => x.ProfileId = _givenProfile.Id)
            .Build();

        // Act
        var response = await _requestHelper.PostAsync<Entity>(request, HttpStatusCode.OK);

        // Assert
        var createdEntity = _fixture.FakeEntityRepository.Get(response.Id);
        response.ValidateContent(createdEntity);
    }
}
```

**Real-world examples:** See `TodoItem_Create`, `TodoItem_Update`, `TodoItem_Delete` test classes in the `TodoApi.Tests.Unit.Integration` project.

### Key Testing Principles
1. **Test through HTTP API** - Validates entire request pipeline including controllers, authorization, handlers
2. **Use Fake repositories** - Provide in-memory storage that behaves like real repositories
3. **Initialize fakes per test** - Call `Initialise()` to reset state in constructor
4. **Setup test data with Given** - Use `.Given()` methods to pre-populate fake repositories
5. **Use builders for DTOs** - Create flexible test data with builder pattern
6. **Verify mock interactions** - Use `Received()` to verify method calls on the underlying substitute
7. **Test all scenarios** - Happy path, validation failures, authorization failures, edge cases
8. **Use RequestHelper** - Centralize HTTP request logic and authorization setup
9. **Validate responses** - Check both HTTP status codes and response content
10. **Keep tests focused** - One assertion theme per test method

## 9. Best Practices

### Code Organization
- Keep handlers focused on a single use case (Single Responsibility Principle)
- Extract complex validation logic into private helper methods
- Use meaningful method names that describe the validation (e.g., `ValidateGithubUser`, `CheckAvailability`)
- Group related validations together

### Dependency Management
- Use interfaces for all dependencies to enable easy testing and substitution
- Avoid direct dependencies on infrastructure or framework code
- Inject all dependencies through the constructor
- Never use `new` keyword for dependencies inside handlers

### Asynchronous Programming
- Use async/await for all I/O operations
- Mark handler methods as `async Task<T>` even if some paths are synchronous
- Avoid blocking calls (no `.Result` or `.Wait()`)

### Error Handling
- Throw domain-specific exceptions for all error cases
- Provide clear, user-friendly error messages
- Include relevant context in error messages (e.g., which field failed validation)
- Use appropriate HTTP status codes via UserException types

### Validation Order
1. **Fail fast** - Check authorization and basic validation first
2. **Avoid unnecessary work** - Don't call external services if authorization fails
3. **Expensive operations last** - Database writes should happen after all validations pass

### Data Persistence
- Call `SaveChanges()` explicitly after all operations complete
- Consider transaction boundaries for multi-repository operations
- For complex operations, save all changes at the end (see `GroupActivityCreateHandler`)

### Return Values
- Return created/updated entities from create/update handlers
- Return void (`Task`) from delete handlers
- Return collections or domain DTOs from query handlers
- Avoid returning infrastructure-specific types

## 10. Common Patterns & Anti-Patterns

### ✅ DO:
- Use primary constructor syntax
- Validate authorization before business logic
- Extract validation logic into private methods
- Use mapping extension methods (e.g., `dto.ToEntity()`)
- Check for null using `is null` pattern
- Return early for validation failures
- Use meaningful exception messages
- Test all validation paths

### ❌ DON'T:
- Mix infrastructure concerns with business logic
- Use concrete implementations in constructor
- Forget to call `SaveChanges()`
- Swallow exceptions without logging
- Return infrastructure types (e.g., DbContext entities)
- Perform authorization after mutations
- Use magic strings or numbers
- Skip unit tests

## 11. Handler Method Signature Patterns

### Standard Signatures by Operation Type
```csharp
// Create
Task<Entity> HandleAsync(User currentUser, EntityCreateDto dto)

// Update (PATCH - partial update)
Task<Entity> HandleAsync(User currentUser, Guid resourceId, EntityPatchDto dto)

// Create or Update (PUT - full replacement)
Task<Entity> HandleAsync(User currentUser, Guid resourceId, EntityPutDto dto)

// Delete
Task HandleAsync(User currentUser, Guid resourceId)

// Get Single
Task<Entity> HandleAsync(User currentUser, Guid resourceId)

// Get All/Query
Task<IEnumerable<Entity>> HandleAsync(User currentUser)
Task<IEnumerable<Entity>> HandleAsync(User currentUser, EntityQueryDto query)

// Authentication
Task<AuthToken> HandleAsync(string email, string password)
```

## 12. Integration with Controllers

Handlers are called from controllers. Controllers should:
- Extract user information from HTTP context
- Map HTTP requests to DTOs
- Call the appropriate handler
- Map handler results to HTTP responses
- Let handler exceptions bubble up to exception middleware

Example controller usage:
```csharp
[HttpPost]
public async Task<IActionResult> Create([FromBody] EntityCreateDto dto)
{
    var currentUser = HttpContext.GetUser();
    var result = await _createHandler.HandleAsync(currentUser, dto);
    return Created($"/api/entities/{result.Id}", result);
}
```

---
*Generated on 2026-02-12*