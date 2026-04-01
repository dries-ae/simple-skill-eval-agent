# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on a healthcare scheduling system with a .NET API. We already have a PatientFactory and an AppointmentFactory in our test utils. Now I need a test data factory for a new MedicalRecord entity that has these properties: Id (Guid), PatientId (Guid, FK to Patient), Diagnosis (string), Notes (string), IsConfirmed (bool), RecordDate (DateTime), and CreatedAt (DateTime). The MedicalRecord lives in HealthApi.Core.MedicalRecords namespace."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

```csharp
using Bogus;
using HealthApi.Core.MedicalRecords;

namespace HealthApi.Tests.TestUtils.Factories;

public static class MedicalRecordFactory
{
    private static readonly Faker<MedicalRecord> _faker = new Faker<MedicalRecord>()
        .RuleFor(x => x.Id, f => f.Random.Guid())
        .RuleFor(x => x.PatientId, f => f.Random.Guid())
        .RuleFor(x => x.Diagnosis, f => f.Lorem.Sentence())
        .RuleFor(x => x.Notes, f => f.Lorem.Paragraph())
        .RuleFor(x => x.IsConfirmed, f => f.Random.Bool())
        .RuleFor(x => x.RecordDate, f => f.Date.Past(2))
        .RuleFor(x => x.CreatedAt, f => f.Date.Past(1));

    public static MedicalRecord Create(
        Guid? id = null,
        Guid? patientId = null,
        string? diagnosis = null,
        string? notes = null,
        bool? isConfirmed = null,
        DateTime? recordDate = null,
        DateTime? createdAt = null)
    {
        var record = _faker.Generate();

        if (id.HasValue) record.Id = id.Value;
        if (patientId.HasValue) record.PatientId = patientId.Value;
        if (diagnosis is not null) record.Diagnosis = diagnosis;
        if (notes is not null) record.Notes = notes;
        if (isConfirmed.HasValue) record.IsConfirmed = isConfirmed.Value;
        if (recordDate.HasValue) record.RecordDate = recordDate.Value;
        if (createdAt.HasValue) record.CreatedAt = createdAt.Value;

        return record;
    }

    public static List<MedicalRecord> CreateMany(int count = 3)
    {
        return _faker.Generate(count);
    }

    public static MedicalRecord CreateConfirmed(Guid? patientId = null)
    {
        return Create(isConfirmed: true, patientId: patientId);
    }

    public static MedicalRecord CreateUnconfirmed(Guid? patientId = null)
    {
        return Create(isConfirmed: false, patientId: patientId);
    }
}
```
