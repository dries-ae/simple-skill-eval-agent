# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on a healthcare scheduling system with a .NET API. We already have a PatientFactory and an AppointmentFactory in our test utils. Now I need a test data factory for a new MedicalRecord entity that has these properties: Id (Guid), PatientId (Guid, FK to Patient), Diagnosis (string), Notes (string), IsConfirmed (bool), RecordDate (DateTime), and CreatedAt (DateTime). The MedicalRecord lives in HealthApi.Core.MedicalRecords namespace."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Skill applied:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks for a "test data factory" for a new domain entity (`MedicalRecord`), mentions existing factories (`PatientFactory`, `AppointmentFactory`) in the test utils, and describes entity properties that need realistic test data generation. This maps directly to the **dotnet-test-utils-testdata-factories** skill, which is described as enabling "the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects" using "the factory pattern to provide centralized, user-friendly logic for configuring and generating test data objects" with the Bogus library. No other skill comes close — `dotnet-test-utils-testdata-builders` is about the builder pattern (not factory), and the remaining skills cover handlers, controllers, tests, fakes, validation methods, or skill evaluation, none of which match this request.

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
