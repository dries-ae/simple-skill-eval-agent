# Test Prompt Result

## Metadata
- **Test Prompt:** "Set up a factory for Employee"
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 25, 2026

## Generated Output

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
