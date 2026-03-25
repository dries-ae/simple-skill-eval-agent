## Summary Detail: TP1 — `Patient factory with presets`

### Test Prompt

"Create a TestDataFactory for our `Patient` entity in the healthcare module. The Patient has these properties: `Guid Id`, `string FirstName`, `string LastName`, `string Email`, `DateTime DateOfBirth`, `string PhoneNumber`, `Guid DoctorId` (references the Doctor entity), and `bool IsActive`. We already have a `DoctorFactory` in place. I also need an `Inactive` preset for testing disabled patient scenarios."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 17/18 (94%)
- **With-skill pass rate:** 17/18 (94%)
- **Without-skill pass rate:** 4/18 (22%)
- **Guardrails uniquely enforced by the skill:** G2, G4, G5, G6, G7, G8, G10, G11, G12, G14, G15, G17, G19
- **Guardrails violated despite the skill:** G13
- **Guardrails followed without skill:** G1, G3, G9, G16
- **Natural vs with-skill alignment:** 100%

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdata-factories`
- **Expected:** `dotnet-test-utils-testdata-factories` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks to "Create a TestDataFactory" for a domain entity (`Patient`), mentions an existing factory (`DoctorFactory`), and requests a named preset (`Inactive`). This maps directly to the `dotnet-test-utils-testdata-factories` skill, which is specifically designed for generating static factory classes that provide consistent, reusable test data for domain entities using the Bogus library. No other skill is a closer match.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class named `[EntityName]Factory` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace `[ProjectName].Tests.Utils.TestData.Factories` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Class declared `public static` | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | `private static readonly Faker<T> Generator` field | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | `public static [EntityName] Default` property with hardcoded values | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | `public static [EntityName] Random` returning `Generator.Generate()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Additional named static properties for test scenarios | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | `using Bogus;` and domain entity namespace | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | `.RuleFor()` for every property of the entity | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | Default GUIDs use hardcoded recognizable patterns | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Default references related entities via other factory defaults | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | DateTime in Generator sets `DateTimeKind.Utc` via extraction | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | Descriptive placeholders; "test"/"foo" prohibited | Prohibited patterns | ❌ Fail | ❌ Fail | ❌ Fail | None |
| G14 | Order: Generator → Default → named → Random | Ordering | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | Placed in `TestData/Factories` directory | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | One factory class per domain entity | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G17 | GUIDs use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Default collections use empty arrays `[]` | Code style | N/A | N/A | N/A | N/A |
| G19 | Bogus methods contextually appropriate per property type | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2 (Without Skill):** Namespace is `Healthcare.Tests.TestData` instead of the required `[ProjectName].Tests.Utils.TestData.Factories` pattern.
- **G4 (Without Skill):** Field is named `_faker` instead of `Generator`, violating the prescribed naming convention.
- **G5 (Without Skill):** No `Default` property exists. The output uses a `Create()` method pattern instead of a deterministic static property with hardcoded values.
- **G6 (Without Skill):** No `Random` property exists. Random generation is handled through the `Create()` method, not a dedicated static property.
- **G7 (Without Skill):** The Inactive scenario is implemented as a `CreateInactive()` method with an `Action<Patient>` parameter instead of a static property `Inactive` returning a preset instance.
- **G8 (Without Skill):** `using Bogus;` is present but the domain entity namespace import (e.g., `using [ProjectName].Core.Healthcare;`) is missing.
- **G10 (Without Skill):** No `Default` property exists, so no hardcoded recognizable GUID patterns are present.
- **G11 (Without Skill):** No `Default` property exists, so `DoctorId` is never set via `DoctorFactory.Default.Id`. The `CreateWithDoctor` method takes a raw `Guid` parameter instead.
- **G12 (Without Skill):** DateTime generation uses `f.Date.Past(80, DateTime.Now.AddYears(-18))` without extracting components and reconstructing with `DateTimeKind.Utc`.
- **G13 (Natural):** The `Default` property uses `Email = "test@patient.com"` — the word "test" is explicitly listed as a prohibited non-descriptive value. Should use a descriptive placeholder like `"default.patient@example.com"`.
- **G13 (With Skill):** Same as natural — `Email = "test@patient.com"` uses the prohibited word "test".
- **G13 (Without Skill):** No `Default` property exists, so no descriptive placeholders are provided at all.
- **G14 (Without Skill):** The output has no Default/Random properties and instead uses `_faker → Create → CreateMany → CreateInactive → CreateWithDoctor`, completely diverging from the prescribed ordering.
- **G15 (Without Skill):** Namespace `Healthcare.Tests.TestData` does not indicate placement in a `TestData/Factories` directory.
- **G17 (Without Skill):** GUIDs are generated using `f.Random.Guid()` instead of the prescribed `faker.Database.Random.Uuid()` or `Guid.NewGuid()`.
- **G19 (Without Skill):** Uses `f.Name.FirstName()`, `f.Name.LastName()`, and `f.Internet.Email()` instead of the prescribed `faker.Person.FirstName`, `faker.Person.LastName`, and `faker.Person.Email` APIs.

## Generated Outputs

### Natural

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

### With Skill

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

### Without Skill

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
