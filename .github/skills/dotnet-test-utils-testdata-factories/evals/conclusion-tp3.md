# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Set up a factory for Employee"
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly triggered in the natural run despite the intentionally brief and vague prompt, demonstrating strong skill selection. Both the natural and with-skill outputs comply with 18/19 applicable guardrails (94.7%), while the without-skill output only passes 7/16 (43.8%). The skill enforces 9 guardrails that the without-skill output violates, clearly proving its value for ensuring the correct TestDataFactory structure.

## Summary

- **Total guardrails evaluated:** 23
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 18/19 (94.7%)
- **With-skill pass rate:** 18/19 (94.7%)
- **Without-skill pass rate:** 7/16 (43.8%)
- **Guardrails uniquely enforced by skill:** G2, G5, G6, G7, G11, G13, G16, G17, G23
- **Guardrails violated despite skill:** G3
- **Guardrails followed without skill:** G1, G4, G9, G10, G12, G14, G22
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-factories`
- **Expected selection:** `dotnet-test-utils-testdata-factories` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The word "factory" in the prompt directly aligned with the skill's description about generating "TestDataFactory utilities." Despite minimal context, the runner correctly identified this as a TestDataFactory request rather than a builder, handler, or other pattern.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class name must follow `[EntityName]Factory` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace must be `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Default string values must use descriptive placeholders, never "test" or generic strings | Naming | ❌ Fail | ❌ Fail | N/A | None |
| G4 | Factory class must be declared as `public static` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G5 | Generator field must be `private static readonly Faker<TEntity>` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | `Default` property must be a static property returning a new deterministic instance | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | `Random` property must be a static property returning `Generator.Generate()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Additional named properties are optional static properties | Structure | N/A | N/A | N/A | N/A |
| G9 | One factory class per domain entity | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Generator field must be placed at the top of the class | Ordering | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G11 | Static properties ordered: Default first, Random last | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | `using Bogus;` must always be included | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G13 | Include `using` for the domain entity namespace | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | Configure `.RuleFor()` for EVERY property in the Generator | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G15 | Default GUIDs: hardcoded deterministic GUIDs with recognizable patterns | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G16 | Generator GUIDs: use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | DateTime values in Generator must specify `DateTimeKind.Utc` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | DateTime values in Default should use `new DateTime()` or specific dates | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G19 | Foreign keys in Default must reference other factory defaults | Code style | N/A | N/A | N/A | N/A |
| G20 | Foreign keys in Generator must generate new random GUIDs | Code style | N/A | N/A | N/A | N/A |
| G21 | Collections in Default should use empty arrays `[]` | Code style | N/A | N/A | N/A | N/A |
| G22 | Use contextually appropriate Bogus methods for property types | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G23 | Factories must be in `TestData/Factories` directory | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2:** Namespace must be `[ProjectName].Tests.Utils.TestData.Factories`
    - **(Without-skill):** No namespace was declared at all. The factory class was defined without any namespace, violating the required `[ProjectName].Tests.Utils.TestData.Factories` convention.

- **G3:** Default string values must use descriptive placeholders, never "test" or generic strings
    - **(Natural):** The `Email` property in Default is set to `"test@employee.com"`, which contains the word "test" — explicitly prohibited by the guardrail. Expected a descriptive placeholder like `"default.employee@example.com"`.
    - **(With-skill):** Same violation — `Email = "test@employee.com"` uses the prohibited word "test". Expected a descriptive placeholder like `"default.employee@example.com"`.

- **G5:** Generator field must be `private static readonly Faker<TEntity>` named `Generator`
    - **(Without-skill):** The field is named `_faker` instead of `Generator`. While the type and modifiers are correct (`private static readonly Faker<Employee>`), the required name `Generator` is not used.

- **G6:** `Default` property must be a static property returning a new deterministic instance with hardcoded values
    - **(Without-skill):** No `Default` property exists. The output uses `Create()` methods instead of the required `Default` static property pattern.

- **G7:** `Random` property must be a static property returning `Generator.Generate()`
    - **(Without-skill):** No `Random` property exists. The output uses `Create()` and `Create(int count)` methods, which is a different API pattern from the required `Random` static property.

- **G11:** Static properties must be ordered: Default first, then additional named properties, Random last
    - **(Without-skill):** Neither `Default` nor `Random` static properties exist. The output uses instance methods (`Create()`, `CreateInactive()`, `CreateInDepartment()`) instead of the required static property pattern.

- **G13:** Include `using` statement for the namespace of the domain entity
    - **(Without-skill):** No `using` statement for the Employee entity namespace is present. The entity class is defined inline in a separate code block rather than imported from a domain namespace.

- **G16:** Generator GUIDs must use `faker.Database.Random.Uuid()` or `Guid.NewGuid()`
    - **(Without-skill):** Uses `f.Random.Guid()` which is not one of the two accepted approaches (`faker.Database.Random.Uuid()` or `Guid.NewGuid()`).

- **G17:** DateTime values in the Generator must always specify `DateTimeKind.Utc`
    - **(Without-skill):** Uses `f.Date.Past(10)` directly without extracting components and reconstructing with `DateTimeKind.Utc`. The generated DateTime has no UTC guarantee.

- **G23:** All factories must be placed in the `TestData/Factories` directory
    - **(Without-skill):** No namespace or file path indicates placement in `TestData/Factories`. The class is declared without a namespace, providing no architectural location context.

## Generated Outputs
### Natural

```csharp
using Bogus;
using TodoApi.Core.Employees;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class EmployeeFactory
{
    private static readonly Faker<Employee> Generator = new Faker<Employee>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.FirstName, faker => faker.Person.FirstName)
        .RuleFor(x => x.LastName, faker => faker.Person.LastName)
        .RuleFor(x => x.Email, faker => faker.Person.Email)
        .RuleFor(x => x.Phone, faker => faker.Phone.PhoneNumber())
        .RuleFor(x => x.Department, faker => faker.Commerce.Department())
        .RuleFor(x => x.JobTitle, faker => faker.Name.JobTitle())
        .RuleFor(x => x.HireDate, faker =>
        {
            var dt = faker.Date.Past();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.IsActive, faker => faker.Random.Bool());

    public static Employee Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            FirstName = "Default Employee FirstName",
            LastName = "Default Employee LastName",
            Email = "test@employee.com",
            Phone = "+1-555-000-0000",
            Department = "Default Department",
            JobTitle = "Default JobTitle",
            HireDate = new DateTime(),
            IsActive = true,
        };

    public static Employee Random
        => Generator.Generate();
}
```

### With Skill

```csharp
using Bogus;
using TodoApi.Core.Employees;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class EmployeeFactory
{
    private static readonly Faker<Employee> Generator = new Faker<Employee>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.FirstName, faker => faker.Person.FirstName)
        .RuleFor(x => x.LastName, faker => faker.Person.LastName)
        .RuleFor(x => x.Email, faker => faker.Person.Email)
        .RuleFor(x => x.Phone, faker => faker.Phone.PhoneNumber())
        .RuleFor(x => x.Department, faker => faker.Commerce.Department())
        .RuleFor(x => x.JobTitle, faker => faker.Name.JobTitle())
        .RuleFor(x => x.HireDate, faker =>
        {
            var dt = faker.Date.Past();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.IsActive, faker => faker.Random.Bool());

    public static Employee Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            FirstName = "Default Employee FirstName",
            LastName = "Default Employee LastName",
            Email = "test@employee.com",
            Phone = "+1234567890",
            Department = "Default Department",
            JobTitle = "Default JobTitle",
            HireDate = new DateTime(),
            IsActive = true
        };

    public static Employee Random
        => Generator.Generate();
}
```

### Without Skill

```csharp
using Bogus;

public class Employee
{
    public Guid Id { get; set; }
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
using Bogus;

public static class EmployeeFactory
{
    private static readonly Faker<Employee> _faker = new Faker<Employee>()
        .RuleFor(e => e.Id, f => f.Random.Guid())
        .RuleFor(e => e.FirstName, f => f.Name.FirstName())
        .RuleFor(e => e.LastName, f => f.Name.LastName())
        .RuleFor(e => e.Email, (f, e) => f.Internet.Email(e.FirstName, e.LastName))
        .RuleFor(e => e.Department, f => f.Commerce.Department())
        .RuleFor(e => e.JobTitle, f => f.Name.JobTitle())
        .RuleFor(e => e.HireDate, f => f.Date.Past(10))
        .RuleFor(e => e.Salary, f => f.Finance.Amount(30000, 150000))
        .RuleFor(e => e.IsActive, f => f.Random.Bool(0.9f));

    public static Employee Create()
    {
        return _faker.Generate();
    }

    public static List<Employee> Create(int count)
    {
        return _faker.Generate(count);
    }

    public static Employee CreateInactive()
    {
        return _faker.Clone()
            .RuleFor(e => e.IsActive, false)
            .Generate();
    }

    public static Employee CreateInDepartment(string department)
    {
        return _faker.Clone()
            .RuleFor(e => e.Department, department)
            .Generate();
    }
}
```

### Usage Examples

```csharp
// Create a single employee with random data
var employee = EmployeeFactory.Create();

// Create a list of 5 employees
var employees = EmployeeFactory.Create(5);

// Create an inactive employee
var inactiveEmployee = EmployeeFactory.CreateInactive();

// Create an employee in a specific department
var hrEmployee = EmployeeFactory.CreateInDepartment("Human Resources");
```
