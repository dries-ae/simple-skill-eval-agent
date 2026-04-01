# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I'm working on an HR management system called StaffApi and I already have TestDataBuilders and Fakes wired up. Now I need validation extensions for the `Employee` entity and a `DepartmentDetailsDto` that aggregates department info along with a collection of related employee IDs and profile IDs drawn from associated Employee objects."
- **Skill:** `dotnet-test-utils-validation-methods`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run, and the with-skill output demonstrates 92% guardrail compliance (12/13) compared to only 38% (5/13) for the without-skill output — a delta of 54 percentage points. Seven guardrails (G1, G4, G5, G6, G8, G9, G10) were uniquely enforced by the skill, with only G14 (partial vs exact collection matching) violated.

## Summary

- **Total guardrails evaluated:** 15 (13 applicable, 2 N/A)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 13/13 (100%)
- **With-skill pass rate:** 12/13 (92%)
- **Without-skill pass rate:** 5/13 (38%)
- **Guardrails uniquely enforced by skill:** G1, G4, G5, G6, G8, G9, G10
- **Guardrails violated despite skill:** G14
- **Guardrails followed without skill:** G2, G3, G7, G13, G15
- **Natural vs with-skill alignment:** 92% (12/13 guardrails agree)

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-validation-methods`
- **Expected selection:** `dotnet-test-utils-validation-methods` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for "validation extensions" for test automation, which maps directly to the `dotnet-test-utils-validation-methods` skill. The runner correctly identified this despite contextual mentions of TestDataBuilders and Fakes (which belong to other skills), selecting based on the primary request rather than the background context.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class name follows `{Type}Validation` pattern | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Class declared as `public static class` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G3 | Methods are `public static` extension methods with `this` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | Every method returns `bool` and always returns `true` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Namespace follows `{ProjectName}.Tests.Utils.Validation` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | File placed in `Tests.Utils/Validation/` folder | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Uses FluentAssertions for all assertion logic | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G8 | Method overloading (same name, different parameter types) | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Intent-based method names (`ValidateContent`, etc.) | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | `BeEquivalentTo` for structural comparison | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Validate generated properties (Id, timestamps) | Required elements | N/A | N/A | N/A | N/A |
| G12 | Method chaining between overloads with optional params | Code style | N/A | N/A | N/A | N/A |
| G13 | One validation class per entity or DTO type | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G14 | `BeEquivalentTo` for exact + `Contain` for partial collection matches | Code style | ✅ Pass | ❌ Fail | ❌ Fail | None |
| G15 | LINQ `Select()` projections for collection property validation | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |

### Guardrail Failure Details

- **G1:** Class name must follow `{Type}Validation` pattern — classes should be named `EmployeeValidation` and `DepartmentDetailsDtoValidation`.
    - **(Without-skill):** Classes are named `EmployeeValidationExtensions` and `DepartmentDetailsDtoValidationExtensions`, appending `Extensions` instead of using the `{Type}Validation` pattern.

- **G4:** Every validation method must return `bool` and always return `true` — methods should have `bool` return type and end with `return true;`.
    - **(Without-skill):** All methods return the entity/DTO type (`Employee` or `DepartmentDetailsDto`) instead of `bool`, using a fluent chaining pattern that returns `this` rather than `return true;`.

- **G5:** Namespace must follow `{ProjectName}.Tests.Utils.Validation` — namespace should be `StaffApi.Tests.Utils.Validation`.
    - **(Without-skill):** Uses namespace `StaffApi.Tests.Validation`, missing the `.Utils` segment.

- **G6:** File must be placed in the `Tests.Utils/Validation/` folder — files should be located under `Tests.Utils/Validation/`.
    - **(Without-skill):** No folder path is specified, and the namespace `StaffApi.Tests.Validation` implies a `Tests/Validation/` folder rather than `Tests.Utils/Validation/`.

- **G8:** Use method overloading (same method name, different parameter types) — validation methods for the same intent should share a name and differ by parameter type.
    - **(Without-skill):** Each validation is a uniquely named method (`ShouldHaveId`, `ShouldHaveFirstName`, `ShouldBeEquivalentTo`, `ShouldMatchEmployees`, etc.) — no method overloading is used.

- **G9:** Method names must be intent-based (`ValidateContent` for entity/DTO content) — the primary validation method name for content comparison should be `ValidateContent`.
    - **(Without-skill):** Uses property-specific names like `ShouldHaveId`, `ShouldHaveFirstName`, `ShouldBeEquivalentTo`, `ShouldMatchEmployees`, etc., none of which follow the intent-based naming convention.

- **G10:** Use `BeEquivalentTo` for structural comparison when source and target structures match — entity-to-entity comparison should use `.Should().BeEquivalentTo(expected)`.
    - **(Without-skill):** The `ShouldBeEquivalentTo` method performs property-by-property assertions (`actual.Id.Should().Be(expected.Id)`, etc.) instead of using `.Should().BeEquivalentTo(expected)` for structural comparison.

- **G14:** Use `BeEquivalentTo` for exact collection matches and `Contain` for partial/subset collection matches — the `DepartmentDetailsDto` validation should use `Contain` for `EmployeeIds` (partial match, department may have more employees) and `BeEquivalentTo` for `ProfileIds` (exact match against provided employees).
    - **(With-skill):** Uses `BeEquivalentTo` for both `EmployeeIds` and `ProfileIds`, not differentiating between exact and partial collection match scenarios. Does not demonstrate `Contain` for partial collection matches.
    - **(Without-skill):** The primary `ShouldMatchEmployees` method uses `BeEquivalentTo` for both collections. While separate `ShouldContainEmployeeId` / `ShouldContainProfileId` methods use `Contain`, they operate on single elements rather than subcollections, not demonstrating the partial collection match pattern.

## Generated Outputs
### Natural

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

### With Skill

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

### Without Skill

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
