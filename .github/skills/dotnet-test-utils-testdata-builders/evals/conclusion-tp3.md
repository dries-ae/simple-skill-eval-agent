# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Add a TestDataBuilder for Employee."
- **Skill:** `dotnet-test-utils-testdata-builders`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and both the natural and with-skill outputs demonstrate 92.9% guardrail compliance, compared to just 7.1% for the without-skill output. The skill enforces 12 out of 14 applicable guardrails that the without-skill output violates, clearly demonstrating its value for generating TestDataBuilder classes that follow the project's conventions.

## Summary

- **Total guardrails evaluated:** 19 (14 applicable, 5 N/A)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 13/14 (92.9%)
- **With-skill pass rate:** 13/14 (92.9%)
- **Without-skill pass rate:** 1/14 (7.1%)
- **Guardrails uniquely enforced by skill:** G3, G4, G5, G6, G7, G8, G11, G13, G14, G15, G17, G18
- **Guardrails violated despite skill:** G12
- **Guardrails followed without skill:** G1
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** `dotnet-test-utils-testdata-builders` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt "Add a TestDataBuilder for Employee" directly references TestDataBuilder creation, which is the core domain of the `dotnet-test-utils-testdata-builders` skill. The runner correctly identified this match despite the prompt's brevity.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Domain entity builders must be named `<DomainObject>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | DTO builders must be named `<DomainObject><DtoType>Builder` | Naming | N/A | N/A | N/A | N/A |
| G3 | Builders must reside in namespace `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | All builder classes must be static classes with static properties and methods | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Builders must use the generic `TestDataBuilder<T>` base class to wrap instances | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Domain entity builders must provide static properties returning `TestDataBuilder<TEntity>` for common presets | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Domain entity builders must include a `From({EntityName} entity)` method wrapping in `TestDataBuilder<T>` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | DTO builders must include a `From({EntityName} entity)` method mapping to DTO | Required elements | N/A | N/A | N/A | N/A |
| G10 | DTO builders must manually construct the DTO with property mappings in `From` | Required elements | N/A | N/A | N/A | N/A |
| G11 | Builders must provide at minimum `Default` and `Random` static presets | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | `TestDataBuilder<T>` must create deep copy via JSON serialization (Newtonsoft.Json) in constructor | Required elements | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G13 | `TestDataBuilder<T>` must have a `With(Action<T> update)` method for fluent chaining | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | `TestDataBuilder<T>` must have a `Build()` method returning the configured instance | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Builders must be located in `TestData/Builders` folder within Test Utils project | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | When TestDataFactory doesn't exist, generate it using the factories skill | Architecture | N/A | N/A | N/A | N/A |
| G17 | Use expression-bodied properties (`=>`) for preset definitions | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Builder classes must not be instantiable — only static members allowed | Prohibited patterns | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Complex DTO builders may accept multiple parameters in `From` | Structure | N/A | N/A | N/A | N/A |

### Guardrail Failure Details

- **G3:** Builders must reside in namespace `{ProjectName}.Tests.Utils.TestData.Builders` — expected a namespace declaration following the `Tests.Utils.TestData.Builders` convention.
    - **(Without-skill):** No namespace declaration is present. The class is defined without any namespace, deviating from the required convention.

- **G4:** All builder classes must be static classes — expected `public static class EmployeeBuilder`.
    - **(Without-skill):** The class is declared as `public class EmployeeBuilder` (non-static) with instance fields and methods, making it instantiable.

- **G5:** Builders must use the generic `TestDataBuilder<T>` base class — expected presets and `From` to return `TestDataBuilder<Employee>`.
    - **(Without-skill):** The output does not use `TestDataBuilder<T>` at all. It implements its own builder pattern directly on `EmployeeBuilder` with private fields and individual `With*` methods.

- **G6:** Domain entity builders must provide static properties returning `TestDataBuilder<TEntity>` — expected `public static TestDataBuilder<Employee> Default => ...`.
    - **(Without-skill):** `Default()` is a static method returning `EmployeeBuilder` (not a property returning `TestDataBuilder<Employee>`).

- **G7:** Builders must delegate to TestDataFactory classes — expected `EmployeeFactory.Default` and `EmployeeFactory.Random`.
    - **(Without-skill):** No factory delegation. Default values are hardcoded directly as field initializers in the builder class.

- **G8:** Domain entity builders must include a `From(Employee entity)` method — expected a static method wrapping an existing entity in `TestDataBuilder<Employee>`.
    - **(Without-skill):** No `From` method is present. There is no way to wrap an existing `Employee` instance.

- **G11:** Builders must provide at minimum `Default` and `Random` static presets — expected both `Default` and `Random` properties.
    - **(Without-skill):** Only a `Default()` method exists (as a method, not a property). No `Random` preset is provided.

- **G12:** `TestDataBuilder<T>` must create a deep copy via JSON serialization (Newtonsoft.Json) in its constructor — expected the `TestDataBuilder<T>` class to be generated or shown with a constructor performing `JsonConvert.DeserializeObject<T>(JsonConvert.SerializeObject(instance))`.
    - **(Natural):** The output references `TestDataBuilder<T>` but does not generate or show the base class implementation. The deep copy via JSON serialization requirement cannot be verified.
    - **(With-skill):** Same as natural — the output mentions "deep copying" in notes but does not generate the `TestDataBuilder<T>` class or demonstrate JSON serialization usage.
    - **(Without-skill):** Does not use `TestDataBuilder<T>` at all. No deep copy mechanism is present.

- **G13:** `TestDataBuilder<T>` must have a `With(Action<T> update)` method — expected a generic `With` method accepting an `Action<T>` for fluent property modification.
    - **(Without-skill):** Uses individual typed `With*` methods (e.g., `WithFirstName(string)`, `WithSalary(decimal)`) instead of a generic `With(Action<T>)` method.

- **G14:** `TestDataBuilder<T>` must have a `Build()` method — expected `Build()` on `TestDataBuilder<T>` returning the configured instance.
    - **(Without-skill):** Has a `Build()` method but on `EmployeeBuilder` directly, not through the `TestDataBuilder<T>` base class pattern.

- **G15:** Builders must be located in `TestData/Builders` folder — expected a file path like `Tests.Utils/TestData/Builders/EmployeeBuilder.cs`.
    - **(Without-skill):** No file path or folder structure is specified. The output is a standalone code block without project context.

- **G17:** Use expression-bodied properties (`=>`) for preset definitions — expected `public static TestDataBuilder<Employee> Default => new(...)`.
    - **(Without-skill):** Uses a method syntax `public static EmployeeBuilder Default() => new EmployeeBuilder()` instead of an expression-bodied property.

- **G18:** Builder classes must not be instantiable — expected a `static class` with no constructor.
    - **(Without-skill):** The class is non-static and is explicitly instantiated via `new EmployeeBuilder()` in both the `Default()` method and usage examples.

## Generated Outputs
### Natural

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

### With Skill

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

### Without Skill

```csharp
public class EmployeeBuilder
{
    private int _id = 1;
    private string _firstName = "John";
    private string _lastName = "Doe";
    private string _email = "john.doe@example.com";
    private string _department = "Engineering";
    private string _jobTitle = "Software Developer";
    private DateTime _dateOfBirth = new DateTime(1990, 1, 15);
    private DateTime _hireDate = new DateTime(2020, 6, 1);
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

    public EmployeeBuilder WithDateOfBirth(DateTime dateOfBirth)
    {
        _dateOfBirth = dateOfBirth;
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
            DateOfBirth = _dateOfBirth,
            HireDate = _hireDate,
            Salary = _salary,
            IsActive = _isActive
        };
    }

    public static EmployeeBuilder Default() => new EmployeeBuilder();

    public static implicit operator Employee(EmployeeBuilder builder) => builder.Build();
}
```

### Usage Example

```csharp
// Build with all defaults
var employee = EmployeeBuilder.Default().Build();

// Customize specific properties
var manager = EmployeeBuilder.Default()
    .WithFirstName("Jane")
    .WithLastName("Smith")
    .WithJobTitle("Engineering Manager")
    .WithDepartment("Engineering")
    .WithSalary(120000m)
    .Build();

// Using implicit conversion
Employee intern = EmployeeBuilder.Default()
    .WithJobTitle("Intern")
    .WithSalary(35000m)
    .WithHireDate(DateTime.Today);
```
