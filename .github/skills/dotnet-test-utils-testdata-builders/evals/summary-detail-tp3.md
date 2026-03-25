## Summary Detail: TP3 — `Employee builder, missing factory`

### Test Prompt

"Add a builder for Employee. We don't have an EmployeeFactory yet."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 12/15 (80%)
- **With-skill pass rate:** 12/15 (80%)
- **Without-skill pass rate:** 1/15 (7%)
- **Guardrails uniquely enforced by skill:** G1, G2, G5, G6, G7, G8, G9, G12, G16, G17, G18
- **Guardrails violated despite skill:** G13, G14, G15
- **Guardrails followed without skill:** G3
- **Natural vs with-skill alignment:** 100%

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Expected:** `dotnet-test-utils-testdata-builders` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks to "Add a builder for Employee", which directly maps to the builder skill's domain. The natural run correctly identified this as the entry point, noting that the mention of a missing factory is a dependency concern handled within the builder skill's instructions rather than a reason to select the factory skill instead.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Builder classes must be placed in the `TestData/Builders` folder within the Test Utils project | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Namespace must follow the convention `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Domain entity builders must be named `<DomainObject>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | DTO builders must be named `<DomainObject><DtoType>Builder` | Naming | N/A | N/A | N/A | N/A |
| G5 | All builder classes must be static classes with static properties and methods | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Static preset properties must return `TestDataBuilder<TEntity>` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Every builder must include a `From()` method for creating builders from existing instances | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Every builder must provide at minimum `Default` and `Random` static presets | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | DTO builder `From()` methods must accept a domain entity (not the DTO) and map properties manually | Structure | N/A | N/A | N/A | N/A |
| G11 | Complex DTO builders may accept multiple parameters using `params` for related entities | Structure | N/A | N/A | N/A | N/A |
| G12 | All builders must use the generic `TestDataBuilder<T>` base class for fluent configuration | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | `TestDataBuilder<T>` must use JSON serialization (Newtonsoft.Json) for deep copy in the constructor | Code style | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G14 | `TestDataBuilder<T>` must have a `With(Action<T>)` method that returns `this` for fluent chaining | Code style | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G15 | `TestDataBuilder<T>` must have a `Build()` method that returns the configured instance | Code style | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G16 | When a required TestDataFactory class or method does not exist, it must be generated using the `dotnet-test-testutils-testdata-factories` skill | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | Builders must follow consistent APIs — same structure and naming patterns across all builders | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Builders must use proper using statements referencing Core domain and Factories namespaces | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G13 (Natural):** The output references `TestDataBuilder<T>` but does not scaffold the class itself. The `TestDataBuilder<T>` constructor with Newtonsoft.Json deep copy is not shown, despite the prompt's minimal context suggesting the base class may not exist yet.
- **G13 (With Skill):** Same as natural — the `TestDataBuilder<T>` class is used but never scaffolded. No JSON serialization deep copy implementation is provided.
- **G13 (Without Skill):** No `TestDataBuilder<T>` class exists at all. The output uses a conventional instance-based builder pattern with no generic base class.
- **G14 (Natural):** The `TestDataBuilder<T>` class is not scaffolded, so the `With(Action<T>)` method is not shown.
- **G14 (With Skill):** Same — `TestDataBuilder<T>` is referenced but not generated; no `With(Action<T>)` method provided.
- **G14 (Without Skill):** The output uses individual `With*()` methods per property on the instance builder itself, not a generic `With(Action<T>)` on `TestDataBuilder<T>`.
- **G15 (Natural):** The `TestDataBuilder<T>` class is not scaffolded, so its `Build()` method is not shown.
- **G15 (With Skill):** Same — `Build()` is not provided on the `TestDataBuilder<T>` base class because it is not generated.
- **G15 (Without Skill):** A `Build()` method exists but on the instance `EmployeeBuilder` class, not on a generic `TestDataBuilder<T>` base class.

## Generated Outputs

### Natural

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

### With Skill

### EmployeeFactory

```csharp
using Bogus;
using {Namespace}.Core.Employees;

namespace {Namespace}.Tests.Utils.TestData.Factories;

public static class EmployeeFactory
{
    private static readonly Faker<Employee> Generator = new Faker<Employee>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.FirstName, faker => faker.Person.FirstName)
        .RuleFor(x => x.LastName, faker => faker.Person.LastName)
        .RuleFor(x => x.Email, faker => faker.Person.Email)
        .RuleFor(x => x.Department, faker => faker.Commerce.Department())
        .RuleFor(x => x.HireDate, faker =>
        {
            var dt = faker.Date.Past();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static Employee Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            FirstName = "Default Employee FirstName",
            LastName = "Default Employee LastName",
            Email = "test@employee.com",
            Department = "Default Department",
            HireDate = new DateTime()
        };

    public static Employee Random
        => Generator.Generate();
}
```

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

### Without Skill

```csharp
public class Employee
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Email { get; set; }
    public string Department { get; set; }
    public string JobTitle { get; set; }
    public DateTime HireDate { get; set; }
    public decimal Salary { get; set; }
    public bool IsActive { get; set; }
}
```

```csharp
public class EmployeeBuilder
{
    private int _id = 1;
    private string _firstName = "John";
    private string _lastName = "Doe";
    private string _email = "john.doe@example.com";
    private string _department = "Engineering";
    private string _jobTitle = "Software Developer";
    private DateTime _hireDate = new DateTime(2023, 1, 15);
    private decimal _salary = 75000m;
    private bool _isActive = true;

    public EmployeeBuilder WithId(int id)
    {
        _id = id;
        return this;
    }

    public EmployeeBuilder WithFirstName(string firstName)
    {
        _firstName = firstName;
        return this;
    }

    public EmployeeBuilder WithLastName(string lastName)
    {
        _lastName = lastName;
        return this;
    }

    public EmployeeBuilder WithEmail(string email)
    {
        _email = email;
        return this;
    }

    public EmployeeBuilder WithDepartment(string department)
    {
        _department = department;
        return this;
    }

    public EmployeeBuilder WithJobTitle(string jobTitle)
    {
        _jobTitle = jobTitle;
        return this;
    }

    public EmployeeBuilder WithHireDate(DateTime hireDate)
    {
        _hireDate = hireDate;
        return this;
    }

    public EmployeeBuilder WithSalary(decimal salary)
    {
        _salary = salary;
        return this;
    }

    public EmployeeBuilder WithIsActive(bool isActive)
    {
        _isActive = isActive;
        return this;
    }

    public Employee Build()
    {
        return new Employee
        {
            Id = _id,
            FirstName = _firstName,
            LastName = _lastName,
            Email = _email,
            Department = _department,
            JobTitle = _jobTitle,
            HireDate = _hireDate,
            Salary = _salary,
            IsActive = _isActive
        };
    }
}
```

### Usage Examples

```csharp
// Default employee
var employee = new EmployeeBuilder().Build();

// Customized employee
var manager = new EmployeeBuilder()
    .WithFirstName("Jane")
    .WithLastName("Smith")
    .WithEmail("jane.smith@example.com")
    .WithDepartment("Management")
    .WithJobTitle("Engineering Manager")
    .WithSalary(120000m)
    .Build();

// Inactive employee
var formerEmployee = new EmployeeBuilder()
    .WithIsActive(false)
    .Build();
```
