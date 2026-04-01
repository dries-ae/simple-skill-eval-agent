# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a TestDataBuilder for Employee."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 25, 2026

## Generated Output

### File: `Tests.Utils/TestData/Builders/EmployeeBuilder.cs`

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

    public static TestDataBuilder<Employee> From(Employee employee)
    {
        return new TestDataBuilder<Employee>(employee);
    }
}
```

### Usage Examples

```csharp
// Build with default values
var defaultEmployee = EmployeeBuilder.Default.Build();

// Build with random values
var randomEmployee = EmployeeBuilder.Random.Build();

// Customize specific properties
var customEmployee = EmployeeBuilder.Default
    .With(e => e.FirstName = "Jane")
    .With(e => e.LastName = "Smith")
    .Build();

// Build from an existing instance
var existingEmployee = EmployeeBuilder.Default.Build();
var clonedEmployee = EmployeeBuilder.From(existingEmployee)
    .With(e => e.Email = "modified@example.com")
    .Build();
```

### Notes

- `EmployeeBuilder` is a **static class** following the naming convention `<DomainObject>Builder`.
- It delegates to `EmployeeFactory.Default` and `EmployeeFactory.Random` for base instances, as required by the skill's factory dependency guideline.
- It provides the minimum required presets: `Default` and `Random`.
- It includes a `From()` method accepting an `Employee` entity for customization scenarios.
- If `EmployeeFactory` does not yet exist, it should be generated using the `dotnet-test-utils-testdata-factories` skill.
- The builder relies on the generic `TestDataBuilder<T>` base class for fluent configuration, deep copying, and the `With()`/`Build()` API.
