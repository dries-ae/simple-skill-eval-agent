---
name: dotnet-test-utils-testdata-factories
description: This agent skill enables the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects. TestDataFactories use the factory pattern to provide centralized, user-friendly logic for configuring and generating test data objects, primarily for use in unit, integration, and end-to-end tests. These factories leverage the [Bogus](https://github.com/bchavez/Bogus) library to generate random, realistic data for domain entities.
---

# Skill Instructions

## Purpose
Generate static factory classes that provide consistent, reusable test data for domain entities. Each factory creates both deterministic (Default) and randomized (Random) instances to support different testing scenarios.

## Skill Capabilities
- **Generate C# static factory classes** for domain entities (e.g., `TodoItem`, `Profile`, `GroupActivity`, etc.)
- **Implement a `Default` property** for each factory, returning a deterministic, hardcoded instance with fixed values for baseline/predictable tests
- **Implement a `Random` property** for each factory, returning a randomly generated instance using Bogus for varied test scenarios
- **Implement additional named properties** (e.g., `Admin`, `Guest`) when multiple common test scenarios exist
- **Configure Bogus `Faker<T>` rules** to match the entity's properties with realistic and context-appropriate data
- **Support nested factories** for related entities (e.g., `TodoItemFactory.Default.ProfileId` references `ProfileFactory.Default.Id`)
- **Place all factories** in a central `TestData/Factories` directory within the test utilities project
- **Follow naming conventions**: `<DomainObject>Factory` (e.g., `UserFactory`, `OrderFactory`, `ProductFactory`)
- **Ensure all generated code** is idiomatic, readable, and consistent with the provided examples

## Factory Structure Template
Each factory follows this standard structure:

```csharp
using Bogus;
using [Namespace.Of.DomainEntity];

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class [EntityName]Factory
{
    // 1. GENERATOR: Private static Faker<T> for random data generation
    private static readonly Faker<[EntityName]> Generator = new Faker<[EntityName]>()
        .RuleFor(x => x.Property1, faker => ...)
        .RuleFor(x => x.Property2, faker => ...)
        // ...additional rules for all properties...
        ;

    // 2. DEFAULT: Deterministic instance with hardcoded values
    public static [EntityName] Default => new()
    {
        Property1 = /* fixed value */,
        Property2 = /* fixed value */,
        // ...all properties...
    };

    // 3. ADDITIONAL NAMED INSTANCES (optional): Common test scenarios
    public static [EntityName] AlternativeScenario => new()
    {
        Property1 = /* alternative fixed value */,
        Property2 = /* alternative fixed value */,
        // ...all properties...
    };

    // 4. RANDOM: Randomly generated instance
    public static [EntityName] Random => Generator.Generate();
}
```

### Component Breakdown

#### 1. Using Statements
- Always include `using Bogus;`
- Include the namespace of the domain entity being created
- Use the project's standard namespace: `TodoApi.Tests.Utils.TestData.Factories`

#### 2. Generator Field
- Must be `private static readonly`
- Type: `Faker<TEntity>`
- Configure with `.RuleFor()` for EVERY property of the entity
- Use appropriate Bogus methods for realistic data generation

#### 3. Default Property
- Must be a static property returning a new instance
- Use hardcoded, deterministic values
- For Guids: Use formatted strings like `new Guid("11111111-aaaa-aaaa-aaaa-111111111111")`
- For related entities: Reference other factories (e.g., `ProfileFactory.Default.Id`)
- For DateTime: Use `new DateTime()` for default or specific dates as needed
- For strings: Use descriptive placeholders like "Default Title", "Default Description"
- For booleans: Use explicit `true` or `false` values
- For collections: Use empty arrays `[]` or specific test data

#### 4. Additional Named Properties (Optional)
- Create additional static properties for common test scenarios (e.g., `Admin`, `Guest`, `Expired`)
- Each follows the same pattern as `Default` but with scenario-specific values
- Useful when tests need multiple well-known states

#### 5. Random Property
- Must be a static property
- Returns `Generator.Generate()` to create a new randomized instance


## Bogus RuleFor Mapping Guide

When configuring the `Generator`, map each property type to appropriate Bogus methods:

### Common Property Types

| Property Type | Bogus Method | Example |
|--------------|--------------|---------|
| `Guid` | `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | `.RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())` |
| `string` (name) | `faker.Person.FirstName` / `faker.Person.LastName` / `faker.Person.FullName` | `.RuleFor(x => x.FirstName, faker => faker.Person.FirstName)` |
| `string` (username) | `faker.Person.UserName` or `faker.Internet.UserName()` | `.RuleFor(x => x.Username, faker => faker.Person.UserName)` |
| `string` (email) | `faker.Person.Email` or `faker.Internet.Email()` | `.RuleFor(x => x.Email, faker => faker.Person.Email)` |
| `string` (title/short) | `faker.Lorem.Sentence(3)` | `.RuleFor(x => x.Title, faker => faker.Lorem.Sentence(3))` |
| `string` (description/long) | `faker.Rant.Review()` or `faker.Lorem.Paragraph()` | `.RuleFor(x => x.Description, faker => faker.Rant.Review())` |
| `string` (address) | `faker.Address.FullAddress()` | `.RuleFor(x => x.Address, faker => faker.Address.FullAddress())` |
| `string` (phone) | `faker.Phone.PhoneNumber()` | `.RuleFor(x => x.Phone, faker => faker.Phone.PhoneNumber())` |
| `string` (company) | `faker.Company.CompanyName()` | `.RuleFor(x => x.Company, faker => faker.Company.CompanyName())` |
| `bool` | `faker.Random.Bool()` | `.RuleFor(x => x.Completed, faker => faker.Random.Bool())` |
| `int` | `faker.Random.Int(min, max)` | `.RuleFor(x => x.Age, faker => faker.Random.Int(18, 65))` |
| `decimal` | `faker.Random.Decimal(min, max)` | `.RuleFor(x => x.Price, faker => faker.Random.Decimal(1, 1000))` |
| `DateTime` (future) | `faker.Date.Future()` | See DateTime section below |
| `DateTime` (past) | `faker.Date.Past()` | See DateTime section below |
| `DateTime` (recent) | `faker.Date.Recent()` | See DateTime section below |
| `enum` | `faker.PickRandom<TEnum>()` | `.RuleFor(x => x.Role, faker => faker.PickRandom<UserRole>())` |
| Collections | `[]` or specific generation | `.RuleFor(x => x.Roles, faker => [faker.PickRandom<UserRole>()])` |

### DateTime Handling

**IMPORTANT**: Always set `DateTimeKind.Utc` for DateTime properties to ensure consistency across time zones.

```csharp
// For future dates (e.g., DueDate)
.RuleFor(x => x.DueDate, faker =>
{
    var dt = faker.Date.Future();
    return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
})

// For past dates (e.g., CreationDate)
.RuleFor(x => x.CreationDate, faker =>
{
    var dt = faker.Date.Recent();
    return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
})

// For specific date ranges
.RuleFor(x => x.StartDate, faker =>
{
    var dt = faker.Date.Between(new DateTime(2020, 1, 1), new DateTime(2025, 12, 31));
    return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
})
```

### Related Entity References

When an entity has foreign key properties (Guid references to other entities):

```csharp
// For random instances - generate new random Guids
.RuleFor(x => x.ProfileId, faker => faker.Database.Random.Uuid())
.RuleFor(x => x.GroupActivityId, faker => Guid.NewGuid())

// For Default instances - reference other factory defaults
public static TodoItem Default => new()
{
    ProfileId = ProfileFactory.Default.Id,  // Reference related factory
    GroupActivityId = GroupActivityFactory.Default.Id,
    // ...other properties
};
```

### Collections and Arrays

```csharp
// Empty collection
.RuleFor(x => x.Tags, faker => [])

// Single random item
.RuleFor(x => x.Roles, faker => [faker.PickRandom<UserRole>()])

// Multiple random items
.RuleFor(x => x.Tags, faker => faker.Make(3, () => faker.Lorem.Word()))
```

## Specific Example for Profile Factory
```csharp
using Bogus;
using TodoApi.Core.Profiles;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class ProfileFactory
{
    private static readonly Faker<Profile> Generator = new Faker<Profile>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.FirstName, faker => faker.Person.FirstName)
        .RuleFor(x => x.LastName, faker => faker.Person.LastName)
        .RuleFor(x => x.GithubUsername, faker => faker.Person.UserName)
        .RuleFor(x => x.Email, faker => faker.Person.Email);
    
    public static Profile Default
        => new()
        {
            Id = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
            FirstName = "Default User FirstName",
            LastName = "Default User LastName",
            GithubUsername = "Default User GithubUserName",
            Email = "test@user.com",
        };
    
    public static Profile Admin
        => new()
        {
            Id = new Guid("00000000-aaaa-aaaa-aaaa-000000000000"),
            FirstName = "Default Admin FirstName",
            LastName = "Default Admin LastName",
            GithubUsername = "Default Admin GithubUserName",
            Email = "test@admin.com",
        };

    public static Profile Random
        => Generator.Generate();
}
```

## Complete Example: TodoItemFactory

This example demonstrates all concepts together:

```csharp
using Bogus;
using TodoApi.Core.TodoItems;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class TodoItemFactory
{
    private static readonly Faker<TodoItem> Generator = new Faker<TodoItem>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.ProfileId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Title, faker => faker.Lorem.Sentence(3))
        .RuleFor(x => x.Description, faker => faker.Rant.Review())
        .RuleFor(x => x.Completed, faker => faker.Random.Bool())
        .RuleFor(x => x.DueDate, faker =>
        {
            var dt = faker.Date.Future();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.CreationDate, faker => {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static TodoItem Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            ProfileId = ProfileFactory.Default.Id,
            Title = "Default Title",
            Description = "Default Description",
            Completed = false,
            DueDate = new DateTime(),
            CreationDate = new DateTime()
        };

    public static TodoItem Random
        => Generator.Generate();
}
```

## Usage Guidelines

### When to Use Default
- **Baseline tests**: When you need predictable, repeatable data
- **Relationship tests**: When testing relationships between entities using known IDs
- **Edge case tests**: When specific property values are required for a test scenario
- **Assertion tests**: When you need to verify exact values

### When to Use Random
- **Fuzzy tests**: Testing logic that should work with any valid data
- **Volume tests**: Creating multiple unique instances
- **Property-based tests**: Testing that properties hold regardless of specific values
- **Avoiding test brittleness**: When exact values don't matter

### When to Create Additional Named Properties
- **Role-based scenarios**: e.g., `Admin`, `Guest`, `Member`
- **State-based scenarios**: e.g., `Expired`, `Active`, `Pending`
- **Permission scenarios**: e.g., `ReadOnly`, `FullAccess`

Example:
```csharp
public static Profile Admin => new()
{
    Id = new Guid("00000000-aaaa-aaaa-aaaa-000000000000"),
    FirstName = "Default Admin FirstName",
    LastName = "Default Admin LastName",
    GithubUsername = "Default Admin GithubUserName",
    Email = "test@admin.com",
};
```

## Usage
- Use `Default` for deterministic, repeatable test data
- Use `Random` for tests requiring varied or randomized data
- Extend factories as new properties or entities are introduced

## Best Practices

### General Guidelines
- **One factory per domain entity**: Each domain entity should have exactly one factory class
- **Complete property coverage**: Configure `.RuleFor()` for EVERY property in the Generator
- **Consistent naming**: Follow the pattern `[EntityName]Factory`
- **Centralized location**: Place all factories in `TestData/Factories` directory
- **Namespace consistency**: Use `[ProjectName].Tests.Utils.TestData.Factories`

### GUID Generation
- **For Default properties**: Use hardcoded, deterministic GUIDs with recognizable patterns
  - Example: `new Guid("11111111-aaaa-aaaa-aaaa-111111111111")`
  - Use different patterns per entity: `11111111...` for TodoItem, `22222222...` for Profile, etc.
- **For Generator RuleFor**: Use `faker.Database.Random.Uuid()` or `Guid.NewGuid()`

### DateTime Values
- **Always specify DateTimeKind.Utc** for generated DateTimes
- **For Default properties**: Use `new DateTime()` for default/zero values or specific dates
- **For Generator RuleFor**: Extract components and reconstruct with UTC kind

### String Values
- **For Default properties**: Use descriptive, readable placeholders
  - Good: `"Default Title"`, `"Default User FirstName"`
  - Avoid: `"test"`, `"foo"`, `"string1"`
- **For Generator RuleFor**: Use contextually appropriate Bogus methods
  - Names: `faker.Person.FirstName`, `faker.Person.LastName`
  - Titles: `faker.Lorem.Sentence(3)`
  - Descriptions: `faker.Rant.Review()` or `faker.Lorem.Paragraph()`

### Related Entity References
- **For Default properties**: Always reference other factory defaults
  - Example: `ProfileId = ProfileFactory.Default.Id`
  - This ensures referential integrity in tests
- **For Generator RuleFor**: Generate new random GUIDs
  - Example: `.RuleFor(x => x.ProfileId, faker => faker.Database.Random.Uuid())`

### Collections
- **For Default properties**: Use empty collections `[]` unless specific data is needed
- **For Generator RuleFor**: Generate appropriate random collections

### Code Organization
- Keep Generator field at the top of the class
- Order static properties: Default first, then additional named properties, Random last
- Maintain consistent formatting and indentation

## References
- [Bogus Documentation](https://github.com/bchavez/Bogus)
- [Bogus API Reference](https://github.com/bchavez/Bogus#api)
- Example factories in this project: `TodoItemFactory`, `ProfileFactory`, `GroupActivityFactory`, `GroupActivityItemFactory`, `UserFactory`

## Additional Factory Examples

### GroupActivityFactory
```csharp
using Bogus;
using TodoApi.Core.GroupActivities;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class GroupActivityFactory
{
    private static readonly Faker<GroupActivity> Generator = new Faker<GroupActivity>()
        .RuleFor(x => x.Id, faker => Guid.NewGuid())
        .RuleFor(x => x.Title, faker => faker.Lorem.Sentence(3))
        .RuleFor(x => x.Description, faker => faker.Rant.Review())
        .RuleFor(x => x.DueDate, faker =>
        {
            var dt = faker.Date.Future();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.CreationDate, faker => {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static GroupActivity Default
        => new()
        {
            Id = new Guid("33333333-cccc-cccc-cccc-333333333333"),
            Title = "Default Title",
            Description = "Default Description",
            DueDate = new DateTime(),
            CreationDate = new DateTime()
        };

    public static GroupActivity Random
        => Generator.Generate();
}
```

### UserFactory (with Collection Properties)
```csharp
using Bogus;
using TodoApi.Core.Auth;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class UserFactory
{
    private static readonly Faker<User> Generator = new Faker<User>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Email, faker => faker.Internet.Email())
        .RuleFor(x => x.Roles, faker => [faker.PickRandom<UserRole>()]);

    public static User Default
        => new() {
            Id = ProfileFactory.Default.Id,
            Email = ProfileFactory.Default.Email,
            Roles = [UserRole.Default]
        };

    public static User Admin
        => new() {
            Id = ProfileFactory.Admin.Id,
            Email = ProfileFactory.Admin.Email,
            Roles = [UserRole.Admin]
        };
    
    public static User Random
        => Generator.Generate();
}
```

### GroupActivityItemFactory (with Multiple Related Entities)
```csharp
using Bogus;
using TodoApi.Core.GroupActivities;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class GroupActivityItemFactory
{
    private static readonly Faker<GroupActivityItem> Generator = new Faker<GroupActivityItem>()
        .RuleFor(x => x.Id, faker => Guid.NewGuid())
        .RuleFor(x => x.GroupActivityId, faker => Guid.NewGuid())
        .RuleFor(x => x.ProfileId, faker => Guid.NewGuid())
        .RuleFor(x => x.TodoItemId, faker => Guid.NewGuid());

    public static GroupActivityItem Default
        => new()
        {
            Id = new Guid("44444444-dddd-dddd-dddd-444444444444"),
            GroupActivityId = GroupActivityFactory.Default.Id,
            ProfileId = ProfileFactory.Default.Id,
            TodoItemId = TodoItemFactory.Default.Id
        };

    public static GroupActivityItem Random
        => Generator.Generate();
}
```

---
*Generated on 2026-02-12*