---
name: dotnet-test-integration
description: This agent skill provides guidelines for implementing Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Integration tests verify that adapter implementations (e.g. repositories, external service clients) work correctly against real infrastructure such as databases (via Testcontainers) and external APIs (via WireMock). The AppFixture bootstraps a WebApplicationFactory with real infrastructure, resolves adapter classes from the DI container, and provides helper methods (Given) to seed prerequisite data. All examples are generic and adaptable to any domain.
---

# Skill Instructions - Integration Tests

## 1. Purpose & Scope

Integration tests verify that **adapter implementations** (outgoing ports) interact correctly with real external infrastructure:

- **Database Repositories**: Test CRUD operations against a real database running in a Testcontainer (e.g., PostgreSQL).
- **External Service Clients**: Test HTTP interactions against a WireMock server that simulates external APIs (e.g., GitHub API).

These tests do **not** test business logic or HTTP controllers — they test the adapter layer in isolation against real (or realistic) infrastructure.

### Difference from Unit Integration Tests
| Aspect | Unit Integration Tests | Integration Tests |
|---|---|---|
| **Scope** | Full HTTP pipeline (controller → handler → port) | Single adapter (repository or service client) |
| **Infrastructure** | Fakes (in-memory mocks) | Real infrastructure (Testcontainers, WireMock) |
| **SUT** | WebApplicationFactory + HttpClient | Adapter class resolved from DI container |
| **Speed** | Fast (in-memory) | Slower (real DB, real HTTP) |
| **Purpose** | Verify request/response behavior | Verify adapter ↔ infrastructure correctness |

---

## 2. Test Infrastructure

### AppFactory
The `AppFactory` extends `WebApplicationFactory<IApiMarker>` and configures the application to use real test infrastructure instead of production infrastructure:

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.Extensions.Logging;
using Microsoft.Net.Http.Headers;
using {YourProject}.Database;

namespace {YourProject}.Tests.Integration;

public class AppFactory(
    string dbConnectionString,
    Uri externalApiBaseUri) 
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
            // Replace database with Testcontainer connection
            services.RemoveAll(typeof(DbContextOptions<AppDbContext>));
            services.AddDbContext<AppDbContext>(x =>
            {
                x.UseNpgsql(dbConnectionString);
            });
                
            // Replace external HTTP client base address with WireMock URL
            services.AddHttpClient("ExternalApi", httpClient =>
            {
                httpClient.BaseAddress = externalApiBaseUri;
                httpClient.DefaultRequestHeaders.Add(
                    HeaderNames.Accept, "application/json");
            });
        });
    }
}
```

**Key points:**
- Receives a **database connection string** (from Testcontainer) and **external API base URI** (from WireMock) via constructor
- Replaces `DbContextOptions` so EF Core connects to the Testcontainer database
- Replaces named `HttpClient` registrations so service clients call WireMock instead of real APIs
- Clears logging providers to reduce noise in test output

### AppFixture
The `AppFixture` implements `IAsyncLifetime` and orchestrates all test infrastructure lifecycle:

```csharp
using {YourProject}.Database;
using Xunit;
using Microsoft.Extensions.DependencyInjection;
using {YourProject}.Adapters.Database.Entities;
using {YourProject}.Core.Entities;
using {YourProject}.Tests.Utils.TestData.Builders;
using {YourProject}.Tests.Utils.TestDoubles.TestContainers;
using {YourProject}.Tests.Utils.TestDoubles.WireMock;

namespace {YourProject}.Tests.Integration;

public class AppFixture : IAsyncLifetime
{
    public AppFactory App { get; private set; }
    public ExternalApiMock ExternalApiMock { get; }
    public DatabaseContainer DbContainer { get; }

    public AppFixture()
    {
        DbContainer = new DatabaseContainer();
        ExternalApiMock = new ExternalApiMock();
    }

    public async Task InitializeAsync()
    {
        await DbContainer.Start();
        ExternalApiMock.Start();
        App = new AppFactory(
            DbContainer.ConnectionString,
            ExternalApiMock.Url);
        
        // Run EF Core migrations against the Testcontainer database
        var scope = App.Services.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        await DbContainer.Migrate(dbContext);
    }

    // Resolve repository from DI container in a new scope
    public IEntityRepository InitializeEntityRepository()
    {
        var scope = App.Services.CreateScope();
        return scope.ServiceProvider.GetRequiredService<IEntityRepository>();
    }

    public async Task DisposeAsync()
    {
        await App.DisposeAsync();
        ExternalApiMock.Dispose();
        await DbContainer.Stop();
    }

    // Seed prerequisite data for tests that need related entities
    public Entity GivenEntity()
    {
        var repository = InitializeEntityRepository();
        var entity = EntityBuilder.Random.Build();
        repository.Create(entity);
        repository.SaveChanges();
        return entity;
    }

    // Overload with foreign key parameter for dependent entities
    public ChildEntity GivenChildEntity(Guid parentEntityId)
    {
        var repository = InitializeChildEntityRepository();
        var entity = ChildEntityBuilder.Random
            .With(x => x.ParentEntityId = parentEntityId)
            .Build();
        repository.Create(entity);
        repository.SaveChanges();
        return entity;
    }
}
```

**Key points:**
- Implements `IAsyncLifetime` for async setup/teardown of infrastructure
- `InitializeAsync()`: starts Testcontainer, starts WireMock, creates `AppFactory`, runs DB migrations
- `DisposeAsync()`: tears down `AppFactory`, WireMock, and Testcontainer
- **Initialize{Entity}Repository()**: creates a new DI scope and resolves the repository — each test gets a fresh repository instance
- **Given{Entity}()**: seeds prerequisite data into the real database using the repository, for tests that need related entities (e.g., creating a parent entity before testing a child entity)

### Test Infrastructure Components

Integration tests rely on test doubles from the Test Utils project. For creating or modifying these, use the corresponding skills:

- **DatabaseContainer** (Testcontainers): Manages a real database instance in a Docker container — see `[[dotnet-test-testutils-testdoubles-fakes]]` for test double patterns
- **ExternalApiMock** (WireMock): Simulates external HTTP APIs — see `[[dotnet-test-testutils-testdoubles-fakes]]` for test double patterns
- **TestDataBuilders**: Build random/default test data — see `[[dotnet-test-testutils-testdata-builders]]` for builder patterns
- **TestDataFactories**: Provide base data for builders — see `[[dotnet-test-testutils-testdata-factories]]` for factory patterns
- **Validation Extensions**: Reusable assertion helpers — see `[[dotnet-test-testutils-validation-methods]]` for validation patterns

---

## 3. Test Structure & Naming Conventions

### File Organization
- Place tests in a folder structure organized by adapter type: `{ProjectName}.Tests.Integration/{AdapterType}/{EntityAdapterClass}.cs`
- Database repository tests: `{ProjectName}.Tests.Integration/Database/{Entity}Repository.cs`
- External service tests: `{ProjectName}.Tests.Integration/Services/{ServiceName}.cs`

### Class Naming
- Pattern: `{Entity}Repository` for database tests, `{ServiceName}` for external service tests
- Always implement `IClassFixture<AppFixture>` to share infrastructure across tests in the same class

### Test Method Naming
- Pattern: `{RepositoryMethod}` or `{RepositoryMethod}_{Scenario}_{ExpectedOutcome}`
- Examples:
  - `CreateEntity`
  - `GetEntityById_ReturnsEntity`
  - `GetEntityById_UnknownId_ReturnsNull`
  - `GetEntityFiltered_KnownProperty_ReturnsEntity`
  - `UpdateEntity`
  - `DeleteEntity`
  - `IsValidExternalUser_ValidUser`
  - `IsValidExternalUser_InvalidUser`

---

## 4. Test Class Setup

### Database Repository Test Constructor Pattern

```csharp
using FluentAssertions;
using {YourProject}.Adapters.Database.Entities;
using {YourProject}.Tests.Utils;
using {YourProject}.Tests.Utils.TestData.Builders;
using {YourProject}.Tests.Utils.Validation;
using Xunit;
using Xunit.Abstractions;

namespace {YourProject}.Tests.Integration.Database;

public class EntityRepository(
    AppFixture fixture, 
    ITestOutputHelper output) 
    : IClassFixture<AppFixture>
{
    private readonly IEntityRepository _subject = fixture.InitializeEntityRepository();

    // ... test methods
}
```

**Key elements:**
1. **Primary Constructor**: Uses C# 12 primary constructor syntax with `AppFixture fixture` and `ITestOutputHelper output`
2. **IClassFixture<AppFixture>**: Shares the AppFixture (and its infrastructure) across all tests in this class
3. **_subject**: The repository under test, resolved from the DI container via `fixture.InitializeEntityRepository()`
4. **ITestOutputHelper**: xUnit's diagnostic output for logging test data

### External Service Test Constructor Pattern

```csharp
using FluentAssertions;
using Xunit;
using Xunit.Abstractions;
using Microsoft.Extensions.DependencyInjection;
using {YourProject}.Adapters.Services;

namespace {YourProject}.Tests.Integration.Services;

public class ExternalService : IClassFixture<AppFixture>
{
    private readonly AppFixture _fixture;
    private readonly IExternalService _subject;

    public ExternalService(AppFixture fixture)
    {
        _fixture = fixture;
        _subject = _fixture.App.Services
            .GetService<IExternalService>()!;
    }

    // ... test methods
}
```

**Key elements:**
1. For services, resolve from `_fixture.App.Services.GetService<T>()`
2. Store the fixture reference to access mock setup methods (e.g., `_fixture.ExternalApiMock.SetupResponse()`)

---

## 5. Test Patterns

### 5.1 Database Repository Tests

#### Create Entity

```csharp
[Fact]
public void CreateEntity()
{
    var entity = EntityBuilder.Random.Build();
    output.Write("Entity", entity);

    var createResult = _subject.Create(entity);
    _subject.SaveChanges();
    var getResult = _subject.Get(entity.Id);
    output.Write("Create Result", createResult);
    output.Write("GetById Result", getResult);

    createResult.Should().BeEquivalentTo(entity);
    getResult.Should().BeEquivalentTo(entity);
}
```

**Pattern:**
1. Build entity with `EntityBuilder.Random.Build()`
2. Call `Create()` on the repository
3. Call `SaveChanges()` to persist to the real database
4. Call `Get()` to verify the entity was persisted correctly
5. Assert both the create result and the retrieved result match the original entity

#### Create Entity with Foreign Key Dependency

```csharp
[Fact]
public void CreateEntity()
{
    var givenParent = fixture.GivenParentEntity();
    var entity = EntityBuilder.Random
        .With(x => x.ParentId = givenParent.Id)
        .Build();

    var createResult = _subject.Create(entity);
    _subject.SaveChanges();
    var getResult = _subject.Get(createResult.Id);

    createResult.ValidateContent(entity);
    getResult.ValidateContent(entity);
}
```

**Pattern:**
1. Use `fixture.Given{ParentEntity}()` to seed prerequisite data
2. Build entity with foreign key set to the parent's ID
3. Use `ValidateContent()` validation extensions when available

#### Create Entity with Unique Constraint Violation

```csharp
[Fact]
public void CreateEntity_WithDuplicateUniqueField_ThrowsException()
{
    var entity1 = EntityBuilder.Random
        .With(x => x.UniqueField = "duplicate@value.com")
        .Build();
    var entity2 = EntityBuilder.Random
        .With(x => x.UniqueField = "duplicate@value.com")
        .Build();
    output.Write("Given Entity1", entity1);
    output.Write("Given Entity2", entity2);
    
    _subject.Create(entity1);
    _subject.Create(entity2);
    
    Assert.Throws<Microsoft.EntityFrameworkCore.DbUpdateException>(
        () => _subject.SaveChanges());
}
```

#### Get Entity by ID

```csharp
[Fact]
public void GetEntityById_ReturnsEntity()
{
    var entity = fixture.GivenEntity();
    output.Write("Given Entity", entity);
    
    var getResult = _subject.Get(entity.Id);
    output.Write("GetById Result", getResult);
    
    getResult.Should().BeEquivalentTo(entity);
}

[Fact]
public void GetEntityById_UnknownId_ReturnsNull()
{
    var getResult = _subject.Get(Guid.NewGuid());
    output.Write("GetById Result", getResult);
    
    getResult.Should().BeNull();
}
```

#### Get Entities Filtered by Property

```csharp
[Fact]
public void GetEntityFiltered_KnownProperty_ReturnsEntity()
{
    var entity1 = fixture.GivenEntity();
    var entity2 = fixture.GivenEntity();
    output.Write("Given Entity1", entity1);
    output.Write("Given Entity2", entity2);
    
    var getResult = _subject.Find(x => x.Property == entity1.Property);
    output.Write("GetByFilter Result", getResult);
    
    getResult.Should().BeEquivalentTo([entity1]);
}
```

**Pattern for non-unique properties** (where multiple entities may match):

```csharp
[Fact]
public void GetEntityFiltered_KnownProperty_ReturnsEntity()
{
    var entity1 = fixture.GivenEntity();
    var entity2 = fixture.GivenEntity();
    output.Write("Given Entity1", entity1);
    output.Write("Given Entity2", entity2);
    
    var getResult = _subject.Find(x => x.Property == entity1.Property);
    output.Write("GetByFilter Result", getResult);
    
    foreach (var item in getResult)
    {
        item.Property.Should().Be(entity1.Property);
    }
}
```

#### Get All Entities

```csharp
[Fact]
public void GetEntities()
{
    var entity = fixture.GivenEntity();
    output.Write("Given Entity", entity);

    var getResult = _subject.GetAll();
    output.Write("GetAll Result", getResult);
    
    getResult.Should().ContainEquivalentOf(entity);
}
```

**Note:** Use `ContainEquivalentOf` (not `BeEquivalentTo`) because other tests may have seeded data that persists across the test class.

#### Update Entity

```csharp
[Fact]
public void UpdateEntity()
{
    var entity = fixture.GivenEntity();
    output.Write("Given Entity", entity);

    var updateResult = _subject.Update(entity.Id, x =>
    {
        x.Property1 = "Updated Value 1";
        x.Property2 = "Updated Value 2";
    });
    _subject.SaveChanges();
    var getResult = _subject.Get(entity.Id);
    
    output.Write("Update Result", updateResult);
    output.Write("GetById Result", getResult);
    
    updateResult.Should().BeEquivalentTo(getResult);
    getResult.Property1.Should().Be("Updated Value 1");
    getResult.Property2.Should().Be("Updated Value 2");
}
```

#### Delete Entity

```csharp
[Fact]
public void DeleteEntity()
{
    var entity = fixture.GivenEntity();
    output.Write("Given Entity", entity);
    
    _subject.Delete(entity);
    _subject.SaveChanges();
    var getResult = _subject.Get(entity.Id);
    output.Write("Get Result", getResult);
    
    getResult.Should().BeNull();
}
```

---

### 5.2 External Service Tests

#### Successful External API Call

```csharp
[Fact]
public async Task IsValidExternalUser_ValidUser()
{
    var username = "ValidUser";
    _fixture.ExternalApiMock.SetupIsValidUser(username);
    
    var result = await _subject.IsValidUser(username);

    result.Should().BeTrue();
}
```

**Pattern:**
1. Configure the WireMock to respond with a successful response for the given input
2. Call the service method under test
3. Assert the expected outcome

#### Failed External API Call

```csharp
[Fact]
public async Task IsValidExternalUser_InvalidUser()
{
    var result = await _subject.IsValidUser("InvalidUser");

    result.Should().BeFalse();
}
```

**Pattern:**
1. Do **not** configure WireMock — unmatched requests return a non-success status by default
2. Assert the service handles the failure correctly (e.g., returns `false`)

---

## 6. Test Utilities & Dependencies

### Required Test Utils
Integration tests depend on several Test Util components. If missing, generate them using the appropriate skills:

1. **TestDataBuilders**: Generate using `[[dotnet-test-testutils-testdata-builders]]` skill
   - Pattern: `{Entity}Builder`
   - Usage: `.Random.With(x => x.Property = value).Build()`

2. **TestDataFactories**: Generate using `[[dotnet-test-testutils-testdata-factories]]` skill
   - Pattern: `{Entity}Factory`
   - Provides `Default` and `Random` static properties

3. **Validation Extensions**: Generate using `[[dotnet-test-testutils-validation-methods]]` skill
   - Pattern: `{Entity}Validation` with `ValidateContent()` methods
   - Usage: `entity.ValidateContent(expectedEntity)` — returns `bool`

4. **DatabaseContainer** (Testcontainers): Manages a real database in a Docker container
   - Provides `ConnectionString`, `Start()`, `Migrate()`, `Stop()` methods

5. **ExternalApiMock** (WireMock): Simulates external HTTP APIs
   - Provides `Url`, `Start()`, `Dispose()`, and `Setup{Action}()` methods for configuring responses

### Output Helper
Use the `output.Write()` extension method (from `{YourProject}.Tests.Utils.Output`) to log test data for diagnostics:

```csharp
output.Write("Entity", entity);           // Logs JSON-serialized object
output.Write("Label", "string message");   // Logs a string message
```

---

## 7. Complete Test Examples

### Example 1: Repository with Full CRUD — Entity with No Foreign Keys

```csharp
using FluentAssertions;
using {YourProject}.Adapters.Database.Entities;
using {YourProject}.Tests.Utils;
using {YourProject}.Tests.Utils.TestData.Builders;
using Xunit;
using Xunit.Abstractions;

namespace {YourProject}.Tests.Integration.Database;

public class EntityRepository(
    AppFixture fixture, 
    ITestOutputHelper output) 
    : IClassFixture<AppFixture>
{
    private readonly IEntityRepository _subject = fixture.InitializeEntityRepository();

    [Fact]
    public void CreateEntity()
    {
        var entity = EntityBuilder.Random.Build();
        output.Write("Entity", entity);
        
        var createResult = _subject.Create(entity);
        _subject.SaveChanges();
        var getResult = _subject.Get(createResult.Id);
        output.Write("Create Result", createResult);
        output.Write("Get Result", getResult);
        
        createResult.Should().BeEquivalentTo(entity);
        getResult.Should().BeEquivalentTo(entity);
    }

    [Fact]
    public void CreateEntity_WithDuplicateUniqueField_ThrowsException()
    {
        var entity1 = EntityBuilder.Random
            .With(x => x.Email = "default@email.com")
            .Build();
        var entity2 = EntityBuilder.Random
            .With(x => x.Email = "default@email.com")
            .Build();
        output.Write("Given Entity1", entity1);
        output.Write("Given Entity2", entity2);
        
        _subject.Create(entity1);
        _subject.Create(entity2);
        
        Assert.Throws<Microsoft.EntityFrameworkCore.DbUpdateException>(
            () => _subject.SaveChanges());
    }
    
    [Fact]
    public void GetEntityById_ReturnsEntity()
    {
        var entity = fixture.GivenEntity();
        output.Write("Given Entity", entity);
        
        var getResult = _subject.Get(entity.Id);
        output.Write("GetById Result", getResult);
        
        getResult.Should().BeEquivalentTo(entity);
    }
    
    [Fact]
    public void GetEntityById_UnknownId_ReturnsNull()
    {
        var getResult = _subject.Get(Guid.NewGuid());
        output.Write("GetById Result", getResult);
        
        getResult.Should().BeNull();
    }

    [Fact]
    public void GetEntityFiltered_KnownUniqueProperty_ReturnsEntity()
    {
        var entity1 = fixture.GivenEntity();
        var entity2 = fixture.GivenEntity();
        output.Write("Given Entity1", entity1);
        output.Write("Given Entity2", entity2);
        
        var getResult = _subject.Find(x => x.Email == entity1.Email);
        output.Write("GetByFilter Result", getResult);
        
        getResult.Should().BeEquivalentTo([entity1]);
    }

    [Fact]
    public void GetEntityFiltered_KnownNonUniqueProperty_ReturnsEntity()
    {
        var entity1 = fixture.GivenEntity();
        var entity2 = fixture.GivenEntity();
        output.Write("Given Entity1", entity1);
        output.Write("Given Entity2", entity2);
        
        var getResult = _subject.Find(x => x.FirstName == entity1.FirstName);
        output.Write("GetByFilter Result", getResult);
        
        foreach (var item in getResult)
        {
            item.FirstName.Should().Be(entity1.FirstName);
        }
    }
    
    [Fact]
    public void GetEntities()
    {
        var entity = fixture.GivenEntity();
        output.Write("Given Entity", entity);
        
        var getResult = _subject.GetAll();
        output.Write("GetAll Result", getResult);
        
        getResult.Should().ContainEquivalentOf(entity);
    }
    
    [Fact]
    public void UpdateEntity()
    {
        var entity = fixture.GivenEntity();
        output.Write("Given Entity", entity);

        var updateResult = _subject.Update(entity.Id, x =>
        {
            x.FirstName = "Updated FirstName";
            x.LastName = "Updated LastName";
        });
        _subject.SaveChanges();
        var getResult = _subject.Get(entity.Id);
        
        output.Write("Update Result", updateResult);
        output.Write("GetById Result", getResult);
        
        updateResult.Should().BeEquivalentTo(getResult);
        getResult.FirstName.Should().Be("Updated FirstName");
        getResult.LastName.Should().Be("Updated LastName");
    }
    
    [Fact]
    public void DeleteEntity()
    {
        var entity = fixture.GivenEntity();
        output.Write("Given Entity", entity);
        
        _subject.Delete(entity);
        _subject.SaveChanges();
        var getResult = _subject.Get(entity.Id);
        output.Write("Get Result", getResult);
        
        getResult.Should().BeNull();
    }
}
```

### Example 2: Repository with Foreign Key Dependencies — Child Entity

```csharp
using FluentAssertions;
using {YourProject}.Adapters.Database.ChildEntities;
using {YourProject}.Tests.Utils;
using {YourProject}.Tests.Utils.TestData.Builders;
using Xunit;
using Xunit.Abstractions;

namespace {YourProject}.Tests.Integration.Database;

public class ChildEntityRepository(
    AppFixture fixture, 
    ITestOutputHelper output) 
    : IClassFixture<AppFixture>
{
    private readonly IChildEntityRepository _subject = fixture.InitializeChildEntityRepository();
    
    [Fact]
    public void CreateChildEntity()
    {
        var givenParent = fixture.GivenEntity();
        var childEntity = ChildEntityBuilder.Random
            .With(x => x.ParentId = givenParent.Id)
            .Build();
        output.Write("Parent", givenParent);
        output.Write("ChildEntity", childEntity);

        var createResult = _subject.Create(childEntity);
        _subject.SaveChanges();
        var getResult = _subject.Get(childEntity.Id);
        output.Write("Create Result", createResult);
        output.Write("GetById Result", getResult);

        createResult.Should().BeEquivalentTo(childEntity);
        getResult.Should().BeEquivalentTo(childEntity);
    }

    [Fact]
    public void GetChildEntityById_ReturnsChildEntity()
    {
        var givenParent = fixture.GivenEntity();
        var givenChildEntity = fixture.GivenChildEntity(givenParent.Id);

        var getResult = _subject.Get(givenChildEntity.Id);
        output.Write("GetById Result", getResult);
        
        getResult.Should().BeEquivalentTo(givenChildEntity);
    }
    
    [Fact]
    public void GetChildEntityById_UnknownId_ReturnsNull()
    {
        var getResult = _subject.Get(Guid.NewGuid());
        output.Write("GetById Result", getResult);
        getResult.Should().BeNull();
    }

    [Fact]
    public void GetChildEntitiesFiltered_KnownParentId_ReturnsChildEntity()
    {
        var givenParent1 = fixture.GivenEntity();
        var givenChildEntity1 = fixture.GivenChildEntity(givenParent1.Id);
        var givenParent2 = fixture.GivenEntity();
        var givenChildEntity2 = fixture.GivenChildEntity(givenParent2.Id);

        var getResult = _subject.Find(x => x.ParentId == givenParent2.Id);
        output.Write("GetFiltered", getResult);

        getResult.Should().BeEquivalentTo([givenChildEntity2]);
    }
    
    [Fact]
    public void GetChildEntities()
    {
        var givenParent = fixture.GivenEntity();
        var childEntity = fixture.GivenChildEntity(givenParent.Id);
        output.Write("Given ChildEntity", childEntity);

        var getResult = _subject.GetAll();
        output.Write("GetAll Result", getResult);
        
        getResult.Should().ContainEquivalentOf(childEntity);
    }
    
    [Fact]
    public void UpdateChildEntity()
    {
        var givenParent = fixture.GivenEntity();
        var childEntity = fixture.GivenChildEntity(givenParent.Id);
        output.Write("Given ChildEntity", childEntity);

        var updateResult = _subject.Update(childEntity.Id, x =>
        {
            x.Title = "Updated Title";
            x.Description = "Updated Description";
        });
        _subject.SaveChanges();
        var getResult = _subject.Get(childEntity.Id);
        output.Write("Update Result", updateResult);
        output.Write("GetById Result", getResult);
        
        updateResult.Should().BeEquivalentTo(getResult);
        getResult.Title.Should().Be("Updated Title");
        getResult.Description.Should().Be("Updated Description");
    }
    
    [Fact]
    public void DeleteChildEntity()
    {
        var givenParent = fixture.GivenEntity();
        var childEntity = fixture.GivenChildEntity(givenParent.Id);
        output.Write("Given ChildEntity", childEntity);
        
        _subject.Delete(childEntity);
        _subject.SaveChanges();
        var getResult = _subject.Get(childEntity.Id);
        output.Write("Get Result", getResult);
        
        getResult.Should().BeNull();
    }
}
```

### Example 3: Repository with Multiple Foreign Keys — Join Entity

```csharp
using {YourProject}.Adapters.Database.JoinEntities;
using {YourProject}.Tests.Utils.TestData.Builders;
using {YourProject}.Tests.Utils.Validation;
using Xunit;
using Xunit.Abstractions;

namespace {YourProject}.Tests.Integration.Database;

public class JoinEntityRepository(
    AppFixture fixture, 
    ITestOutputHelper output) 
    : IClassFixture<AppFixture>
{
    private readonly IJoinEntityRepository _subject = fixture.InitializeJoinEntityRepository();

    [Fact]
    public void CreateJoinEntity()
    {
        var givenParentA = fixture.GivenParentA();
        var givenParentB = fixture.GivenParentB(givenParentA.Id);
        var givenParentC = fixture.GivenParentC();
        var joinEntity = JoinEntityBuilder.Random
            .With(x => x.ParentAId = givenParentA.Id)
            .With(x => x.ParentBId = givenParentB.Id)
            .With(x => x.ParentCId = givenParentC.Id)
            .Build();
        
        var createResult = _subject.Create(joinEntity);
        _subject.SaveChanges();
        var getResult = _subject.Get(createResult.Id);

        createResult.ValidateContent(joinEntity);
        getResult.ValidateContent(joinEntity);
    }
}
```

### Example 4: External Service Client

```csharp
using FluentAssertions;
using Xunit;
using Xunit.Abstractions;
using Microsoft.Extensions.DependencyInjection;
using {YourProject}.Adapters.Services;

namespace {YourProject}.Tests.Integration.Services;

public class ExternalService : IClassFixture<AppFixture>
{
    private readonly AppFixture _fixture;
    private readonly IExternalService _subject;

    public ExternalService(AppFixture fixture)
    {
        _fixture = fixture;
        _subject = _fixture.App.Services
            .GetService<IExternalService>()!;
    }

    [Fact]
    public async Task IsValidExternalUser_ValidUser()
    {
        var username = "ValidUser";
        _fixture.ExternalApiMock.SetupIsValidUser(username);
        
        var result = await _subject.IsValidUser(username);

        result.Should().BeTrue();
    }

    [Fact]
    public async Task IsValidExternalUser_InvalidUser()
    {
        var result = await _subject.IsValidUser("InvalidUser");

        result.Should().BeFalse();
    }
}
```

---

## 8. Common Test Scenarios per Repository Method

### For `Create` method:
- `CreateEntity` — happy path, verify both create result and get result
- `CreateEntity_WithDuplicateUniqueField_ThrowsException` — unique constraint violation (if applicable)
- `CreateEntity_WithForeignKey` — create with seeded parent entity (if applicable)

### For `Get(Guid id)` method:
- `GetEntityById_ReturnsEntity` — entity exists
- `GetEntityById_UnknownId_ReturnsNull` — entity does not exist

### For `Find(Expression<Func<T, bool>>)` method:
- One test per filterable property: `GetEntityFiltered_Known{Property}_ReturnsEntity`
- For unique properties: assert `BeEquivalentTo([expectedEntity])`
- For non-unique properties: iterate and assert each item's property value

### For `GetAll()` method:
- `GetEntities` — verify seeded entity is contained in results using `ContainEquivalentOf`

### For `Update(Guid, Action<T>)` method:
- `UpdateEntity` — update properties, verify update result matches get result, verify each property is updated

### For `Delete(T)` method:
- `DeleteEntity` — delete entity, verify get returns null

---

## 9. Best Practices

### Test Organization
- One test class per repository/service adapter
- Group test methods following CRUD order: Create → Get → GetById → Find → GetAll → Update → Delete
- Place database repository tests in `Database/` folder, service tests in `Services/` folder

### Test Data
- Use `EntityBuilder.Random.Build()` for creating new entities in happy-path Create tests
- Use `fixture.Given{Entity}()` for seeding prerequisite data (entities that must exist before the test)
- Use `.With(x => x.Property = value)` to set specific property values (e.g., foreign keys, unique constraints)
- Always log test data using `output.Write("Label", data)` for diagnostics

### Assertions
- Use `FluentAssertions` for all assertions
- Use `.Should().BeEquivalentTo(entity)` for full entity comparison
- Use `.Should().BeNull()` for not-found scenarios
- Use `.Should().ContainEquivalentOf(entity)` for collection containment (GetAll)
- Use `Assert.Throws<T>()` for exception scenarios (e.g., unique constraint violations)
- Use `ValidateContent()` validation extensions when available — see `[[dotnet-test-testutils-validation-methods]]`
- For non-unique filter results, iterate with `foreach` and assert individual property values

### SaveChanges Pattern
- Always call `_subject.SaveChanges()` after `Create`, `Update`, or `Delete` operations
- Always call `Get()` after `SaveChanges()` to verify the data was persisted to the real database
- The `SaveChanges()` call triggers the actual database write — this is where constraint violations will throw

### Infrastructure Lifecycle
- The `AppFixture` manages all infrastructure — tests do not start/stop containers
- Each test class gets a fresh repository instance via `fixture.Initialize{Entity}Repository()`
- Data persists across tests within the same class (database is not reset between tests)
- Use unique random data (`EntityBuilder.Random`) to avoid conflicts between tests

### Required Using Statements

Always include these using statements at the top of test files:

```csharp
using FluentAssertions;
using {YourProject}.Adapters.Database.{Entities};  // Repository interface
using {YourProject}.Tests.Utils;                     // Output helper
using {YourProject}.Tests.Utils.TestData.Builders;   // TestDataBuilders
using {YourProject}.Tests.Utils.Validation;          // Validation extensions (if used)
using Xunit;
using Xunit.Abstractions;
```

For external service tests, also include:
```csharp
using Microsoft.Extensions.DependencyInjection;
using {YourProject}.Adapters.Services;               // Service interface
```

---

*Generated on 2026-03-17*

