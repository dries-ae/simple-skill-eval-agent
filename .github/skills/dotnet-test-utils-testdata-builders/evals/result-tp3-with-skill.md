# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a builder for Employee. We don't have an EmployeeFactory yet."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 24, 2026

## Generated Output

Since the prompt states there is no `EmployeeFactory` yet, and the skill instructs that when the required Test Data Factory class does not exist, it should be generated using the `dotnet-test-utils-testdata-factories` skill, both the factory and the builder are generated below.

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
