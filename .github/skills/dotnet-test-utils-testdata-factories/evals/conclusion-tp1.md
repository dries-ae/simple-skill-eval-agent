# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I'm working on a healthcare scheduling system with a .NET API. We already have a PatientFactory and an AppointmentFactory in our test utils. Now I need a test data factory for a new MedicalRecord entity that has these properties: Id (Guid), PatientId (Guid, FK to Patient), Diagnosis (string), Notes (string), IsConfirmed (bool), RecordDate (DateTime), and CreatedAt (DateTime). The MedicalRecord lives in HealthApi.Core.MedicalRecords namespace."
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly triggered in the natural run and both the natural and with-skill outputs achieved 100% guardrail compliance (21/21 applicable guardrails). Without the skill, compliance dropped to 50% (8/16 applicable guardrails), with critical structural deviations including the absence of Default/Random properties, incorrect namespace, wrong Generator field naming, missing UTC DateTime handling, and use of a Create-method pattern instead of the required static-property pattern.

## Summary

- **Total guardrails evaluated:** 23
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 21/21 (100%)
- **With-skill pass rate:** 21/21 (100%)
- **Without-skill pass rate:** 8/16 (50%)
- **Guardrails uniquely enforced by skill:** G2, G5, G6, G7, G11, G16, G17, G23
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G4, G9, G12, G13, G14, G20, G22
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-factories`
- **Expected selection:** `dotnet-test-utils-testdata-factories` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for a "test data factory" for a domain entity, mentions existing factories (PatientFactory, AppointmentFactory), and describes entity properties requiring realistic test data generation. This directly maps to the `dotnet-test-utils-testdata-factories` skill. No other skill (builder, handler, controller, fakes, etc.) is a plausible match.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class name follows `[EntityName]Factory` pattern | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace is `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | String values in Default use descriptive placeholders | Naming | ✅ Pass | ✅ Pass | N/A | Positive |
| G4 | Factory class declared as `public static` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G5 | Generator field is `private static readonly Faker<TEntity>` named `Generator` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | `Default` property is a static property returning a deterministic instance | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | `Random` property is a static property returning `Generator.Generate()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Additional named properties follow same pattern as Default | Structure | N/A | N/A | N/A | None |
| G9 | One factory class per domain entity | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Generator field placed at top of class | Ordering | ✅ Pass | ✅ Pass | N/A | Positive |
| G11 | Static properties ordered: Default first, named properties, Random last | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | `using Bogus;` included | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G13 | `using` statement for domain entity namespace included | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G14 | `.RuleFor()` configured for every entity property in Generator | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G15 | Default GUIDs use hardcoded deterministic patterns | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G16 | Generator GUIDs use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G17 | DateTime values in Generator specify `DateTimeKind.Utc` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | DateTime values in Default use `new DateTime()` or specific dates | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G19 | Related entity FK in Default references other factory defaults | Code style | ✅ Pass | ✅ Pass | N/A | Positive |
| G20 | Related entity FK in Generator generates new random GUIDs | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G21 | Collections in Default use empty arrays `[]` | Code style | N/A | N/A | N/A | None |
| G22 | Contextually appropriate Bogus methods used | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G23 | Factory placed in `TestData/Factories` directory | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2:** Namespace must be `[ProjectName].Tests.Utils.TestData.Factories` — expected `HealthApi.Tests.Utils.TestData.Factories`
    - **(Without Skill):** Used `HealthApi.Tests.TestUtils.Factories` instead of the required `HealthApi.Tests.Utils.TestData.Factories` pattern.

- **G5:** Generator field must be `private static readonly Faker<TEntity>` named `Generator` — expected field named `Generator`
    - **(Without Skill):** Named the field `_faker` instead of `Generator`.

- **G6:** `Default` property must be a static property returning a deterministic instance with hardcoded values — expected a `Default` static property
    - **(Without Skill):** No `Default` property exists. Instead uses a `Create()` method with optional parameters, which is a fundamentally different pattern.

- **G7:** `Random` property must be a static property returning `Generator.Generate()` — expected a `Random` static property
    - **(Without Skill):** No `Random` property exists. The `Create()` method always generates random data and optionally overrides fields, which does not match the required static property pattern.

- **G11:** Static properties must be ordered: Default first, then additional named properties, Random last — expected Default and Random as static properties in order
    - **(Without Skill):** Neither `Default` nor `Random` static properties exist. The class uses `Create()`, `CreateMany()`, `CreateConfirmed()`, and `CreateUnconfirmed()` methods instead.

- **G16:** Generator GUIDs must use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` — expected one of these two methods
    - **(Without Skill):** Used `f.Random.Guid()` instead of `faker.Database.Random.Uuid()` or `Guid.NewGuid()`.

- **G17:** DateTime values in the Generator must always specify `DateTimeKind.Utc` — expected component extraction and reconstruction with `DateTimeKind.Utc`
    - **(Without Skill):** Used `f.Date.Past(2)` and `f.Date.Past(1)` directly without extracting components and reconstructing with `DateTimeKind.Utc`.

- **G23:** All factories must be placed in the `TestData/Factories` directory — expected namespace/directory path `Tests.Utils.TestData.Factories`
    - **(Without Skill):** Namespace `HealthApi.Tests.TestUtils.Factories` implies placement in `TestUtils/Factories` instead of `TestData/Factories`.

## Generated Outputs
### Natural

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

### With Skill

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

### Without Skill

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
