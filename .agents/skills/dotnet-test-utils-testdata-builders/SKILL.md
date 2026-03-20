---
name: dotnet-test-utils-testdata-builders
description: This agent skill provides comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. It defines clear instructions and code patterns for creating builder classes that use the builder pattern to construct, configure, and customize test data objects in a centralized, reusable, and user-friendly way. The skill covers naming conventions, static presets, the generic TestDataBuilder<T> base class, DTO builder patterns, and best practices for consistency and discoverability, supporting efficient and maintainable automated test development.
---

# Skill Instructions

## Purpose
TestDataBuilder classes use the builder pattern to simplify and centralize the configuration of test data for automated tests. They provide a fluent, user-friendly interface for creating and customizing test data objects, reducing code duplication and improving maintainability across test suites.

## Key Concepts
- **Builder Pattern**: Separates object construction from representation, allowing the same construction process to create different representations.
- **Fluent Interface**: Method chaining pattern that makes code more readable and intuitive.
- **Test Data Factories**: Provide predefined instances (Default, Random, Admin, etc.) that builders wrap for further customization.
- **Immutability**: The generic TestDataBuilder<T> creates a deep copy of the input object to prevent side effects.

## Architecture Overview
- **Location**: TestDataBuilders should be provided in the `TestData/Builders` folder within your Test Utils project.
- **Namespace**: Typically `{ProjectName}.Tests.Utils.TestData.Builders`
- **Dependencies**: Builders depend on TestDataFactory classes for creating base instances.
- **Generic Base Class**: All builders use a shared `TestDataBuilder<T>` class that handles the fluent configuration logic.

## Creating New Builder Classes

### Naming Conventions
- **Domain Entity Builders**: `<DomainObject>Builder` (e.g., `ProfileBuilder`, `TodoItemBuilder`, `GroupActivityBuilder`)
- **DTO Builders**: `<DomainObject><DtoType>Builder` (e.g., `ProfileCreateDtoBuilder`, `ProfilePatchDtoBuilder`, `GroupActivityDetailsDtoBuilder`)
- All builder classes should be static classes containing static properties and methods

### Standard Builder Structure for Domain Entities

Each domain entity builder should:
1. Provide static properties that return `TestDataBuilder<TEntity>` for common presets
2. Delegate to factory methods for creating base instances
3. Include a `From` method for creating builders from existing instances

**Template:**
```csharp
using {Namespace}.Core.{Domain};
using {Namespace}.Tests.Utils.TestData.Factories;

namespace {Namespace}.Tests.Utils.TestData.Builders;

public static class {EntityName}Builder
{
    public static TestDataBuilder<{EntityName}> Default
        => new({EntityName}Factory.Default);
    
    public static TestDataBuilder<{EntityName}> Random
        => new({EntityName}Factory.Random);
    
    // Add additional presets as needed (e.g., Admin, Expired, Active, etc.)
    
    public static TestDataBuilder<{EntityName}> From({EntityName} entity)
    {
        return new TestDataBuilder<{EntityName}>(entity);
    }
}
```

**Real Example - TodoItemBuilder:**
```csharp
using TodoApi.Core.TodoItems;
using TodoApi.Tests.Utils.TestData.Factories;

namespace TodoApi.Tests.Utils.TestData.Builders;

public static class TodoItemBuilder
{
    public static TestDataBuilder<TodoItem> Default
        => new (TodoItemFactory.Default);
    public static TestDataBuilder<TodoItem> Random
        => new (TodoItemFactory.Random);
    
    public static TestDataBuilder<TodoItem> From(TodoItem todoItem)
    {
        return new TestDataBuilder<TodoItem>(todoItem);
    }
}
```

### DTO Builder Structure

DTO builders map from domain entities to DTOs and should:
1. Provide `Default` and `Random` static properties that map from factory instances
2. Include a `From` method that accepts a domain entity and maps it to the DTO
3. Manually construct the DTO with appropriate property mappings

**Template for Create/Patch DTOs:**
```csharp
using {Namespace}.Adapters.HttpControllers.{Domain};
using {Namespace}.Core.{Domain};
using {Namespace}.Tests.Utils.TestData.Factories;

namespace {Namespace}.Tests.Utils.TestData.Builders;

public static class {EntityName}{DtoType}Builder
{
    public static TestDataBuilder<{EntityName}{DtoType}> Default
        => From({EntityName}Factory.Default);
    
    public static TestDataBuilder<{EntityName}{DtoType}> Random
        => From({EntityName}Factory.Random);
    
    public static TestDataBuilder<{EntityName}{DtoType}> From({EntityName} entity)
    {
        return new TestDataBuilder<{EntityName}{DtoType}>(new {EntityName}{DtoType}
        {
            // Map properties from entity to DTO
            Property1 = entity.Property1,
            Property2 = entity.Property2,
            // ... etc
        });
    }
}
```

**Real Example - ProfileCreateDtoBuilder:**
```csharp
using TodoApi.Adapters.HttpControllers.Profiles;
using TodoApi.Core.Profiles;
using TodoApi.Tests.Utils.TestData.Factories;

namespace TodoApi.Tests.Utils.TestData.Builders;

public static class ProfileCreateDtoBuilder
{
    public static TestDataBuilder<ProfileCreateDto> Default
        => From(ProfileFactory.Default);
    
    public static TestDataBuilder<ProfileCreateDto> Random
        => From(ProfileFactory.Random);
    
    public static TestDataBuilder<ProfileCreateDto> From(Profile profile)
    {
        return new TestDataBuilder<ProfileCreateDto>(new ProfileCreateDto
        {
            Id = profile.Id,
            FirstName = profile.FirstName,
            LastName = profile.LastName,
            GithubUsername = profile.GithubUsername,
            Email = profile.Email,
        });
    }
}
```

### Complex DTO Builder Structure

For DTOs that aggregate data from multiple sources or have complex construction logic:

**Template:**
```csharp
public static class {EntityName}{DtoType}Builder
{
    public static TestDataBuilder<{EntityName}{DtoType}> From({PrimaryEntity} entity, params {RelatedEntity}[] relatedItems)
    {
        var data = new {EntityName}{DtoType}
        {
            // Map from primary entity
            Property1 = entity.Property1,
            // Aggregate from related entities
            RelatedIds = relatedItems.Select(x => x.Id),
            RelatedCount = relatedItems.Length
        };
        return new TestDataBuilder<{EntityName}{DtoType}>(data);
    }
}
```

**Real Example - GroupActivityDetailsDtoBuilder:**
```csharp
using TodoApi.Adapters.HttpControllers.GroupActivities;
using TodoApi.Core.GroupActivities;
using TodoApi.Core.TodoItems;

namespace TodoApi.Tests.Utils.TestData.Builders;

public static class GroupActivityDetailsDtoBuilder
{
    public static TestDataBuilder<GroupActivityDetailsDto> From(GroupActivity groupActivity, params TodoItem[] todoItems)
    {
        var data = new GroupActivityDetailsDto
        {
            Id = groupActivity.Id,
            Title = groupActivity.Title,
            Description = groupActivity.Description,
            DueDate = groupActivity.DueDate,
            CreationDate = groupActivity.CreationDate,
            ProfileIds = todoItems.Select(x => x.ProfileId),
            TodoItemIds = todoItems.Select(x => x.Id)
        };
        return new TestDataBuilder<GroupActivityDetailsDto>(data);
    }
}
```

## The Generic TestDataBuilder<T> Class

### Purpose
The `TestDataBuilder<T>` is a generic class that provides:
- **Immutability**: Creates a deep copy of input objects to prevent side effects between tests
- **Fluent API**: Allows method chaining for intuitive test data configuration
- **Reusability**: Single implementation used by all concrete builders

### Implementation Requirements

The generic builder must be implemented in the same namespace as concrete builders and include:

1. **Deep Copy Constructor**: Uses JSON serialization to create an immutable copy
2. **With() Method**: Accepts an `Action<T>` for property modification and returns `this` for chaining
3. **Build() Method**: Returns the configured instance

**Standard Implementation:**
```csharp
using Newtonsoft.Json;

namespace {Namespace}.Tests.Utils.TestData.Builders;

public class TestDataBuilder<T>
{
    private readonly T _data;
    
    public TestDataBuilder(T data)
    {
        // Create a deep copy to prevent side effects
        var serialized = JsonConvert.SerializeObject(data);
        _data = JsonConvert.DeserializeObject<T>(serialized)!;
    }
    
    public TestDataBuilder<T> With(Action<T> update)
    {
        update(_data);
        return this;
    }

    public T Build()
    {
        return _data;
    }
}
```

### Key Design Decisions

1. **Deep Copy via JSON Serialization**:
   - Prevents shared state between test data instances
   - Ensures each builder creates an independent object
   - Alternative: Use a cloning library or implement ICloneable

2. **Fluent Interface Pattern**:
   - `With()` returns `this` to enable method chaining
   - Makes test code more readable and expressive

3. **Generic Design**:
   - Works with any type (domain entities, DTOs, value objects)
   - No need to implement builder-specific logic for each type

## Missing Test Data Factory Classes or Methods
- When the required Test Data Factory class does not exist, generate the required class using the [[dotnet-test-testutils-testdata-factories]] skill.
- When the required Test Data Factory method does not exist, generate the required method using the [[dotnet-test-testutils-testdata-factories]] skill.

## Best Practices
- **Consistent APIs**: Ensure all builders have the same structure and naming patterns
- **Factory Dependency**: Always delegate to TestDataFactory classes for base instances
- **Static Classes**: Use static classes for builders to prevent instantiation
- **Preset Properties**: Provide at minimum `Default` and `Random` presets
- **From() Method**: Always include a `From()` method for customization scenarios
- **Proper Namespaces**: Follow the established namespace convention
- **Documentation**: Add XML comments for complex builders or non-obvious presets

## Usage Patterns

### Basic Usage
```csharp
// Build with default values
var defaultProfile = ProfileBuilder.Default.Build();

// Build with random values
var randomProfile = ProfileBuilder.Random.Build();

// Build with admin preset
var adminProfile = ProfileBuilder.Admin.Build();
```

### Customization with With()
```csharp
// Customize a single property
var profile = ProfileBuilder.Default
    .With(p => p.Email = "custom@example.com")
    .Build();

// Customize multiple properties
var customProfile = ProfileBuilder.Random
    .With(p => p.FirstName = "John")
    .With(p => p.LastName = "Doe")
    .With(p => p.Email = "john.doe@example.com")
    .Build();
```

### Building from Existing Instances
```csharp
var existingProfile = ProfileFactory.Default;
var modifiedProfile = ProfileBuilder.From(existingProfile)
    .With(p => p.GithubUsername = "newusername")
    .Build();
```

### DTO Builders with Entity Mapping
```csharp
// Map from domain entity to DTO
var profile = ProfileFactory.Random;
var createDto = ProfileCreateDtoBuilder.From(profile)
    .With(dto => dto.Email = "override@example.com")
    .Build();
```

### Complex DTO Builders
```csharp
// Build DTO from multiple sources
var activity = GroupActivityFactory.Default;
var todoItems = new[] { 
    TodoItemFactory.Default, 
    TodoItemFactory.Random 
};
var detailsDto = GroupActivityDetailsDtoBuilder
    .From(activity, todoItems)
    .With(dto => dto.Title = "Updated Title")
    .Build();
```

## Common Patterns by Builder Type

### Domain Entity Builders
- Use factory presets (Default, Random, Admin, etc.)
- Simple `From()` method wrapping the entity
- Minimal custom logic

### Simple DTO Builders (Create/Patch)
- Map properties from domain entity
- `From()` accepts domain entity parameter
- Construct DTO instance explicitly

### Complex DTO Builders (Details/Aggregates)
- Accept multiple parameters (primary entity + related entities)
- Aggregate data from multiple sources
- Use `params` for variable-length related items

## Implementation Checklist

When creating a new TestDataBuilder:

1. ✅ Determine the type: Domain Entity, Simple DTO, or Complex DTO
2. ✅ Follow the appropriate naming convention
3. ✅ Create a static class in the correct namespace
4. ✅ Add using statements for domain models, DTOs, and factories
5. ✅ Implement required static properties (Default, Random, others as needed)
6. ✅ Implement the `From()` method with appropriate parameters
7. ✅ For DTOs, map properties correctly from domain entities
8. ✅ Ensure TestDataFactory dependencies exist (create if missing)
9. ✅ Verify the generic `TestDataBuilder<T>` class exists in the namespace
10. ✅ Test the builder with various usage patterns

## Decision Tree for Builder Implementation

```
Is it a Domain Entity?
├─ Yes → Use Domain Entity Builder pattern
│         - Static properties for presets
│         - From() wraps entity directly
│
└─ No → Is it a DTO?
    ├─ Yes → Does it map from a single entity?
    │   ├─ Yes → Use Simple DTO Builder pattern
    │   │         - From() maps entity to DTO
    │   │         - Explicit property mapping
    │   │
    │   └─ No → Use Complex DTO Builder pattern
    │             - From() accepts multiple parameters
    │             - Aggregates data from sources
    │
    └─ No → Consider if builder pattern is appropriate
```

## Further Considerations
- **Randomization**: Standardize randomization utilities if used across multiple builders
- **Validation**: Builders should create valid objects by default
- **Test Isolation**: The deep copy in TestDataBuilder<T> prevents test interference
- **Discoverability**: Use consistent naming to help developers find builders easily
- **Documentation**: Add XML comments for complex builders or domain-specific presets

---
*Generated on 2026-02-12*