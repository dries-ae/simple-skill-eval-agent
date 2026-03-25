# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a TestDataFactory for our `Patient` entity in the healthcare module. The Patient has these properties: `Guid Id`, `string FirstName`, `string LastName`, `string Email`, `DateTime DateOfBirth`, `string PhoneNumber`, `Guid DoctorId` (references the Doctor entity), and `bool IsActive`. We already have a `DoctorFactory` in place. I also need an `Inactive` preset for testing disabled patient scenarios."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
using Bogus;

namespace Healthcare.Tests.TestData;

public static class PatientFactory
{
    private static readonly Faker<Patient> _faker = new Faker<Patient>()
        .RuleFor(p => p.Id, f => f.Random.Guid())
        .RuleFor(p => p.FirstName, f => f.Name.FirstName())
        .RuleFor(p => p.LastName, f => f.Name.LastName())
        .RuleFor(p => p.Email, f => f.Internet.Email())
        .RuleFor(p => p.DateOfBirth, f => f.Date.Past(80, DateTime.Now.AddYears(-18)))
        .RuleFor(p => p.PhoneNumber, f => f.Phone.PhoneNumber())
        .RuleFor(p => p.DoctorId, f => f.Random.Guid())
        .RuleFor(p => p.IsActive, f => true);

    public static Patient Create(Action<Patient>? customize = null)
    {
        var patient = _faker.Generate();
        customize?.Invoke(patient);
        return patient;
    }

    public static List<Patient> CreateMany(int count, Action<Patient>? customize = null)
    {
        var patients = _faker.Generate(count);
        if (customize != null)
        {
            foreach (var patient in patients)
            {
                customize(patient);
            }
        }
        return patients;
    }

    public static Patient CreateInactive(Action<Patient>? customize = null)
    {
        var patient = _faker
            .Clone()
            .RuleFor(p => p.IsActive, f => false)
            .Generate();
        customize?.Invoke(patient);
        return patient;
    }

    public static Patient CreateWithDoctor(Guid doctorId, Action<Patient>? customize = null)
    {
        var patient = _faker
            .Clone()
            .RuleFor(p => p.DoctorId, f => doctorId)
            .Generate();
        customize?.Invoke(patient);
        return patient;
    }
}
```
