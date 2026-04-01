# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on a healthcare scheduling system with a .NET API. We already have a PatientFactory and an AppointmentFactory in our test utils. Now I need a test data factory for a new MedicalRecord entity that has these properties: Id (Guid), PatientId (Guid, FK to Patient), Diagnosis (string), Notes (string), IsConfirmed (bool), RecordDate (DateTime), and CreatedAt (DateTime). The MedicalRecord lives in HealthApi.Core.MedicalRecords namespace."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 25, 2026

## Generated Output

```csharp
using Bogus;
using HealthApi.Core.MedicalRecords;

namespace HealthApi.Tests.Utils.TestData.Factories;

public static class MedicalRecordFactory
{
    private static readonly Faker<MedicalRecord> Generator = new Faker<MedicalRecord>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.PatientId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.Diagnosis, faker => faker.Lorem.Sentence(3))
        .RuleFor(x => x.Notes, faker => faker.Rant.Review())
        .RuleFor(x => x.IsConfirmed, faker => faker.Random.Bool())
        .RuleFor(x => x.RecordDate, faker =>
        {
            var dt = faker.Date.Past();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.CreatedAt, faker =>
        {
            var dt = faker.Date.Recent();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        });

    public static MedicalRecord Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            PatientId = PatientFactory.Default.Id,
            Diagnosis = "Default Diagnosis",
            Notes = "Default Notes",
            IsConfirmed = false,
            RecordDate = new DateTime(),
            CreatedAt = new DateTime()
        };

    public static MedicalRecord Random
        => Generator.Generate();
}
```
