# Test Prompt Result

## Metadata
- **Test Prompt:** "Set up a factory for Employee"
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt "Set up a factory for Employee" directly requests creating a factory for a domain entity. Among the available skills, **dotnet-test-utils-testdata-factories** is the clear match — its description states it "enables the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects" using the "factory pattern to provide centralized, user-friendly logic for configuring and generating test data objects." The word "factory" in the prompt aligns precisely with this skill's purpose.

Other skills considered and rejected:
- **dotnet-test-utils-testdata-builders** — focuses on the builder pattern, not factories. The prompt explicitly says "factory."
- **dotnet-dev-handler** / **dotnet-dev-http-controller** — these are about application code (handlers, controllers), not test utilities.
- **dotnet-test-unit-integration** — about writing tests, not about creating factory utilities.
- **dotnet-test-utils-testdoubles-fakes** — about fakes/mocking, not data factories.
- All other skills are unrelated to the request.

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
