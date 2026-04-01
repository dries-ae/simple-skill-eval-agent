# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on an HR management system called StaffApi and I already have TestDataBuilders and Fakes wired up. Now I need validation extensions for the `Employee` entity and a `DepartmentDetailsDto` that aggregates department info along with a collection of related employee IDs and profile IDs drawn from associated Employee objects."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

### Employee Entity (assumed shape)

```csharp
namespace StaffApi.Domain.Employees;

public class Employee
{
    public Guid Id { get; set; }
    public Guid ProfileId { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public Guid DepartmentId { get; set; }
    public DateTime HireDate { get; set; }
    public string Position { get; set; } = string.Empty;
    public bool IsActive { get; set; }
}
```

### DepartmentDetailsDto (assumed shape)

```csharp
namespace StaffApi.Application.Departments;

public class DepartmentDetailsDto
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public IReadOnlyCollection<Guid> EmployeeIds { get; set; } = Array.Empty<Guid>();
    public IReadOnlyCollection<Guid> ProfileIds { get; set; } = Array.Empty<Guid>();
}
```

### Validation Extensions for Employee

```csharp
using FluentAssertions;
using StaffApi.Domain.Employees;

namespace StaffApi.Tests.Validation;

public static class EmployeeValidationExtensions
{
    public static Employee ShouldHaveId(this Employee employee, Guid expectedId)
    {
        employee.Id.Should().Be(expectedId);
        return employee;
    }

    public static Employee ShouldHaveProfileId(this Employee employee, Guid expectedProfileId)
    {
        employee.ProfileId.Should().Be(expectedProfileId);
        return employee;
    }

    public static Employee ShouldHaveFirstName(this Employee employee, string expectedFirstName)
    {
        employee.FirstName.Should().Be(expectedFirstName);
        return employee;
    }

    public static Employee ShouldHaveLastName(this Employee employee, string expectedLastName)
    {
        employee.LastName.Should().Be(expectedLastName);
        return employee;
    }

    public static Employee ShouldHaveEmail(this Employee employee, string expectedEmail)
    {
        employee.Email.Should().Be(expectedEmail);
        return employee;
    }

    public static Employee ShouldHaveDepartmentId(this Employee employee, Guid expectedDepartmentId)
    {
        employee.DepartmentId.Should().Be(expectedDepartmentId);
        return employee;
    }

    public static Employee ShouldHaveHireDate(this Employee employee, DateTime expectedHireDate)
    {
        employee.HireDate.Should().Be(expectedHireDate);
        return employee;
    }

    public static Employee ShouldHavePosition(this Employee employee, string expectedPosition)
    {
        employee.Position.Should().Be(expectedPosition);
        return employee;
    }

    public static Employee ShouldBeActive(this Employee employee)
    {
        employee.IsActive.Should().BeTrue();
        return employee;
    }

    public static Employee ShouldBeInactive(this Employee employee)
    {
        employee.IsActive.Should().BeFalse();
        return employee;
    }

    public static Employee ShouldBeEquivalentTo(this Employee actual, Employee expected)
    {
        actual.Id.Should().Be(expected.Id);
        actual.ProfileId.Should().Be(expected.ProfileId);
        actual.FirstName.Should().Be(expected.FirstName);
        actual.LastName.Should().Be(expected.LastName);
        actual.Email.Should().Be(expected.Email);
        actual.DepartmentId.Should().Be(expected.DepartmentId);
        actual.HireDate.Should().Be(expected.HireDate);
        actual.Position.Should().Be(expected.Position);
        actual.IsActive.Should().Be(expected.IsActive);
        return actual;
    }
}
```

### Validation Extensions for DepartmentDetailsDto

```csharp
using FluentAssertions;
using StaffApi.Application.Departments;
using StaffApi.Domain.Employees;

namespace StaffApi.Tests.Validation;

public static class DepartmentDetailsDtoValidationExtensions
{
    public static DepartmentDetailsDto ShouldHaveId(this DepartmentDetailsDto dto, Guid expectedId)
    {
        dto.Id.Should().Be(expectedId);
        return dto;
    }

    public static DepartmentDetailsDto ShouldHaveName(this DepartmentDetailsDto dto, string expectedName)
    {
        dto.Name.Should().Be(expectedName);
        return dto;
    }

    public static DepartmentDetailsDto ShouldHaveDescription(this DepartmentDetailsDto dto, string expectedDescription)
    {
        dto.Description.Should().Be(expectedDescription);
        return dto;
    }

    public static DepartmentDetailsDto ShouldHaveEmployeeIds(this DepartmentDetailsDto dto, params Guid[] expectedEmployeeIds)
    {
        dto.EmployeeIds.Should().BeEquivalentTo(expectedEmployeeIds);
        return dto;
    }

    public static DepartmentDetailsDto ShouldHaveProfileIds(this DepartmentDetailsDto dto, params Guid[] expectedProfileIds)
    {
        dto.ProfileIds.Should().BeEquivalentTo(expectedProfileIds);
        return dto;
    }

    public static DepartmentDetailsDto ShouldHaveEmployeeCount(this DepartmentDetailsDto dto, int expectedCount)
    {
        dto.EmployeeIds.Should().HaveCount(expectedCount);
        return dto;
    }

    public static DepartmentDetailsDto ShouldContainEmployeeId(this DepartmentDetailsDto dto, Guid employeeId)
    {
        dto.EmployeeIds.Should().Contain(employeeId);
        return dto;
    }

    public static DepartmentDetailsDto ShouldContainProfileId(this DepartmentDetailsDto dto, Guid profileId)
    {
        dto.ProfileIds.Should().Contain(profileId);
        return dto;
    }

    public static DepartmentDetailsDto ShouldMatchEmployees(this DepartmentDetailsDto dto, IEnumerable<Employee> expectedEmployees)
    {
        var employees = expectedEmployees.ToList();
        dto.EmployeeIds.Should().BeEquivalentTo(employees.Select(e => e.Id));
        dto.ProfileIds.Should().BeEquivalentTo(employees.Select(e => e.ProfileId));
        return dto;
    }

    public static DepartmentDetailsDto ShouldBeEquivalentTo(this DepartmentDetailsDto actual, DepartmentDetailsDto expected)
    {
        actual.Id.Should().Be(expected.Id);
        actual.Name.Should().Be(expected.Name);
        actual.Description.Should().Be(expected.Description);
        actual.EmployeeIds.Should().BeEquivalentTo(expected.EmployeeIds);
        actual.ProfileIds.Should().BeEquivalentTo(expected.ProfileIds);
        return actual;
    }
}
```
