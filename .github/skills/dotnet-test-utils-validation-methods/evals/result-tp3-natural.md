# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on an HR management system called StaffApi and I already have TestDataBuilders and Fakes wired up. Now I need validation extensions for the `Employee` entity and a `DepartmentDetailsDto` that aggregates department info along with a collection of related employee IDs and profile IDs drawn from associated Employee objects."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-validation-methods`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks for "validation extensions" — reusable assertion helper methods used in automated tests. This maps directly to the `dotnet-test-utils-validation-methods` skill, which is described as enabling "AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects." No other skill matches this request:

- `dotnet-dev-handler` and `dotnet-dev-http-controller` are about production code, not test utilities.
- `dotnet-test-unit-integration` is about writing tests themselves, not shared validation helpers.
- `dotnet-test-utils-testdata-builders`, `dotnet-test-utils-testdata-factories`, and `dotnet-test-utils-testdoubles-fakes` are about test data construction and faking, not validation.
- `skill-evals` is about evaluating skills.

The prompt also mentions a `DepartmentDetailsDto` that aggregates department info with collections of employee IDs and profile IDs from associated `Employee` objects — this is the "Complex Entity Validation with Relationships" pattern documented in the skill (analogous to the `GroupActivityDetailsDtoValidation` example).

## Generated Output

### `EmployeeValidation.cs`

```csharp
using FluentAssertions;
using StaffApi.Adapters.HttpControllers.Employees;
using StaffApi.Core.Employees;

namespace StaffApi.Tests.Utils.Validation;

public static class EmployeeValidation
{
    public static bool ValidateContent(this Employee actual, Employee expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    public static bool ValidateContent(this Employee actual, EmployeeCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        actual.Id.Should().NotBeEmpty();
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        return true;
    }

    public static bool ValidateContent(this Employee actual, EmployeePatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    public static bool ValidateContent(this Employee actual, EmployeePutDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

### `DepartmentDetailsDtoValidation.cs`

```csharp
using FluentAssertions;
using StaffApi.Adapters.HttpControllers.Departments;
using StaffApi.Core.Departments;
using StaffApi.Core.Employees;

namespace StaffApi.Tests.Utils.Validation;

public static class DepartmentDetailsDtoValidation
{
    public static bool ValidateContent(
        this DepartmentDetailsDto departmentDetailsDto,
        Department department,
        Employee employee)
    {
        return ValidateContent(departmentDetailsDto, department, [employee]);
    }

    public static bool ValidateContent(
        this DepartmentDetailsDto departmentDetailsDto,
        Department department,
        IEnumerable<Employee> employees)
    {
        departmentDetailsDto.Id.Should().Be(department.Id);
        departmentDetailsDto.Name.Should().Be(department.Name);
        departmentDetailsDto.EmployeeIds.Should().Contain(employees.Select(x => x.Id));
        departmentDetailsDto.ProfileIds.Should().BeEquivalentTo(employees.Select(x => x.ProfileId));
        return true;
    }
}
```
