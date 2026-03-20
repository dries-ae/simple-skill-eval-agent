---
name: dotnet-test-utils-testdoubles-fakes
description: This skill enables the AI agent to generate TestDoubles, specifically Fakes, to support automated tests (e.g. unit integration tests) in a .NET solution using the ports and adapters (hexagonal) architecture. Fakes are managed in the test fixture and are used in combination with the WebApplicationFactory to replace outgoing ports (interfaces) and provide a reusable, controllable test harness. They are implemented using NSubstitute to mock method behaviors and allow tests to alter or validate interactions. 
---

# Skill Instructions

## Key Concepts
- **Fakes**: Test doubles that wrap NSubstitute mocks and provide simplified, in-memory implementations for testing outgoing ports (interfaces).
- **Ports and Adapters Pattern**: Outgoing ports are interfaces representing dependencies (e.g., repositories, services). Fakes implement wrapper classes around NSubstitute substitutes for these interfaces.
- **NSubstitute**: A .NET mocking library used to create substitutes for interfaces and control/verify their behavior in tests.
- **Repository Pattern**: Interfaces that manage entity collections typically have in-memory storage (e.g., `List<T>`).
- **Service Pattern**: Interfaces that perform operations without managing data typically do NOT have in-memory storage.

## Implementation Guidelines

### 1. Class Structure
- Each Fake is a class named `Fake[PortName]` (e.g., `FakeProfileRepository`, `FakeGithubService`).
- The class exposes a `Substitute` property of the port interface type (e.g., `IProfileRepository`) which can be used by NSubstitute.
- **For repositories**: The class should maintain an in-memory collection representing a simplified data store (e.g., `List<Profile>`).
- **For services**: The class typically does NOT maintain in-memory collections unless the service manages state.
- The constructor initializes the substitute using `NSubstitute.Substitute.For<T>()` and calls an `Initialise()` method.
- Required using directives:
  ```csharp
  using NSubstitute;
  using NSubstitute.ClearExtensions;
  // Import the interface and domain types being faked
  ```

### 2. Initialise Method
- Resets the in-memory collection (if applicable) to an empty collection using `[]` syntax.
- Calls `Substitute.ClearSubstitute()` to reset NSubstitute state.
- Sets up default method behaviors using NSubstitute's `.Returns()` or `.ReturnsForAnyArgs()`.
- **For methods that mutate state** (e.g., `Create`, `Update`, `Delete`):
  - Update the in-memory collection accordingly
  - Return the modified entity or result
  - Use `Arg.Any<T>()` to match any argument of type T
  - Use `x.Arg<T>()` to extract the actual argument value within the `.Returns()` callback
- **For query methods** (e.g., `Get`, `Find`, `GetAll`):
  - Return data from the in-memory collection
  - Use LINQ methods like `.SingleOrDefault()`, `.Where()`, etc.
- **For async methods** returning `Task<T>`:
  - Use `Task.FromResult(value)` to return a completed task
  - Use `.Returns(_ => Task.FromResult(value))` pattern
- **For async methods** returning `Task<bool>`:
  - Use `.Returns(_ => true)` or `.Returns(_ => false)` for synchronous boolean values
  - NSubstitute automatically wraps in Task for async methods
- **For Expression<Func<T, bool>> parameters**:
  - Use `.Compile()` to execute the expression against the in-memory collection
  - Example: `x.Arg<Expression<Func<Profile, bool>>>().Compile()`

### 3. Test Harness Methods
- Provide helper methods (e.g., `Given`, `Get`) to pre-populate or retrieve data from the in-memory collection for test setup and assertions.
- `Given([Entity] entity)`: Adds entity to the in-memory collection and returns it
- `Get(Guid id)`: Retrieves a single entity by ID from the in-memory collection
- These methods provide direct access to the in-memory state for test verification

### 4. Customization in Tests
- Allow tests to override or extend method behaviors by accessing the `Substitute` property directly.
- Tests can use `.Returns()`, `.Throws()`, `.ReturnsForAnyArgs()` to customize behavior per test.
- Support validation of received arguments using NSubstitute's:
  - `Received(n)` for call count verification
  - `DidNotReceive()` for ensuring methods weren't called
  - `Arg.Is<T>(predicate)` for argument matching
  - `Arg.Any<T>()` for any argument of type T

### 5. Integration with Test Fixtures
Fakes are typically integrated into test fixtures using WebApplicationFactory:

```csharp
public class AppFactory: WebApplicationFactory<IApiMarker>
{
    public FakeProfileRepository FakeProfileRepository { get; } = new();
    public FakeGithubService FakeGithubService { get; } = new();
    
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll(typeof(IProfileRepository));
            services.AddSingleton<IProfileRepository>(_ =>
                FakeProfileRepository.Substitute);

            services.RemoveAll(typeof(IGithubService));
            services.AddTransient<IGithubService>(_ =>
                FakeGithubService.Substitute);
        });
    }
}
```

In test classes, the fixture's Fake properties are accessed:
```csharp
public class MyTest
{
    private readonly ApiFixture _fixture;

    public MyTest(ApiFixture fixture)
    {
        _fixture = fixture;
        // Reset fakes between tests
        _fixture.FakeProfileRepository.Initialise();
        _fixture.FakeGithubService.Initialise();
    }

    [Fact]
    public async Task Example_Test()
    {
        // Arrange - setup test data
        var profile = _fixture.FakeProfileRepository.Given(new Profile { ... });
        
        // Customize behavior for this specific test
        _fixture.FakeGithubService.Substitute
            .IsValidGithubUser(Arg.Any<string>())
            .Returns(_ => false);
        
        // Act - perform test action
        var response = await _httpClient.PostAsync(...);
        
        // Assert - verify interactions
        await _fixture.FakeGithubService.Substitute
            .Received(1).IsValidGithubUser("someuser");
    }
}
```

## Example Templates

### Repository Pattern Template (with in-memory collection)

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using [YourNamespace].Adapters.Database.[Entities];
using [YourNamespace].Core.[Entities];

namespace [YourNamespace].Tests.Utils.TestDoubles.Fakes;

public class Fake[Entity]Repository
{
    public I[Entity]Repository Substitute { get; private set; }
    public List<[Entity]> [Entities] { get; private set; }

    public Fake[Entity]Repository()
    {
        Substitute = NSubstitute.Substitute.For<I[Entity]Repository>();
        Initialise();
    }

    public void Initialise()
    {
        [Entities] = [];
        
        Substitute.ClearSubstitute();
        
        // Create method - adds to collection
        Substitute
            .Create(Arg.Any<[Entity]>())
            .Returns(x =>
            {
                var entity = x.Arg<[Entity]>();
                [Entities].Add(entity);
                return entity;
            });
        
        // Get by ID - returns single or null
        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(x => [Entities].SingleOrDefault(e => e.Id == x.Arg<Guid>()));
        
        // GetAll - returns all entities
        Substitute
            .GetAll()
            .Returns([Entities]);
        
        // Find with expression - filters collection
        Substitute
            .Find(Arg.Any<Expression<Func<[Entity], bool>>>())
            .Returns(x => [Entities].Where(x.Arg<Expression<Func<[Entity], bool>>>().Compile()));
        
        // Update - modifies entity in place
        Substitute
            .Update(Arg.Any<Guid>(), Arg.Any<Action<[Entity]>>())
            .Returns(x =>
            {
                var update = x.Arg<Action<[Entity]>>();
                var entity = [Entities].SingleOrDefault(e => e.Id == x.Arg<Guid>());
                update(entity);
                return entity;
            });
        
        // Delete - removes from collection
        Substitute
            .Delete(Arg.Do<[Entity]>(x => [Entities].Remove(x)));
    }

    public [Entity] Given([Entity] entity)
    {
        [Entities].Add(entity);
        return entity;
    }

    public [Entity] Get(Guid id)
    {
        return [Entities].Single(e => e.Id == id);
    }
}
```

### Service Pattern Template (without in-memory collection)

```csharp
using NSubstitute;
using NSubstitute.ClearExtensions;
using [YourNamespace].Adapters.Services;

namespace [YourNamespace].Tests.Utils.TestDoubles.Fakes;

public class Fake[ServiceName]
{
    public I[ServiceName] Substitute { get; }

    public Fake[ServiceName]()
    {
        Substitute = NSubstitute.Substitute.For<I[ServiceName]>();
        Initialise();
    }

    public void Initialise()
    {
        Substitute.ClearSubstitute();
        
        // For async methods returning Task<bool>
        Substitute
            .MethodName(Arg.Any<string>())
            .Returns(_ => true);
        
        // For async methods returning Task<T> with a complex type
        Substitute
            .MethodName(Arg.Any<string>())
            .Returns(_ => Task.FromResult(new SomeType()));
        
        // For synchronous void methods - no setup needed unless
        // you want to track calls or throw exceptions
    }
}
```

# Specific Example for FakeProfileRepository

```csharp
using System.Linq.Expressions;
using NSubstitute;
using NSubstitute.ClearExtensions;
using TodoApi.Adapters.Database.Profiles;
using TodoApi.Core.Profiles;

namespace TodoApi.Tests.Utils.TestDoubles.Fakes;

public class FakeProfileRepository
{
    public IProfileRepository Substitute { get; private set; }
    public List<Profile> Profiles { get; private set; }

    public FakeProfileRepository()
    {
        Substitute = NSubstitute.Substitute.For<IProfileRepository>();
        Initialise();
    }

    public void Initialise()
    {
        Profiles = [];
        
        Substitute.ClearSubstitute();
        Substitute
            .Create(Arg.Any<Profile>())
            .Returns(x =>
            {
                var profile = x.Arg<Profile>();
                Profiles.Add(profile);
                return profile;
            });
        Substitute
            .Get(Arg.Any<Guid>())
            .Returns(x => Profiles.SingleOrDefault(p => p.Id == x.Arg<Guid>()));
        Substitute
            .GetAll()
            .Returns(Profiles);
        Substitute
            .Find(Arg.Any<Expression<Func<Profile,bool>>>())
            .Returns(x => Profiles.Where(x.Arg<Expression<Func<Profile, bool>>>().Compile()));
        Substitute
            .Update(Arg.Any<Guid>(), Arg.Any<Action<Profile>>())
            .Returns(x =>
            {
                var update = x.Arg<Action<Profile>>();
                var profile = Profiles.SingleOrDefault(p => p.Id == x.Arg<Guid>());
                update(profile);
                return profile;
            });
    }

    public Profile Given(Profile profile)
    {
        Profiles.Add(profile);
        return profile;
    }

    public Profile Get(Guid id)
    {
        return Profiles.Single(p => p.Id == id);
    }
}
```

# Specific Example for FakeGithubService

```csharp
using NSubstitute;
using NSubstitute.ClearExtensions;
using TodoApi.Adapters.Services;

namespace TodoApi.Tests.Utils.TestDoubles.Fakes;

public class FakeGithubService
{
    public IGithubService Substitute { get; }

    public FakeGithubService()
    {
        Substitute = NSubstitute.Substitute.For<IGithubService>();
        Initialise();
    }

    public void Initialise()
    {
        Substitute.ClearSubstitute();
        
        // Setup default behavior for async method returning Task<bool>
        // Note: NSubstitute automatically wraps the boolean in a Task
        Substitute
            .IsValidGithubUser(Arg.Any<string>())
            .Returns(_ => true);
    }
}
```

**Key differences between Repository and Service Fakes:**
- **FakeProfileRepository** has an in-memory `List<Profile>` to track created/updated entities
- **FakeGithubService** has NO in-memory collection, just behavior setup
- Repository Fakes provide `Given()` and `Get()` helper methods for test setup/verification
- Service Fakes typically only need default behavior setup in `Initialise()`
- Tests override service behavior on a per-test basis using `.Returns()` or `.Throws()`

# Specific Example for FakeAuthenticationService

```csharp
using NSubstitute;
using NSubstitute.ClearExtensions;
using TodoApi.Adapters.Services;

namespace TodoApi.Tests.Utils.TestDoubles.Fakes;

public class FakeAuthenticationService
{
    public IAuthenticationService Substitute { get; }

    public FakeAuthenticationService()
    {
        Substitute = NSubstitute.Substitute.For<IAuthenticationService>();
        Initialise();
    }

    public void Initialise()
    {
        Substitute.ClearSubstitute();

        // Async method returning Task<bool> - use Task.FromResult() pattern
        Substitute
            .ValidateCredentialsAsync(Arg.Any<string>(), Arg.Any<string>())
            .Returns(Task.FromResult(true));
    }
}
```

## Best Practices
- Keep Fakes simple and focused on testability, not production correctness.
- Use NSubstitute to allow flexible behavior overrides in tests.
- Reset state between tests using the `Initialise()` method.
- Provide helper methods for common test setup and assertions.
- **For repositories**: Always include in-memory collections to track state changes.
- **For services**: Only include in-memory collections if the service manages state.
- Use `Arg.Any<T>()` in `Initialise()` for flexible default behavior.
- Use `Arg.Is<T>(predicate)` or specific values in tests for precise verification.
- Prefer `Returns(_ => value)` over `Returns(value)` for clearer lambda syntax.
- For async methods returning simple types, NSubstitute can auto-wrap (e.g., `Task<bool>`).
- For async methods returning complex types, explicitly use `Task.FromResult()`.

## Common Patterns

### Pattern 1: Create Method with In-Memory Storage
```csharp
Substitute
    .Create(Arg.Any<Entity>())
    .Returns(x =>
    {
        var entity = x.Arg<Entity>();
        Entities.Add(entity);
        return entity;
    });
```

### Pattern 2: Update Method Modifying In-Memory Entity
```csharp
Substitute
    .Update(Arg.Any<Guid>(), Arg.Any<Action<Entity>>())
    .Returns(x =>
    {
        var update = x.Arg<Action<Entity>>();
        var entity = Entities.SingleOrDefault(e => e.Id == x.Arg<Guid>());
        update(entity);
        return entity;
    });
```

### Pattern 3: Delete Method with Arg.Do
```csharp
Substitute
    .Delete(Arg.Do<Entity>(x => Entities.Remove(x)));
```

### Pattern 4: Find Method with Expression
```csharp
Substitute
    .Find(Arg.Any<Expression<Func<Entity, bool>>>())
    .Returns(x => Entities.Where(x.Arg<Expression<Func<Entity, bool>>>().Compile()));
```

### Pattern 5: Async Service Method Returning Bool
```csharp
// Option 1: Auto-wrap (NSubstitute handles Task wrapping)
Substitute
    .IsValidUser(Arg.Any<string>())
    .Returns(_ => true);

// Option 2: Explicit Task.FromResult
Substitute
    .IsValidUser(Arg.Any<string>())
    .Returns(_ => Task.FromResult(true));
```

### Pattern 6: Test Customization
```csharp
// In test: Override default behavior for specific scenario
_fixture.FakeGithubService.Substitute
    .IsValidGithubUser(Arg.Any<string>())
    .Returns(_ => false);

// In test: Verify method was called with specific arguments
await _fixture.FakeGithubService.Substitute
    .Received(1).IsValidGithubUser("specificUsername");

// In test: Ensure method was NOT called
_fixture.FakeProfileRepository.Substitute
    .DidNotReceive().Create(Arg.Any<Profile>());
```

## Common Mistakes to Avoid

### Mistake 1: Duplicating Collection Operations
❌ **Incorrect** - Using both `Arg.Do` and manual add in `.Returns()`:
```csharp
Substitute
    .Create(Arg.Do<Entity>(x => Entities.Add(x)))  // Adds to collection
    .Returns(x =>
    {
        var entity = x.Arg<Entity>();
        Entities.Add(entity);  // Adds again - DUPLICATE!
        return entity;
    });
```

✅ **Correct** - Use only `.Returns()` callback for collection mutation:
```csharp
Substitute
    .Create(Arg.Any<Entity>())
    .Returns(x =>
    {
        var entity = x.Arg<Entity>();
        Entities.Add(entity);
        return entity;
    });
```

### Mistake 2: Not Resetting Collections in Initialise
❌ **Incorrect** - Forgetting to reset the collection:
```csharp
public void Initialise()
{
    // Missing: Entities = [];
    Substitute.ClearSubstitute();
    // ... setup methods
}
```

✅ **Correct** - Always reset collections:
```csharp
public void Initialise()
{
    Entities = [];  // Reset collection
    Substitute.ClearSubstitute();
    // ... setup methods
}
```

### Mistake 3: Using Wrong Pattern for Async Methods
❌ **Incorrect** - Wrapping non-Task return in Task:
```csharp
Substitute
    .IsValidUser(Arg.Any<string>())
    .Returns(Task.FromResult(_ => true));  // Returns Task<Func<bool>>, not Task<bool>!
```

✅ **Correct** - NSubstitute auto-wraps or use lambda properly:
```csharp
// Option 1: Auto-wrap
Substitute
    .IsValidUser(Arg.Any<string>())
    .Returns(_ => true);

// Option 2: Explicit Task.FromResult with proper value
Substitute
    .IsValidUser(Arg.Any<string>())
    .Returns(Task.FromResult(true));
```

### Mistake 4: Forgetting Helper Methods for Repositories
❌ **Incorrect** - Repository without test helper methods:
```csharp
public class FakeProfileRepository
{
    public IProfileRepository Substitute { get; private set; }
    public List<Profile> Profiles { get; private set; }
    
    // Missing: Given() and Get() methods
}
```

✅ **Correct** - Include helper methods for test setup:
```csharp
public class FakeProfileRepository
{
    public IProfileRepository Substitute { get; private set; }
    public List<Profile> Profiles { get; private set; }
    
    public Profile Given(Profile profile)
    {
        Profiles.Add(profile);
        return profile;
    }

    public Profile Get(Guid id)
    {
        return Profiles.Single(p => p.Id == id);
    }
}
```

## References
- [NSubstitute Documentation](https://nsubstitute.github.io/)

---

**Use these instructions to generate new Fakes for any outgoing port interface, following the structure and conventions demonstrated in the provided examples.**

---
*Generated on 2026-02-12*