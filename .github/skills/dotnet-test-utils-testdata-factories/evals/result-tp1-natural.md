# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataFactory for our `Patient` entity in the healthcare module. The Patient has these properties: `Guid Id`, `string FirstName`, `string LastName`, `string Email`, `DateTime DateOfBirth`, `string PhoneNumber`, `Guid DoctorId` (references the Doctor entity), and `bool IsActive`. We already have a `DoctorFactory` in place. I also need an `Inactive` preset for testing disabled patient scenarios."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks to "Create a TestDataFactory" for a domain entity (`Patient`), mentions an existing factory (`DoctorFactory`), and requests a named preset (`Inactive`). This maps directly to the `dotnet-test-utils-testdata-factories` skill, which is specifically designed for generating static factory classes that provide consistent, reusable test data for domain entities using the Bogus library. No other skill is a closer match:

- `dotnet-test-utils-testdata-builders` is about Builder classes (different pattern — mutable, fluent configuration), not static factory classes.
- `dotnet-test-utils-testdoubles-fakes` is about test doubles/mocks, unrelated.
- `dotnet-test-unit-integration` is about writing test classes, not test data utilities.
- The remaining skills (handler, controller, validation-methods, skill-evals, agent-customization) are clearly unrelated to test data factory generation.

## Generated Output

```csharp
using Bogus;
using TodoApi.Core.Healthcare;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class PatientFactory
{
    private static readonly Faker<Patient> Generator = new Faker<Patient>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.FirstName, faker => faker.Person.FirstName)
        .RuleFor(x => x.LastName, faker => faker.Person.LastName)
        .RuleFor(x => x.Email, faker => faker.Person.Email)
        .RuleFor(x => x.DateOfBirth, faker =>
        {
            var dt = faker.Date.Past();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.PhoneNumber, faker => faker.Phone.PhoneNumber())
        .RuleFor(x => x.DoctorId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.IsActive, faker => faker.Random.Bool());

    public static Patient Default
        => new()
        {
            Id = new Guid("11111111-aaaa-aaaa-aaaa-111111111111"),
            FirstName = "Default Patient FirstName",
            LastName = "Default Patient LastName",
            Email = "test@patient.com",
            DateOfBirth = new DateTime(),
            PhoneNumber = "000-000-0000",
            DoctorId = DoctorFactory.Default.Id,
            IsActive = true,
        };

    public static Patient Inactive
        => new()
        {
            Id = new Guid("22222222-bbbb-bbbb-bbbb-222222222222"),
            FirstName = "Default Inactive Patient FirstName",
            LastName = "Default Inactive Patient LastName",
            Email = "test@inactive-patient.com",
            DateOfBirth = new DateTime(),
            PhoneNumber = "000-000-0001",
            DoctorId = DoctorFactory.Default.Id,
            IsActive = false,
        };

    public static Patient Random
        => Generator.Generate();
}
```
