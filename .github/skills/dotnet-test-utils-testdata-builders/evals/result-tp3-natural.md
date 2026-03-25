# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a builder for Employee. We don't have an EmployeeFactory yet."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks to "Add a builder for Employee", which directly maps to the **dotnet-test-utils-testdata-builders** skill. This skill provides "comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions using the builder pattern." The word "builder" in the prompt is an exact match for the skill's core domain.

I also considered **dotnet-test-utils-testdata-factories** because the prompt mentions "We don't have an EmployeeFactory yet." However, the primary request is for a *builder*, and the builder skill itself covers the scenario of missing factories — its instructions state: "When the required Test Data Factory class does not exist, generate the required class using the dotnet-test-testutils-testdata-factories skill." This means the builder skill is the correct entry point, and it will handle orchestrating the factory creation as a dependency.

No other skills were considered a match:
- `dotnet-dev-handler` and `dotnet-dev-http-controller` deal with production code, not test utilities.
- `dotnet-test-unit-integration` covers test structure, not test data utilities.
- `dotnet-test-utils-testdoubles-fakes` and `dotnet-test-utils-validation-methods` cover different test utility concerns.
- `skill-evals` and `agent-customization` are meta-skills unrelated to code generation.

## Generated Output

### EmployeeBuilder

```csharp
using {Namespace}.Core.Employees;
using {Namespace}.Tests.Utils.TestData.Factories;

namespace {Namespace}.Tests.Utils.TestData.Builders;

public static class EmployeeBuilder
{
    public static TestDataBuilder<Employee> Default
        => new(EmployeeFactory.Default);

    public static TestDataBuilder<Employee> Random
        => new(EmployeeFactory.Random);

    public static TestDataBuilder<Employee> From(Employee entity)
    {
        return new TestDataBuilder<Employee>(entity);
    }
}
```

### EmployeeFactory (missing dependency — generated per skill instructions)

Since the prompt states there is no `EmployeeFactory` yet, the builder skill instructs to generate the required factory class. Below is the factory generated following the **dotnet-test-utils-testdata-factories** skill conventions:

```csharp
using Bogus;
using {Namespace}.Core.Employees;

namespace {Namespace}.Tests.Utils.TestData.Factories;

public static class EmployeeFactory
{
    private static readonly Faker _faker = new();

    public static Employee Default => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000001"),
        FirstName = "John",
        LastName = "Doe",
        Email = "john.doe@example.com"
    };

    public static Employee Random => new()
    {
        Id = _faker.Random.Guid(),
        FirstName = _faker.Name.FirstName(),
        LastName = _faker.Name.LastName(),
        Email = _faker.Internet.Email()
    };
}
```
