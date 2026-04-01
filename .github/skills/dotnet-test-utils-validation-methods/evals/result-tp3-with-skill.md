# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on an HR management system called StaffApi and I already have TestDataBuilders and Fakes wired up. Now I need validation extensions for the `Employee` entity and a `DepartmentDetailsDto` that aggregates department info along with a collection of related employee IDs and profile IDs drawn from associated Employee objects."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 25, 2026

## Generated Output

### File: `Tests.Utils/Validation/EmployeeValidation.cs`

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

### File: `Tests.Utils/Validation/DepartmentDetailsDtoValidation.cs`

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
        departmentDetailsDto.EmployeeIds.Should().BeEquivalentTo(employees.Select(x => x.Id));
        departmentDetailsDto.ProfileIds.Should().BeEquivalentTo(employees.Select(x => x.ProfileId));
        return true;
    }
}
```
