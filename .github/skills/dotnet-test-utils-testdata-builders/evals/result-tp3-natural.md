# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a TestDataBuilder for Employee."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt "Add a TestDataBuilder for Employee" directly requests the creation of a TestDataBuilder class. Among the available skills, `dotnet-test-utils-testdata-builders` is the clear match — its description states it "provides comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions" and covers "creating builder classes that use the builder pattern to construct, configure, and customize test data objects." No other skill addresses TestDataBuilder creation. Skills like `dotnet-test-utils-testdata-factories` deal with factories (not builders), and the remaining skills cover controllers, handlers, test doubles, validation methods, or test execution — none of which match this prompt.

## Generated Output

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
var existingEmployee = GetExistingEmployee();
var modifiedEmployee = EmployeeBuilder.From(existingEmployee)
    .With(e => e.Email = "updated@example.com")
    .Build();
```

### Note on Dependencies

This builder depends on an `EmployeeFactory` class that provides `Default` and `Random` static properties returning `Employee` instances. If `EmployeeFactory` does not yet exist, it should be created following the `dotnet-test-utils-testdata-factories` skill guidelines.
