# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I need a TestDataBuilder for a domain entity called `Appointment` in my healthcare .NET project `ClinicApi`. The entity has properties Id (Guid), PatientName (string), DoctorName (string), ScheduledAt (DateTime), and Status (AppointmentStatus enum). The AppointmentFactory already exists with Default and Random presets. Also create an AppointmentCreateDtoBuilder for the AppointmentCreateDto which maps PatientName, DoctorName, and ScheduledAt from the domain entity."
- **Skill:** `dotnet-test-utils-testdata-builders`
- **Test case type:** Positive

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run and both the natural and with-skill outputs achieved 100% compliance across all 14 applicable guardrails. The without-skill output followed only 2 of 14 guardrails (14%), resulting in an 86 percentage point delta that clearly demonstrates the skill's value in enforcing the project's specific TestDataBuilder conventions.

## Summary

- **Total guardrails evaluated:** 19
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 14/14 (100%)
- **With-skill pass rate:** 14/14 (100%)
- **Without-skill pass rate:** 2/14 (14%)
- **Guardrails uniquely enforced by skill:** G3, G4, G5, G6, G7, G8, G9, G10, G11, G15, G17, G18
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G2
- **Natural vs with-skill alignment:** 100%

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdata-builders`
- **Expected selection:** `dotnet-test-utils-testdata-builders` (positive)
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt explicitly asks for "a TestDataBuilder for a domain entity" and an "AppointmentCreateDtoBuilder", directly matching the skill's description of providing guidelines for implementing TestDataBuilder classes. The runner correctly distinguished this from the `dotnet-test-utils-testdata-factories` skill since the prompt mentions the factory already exists.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Domain entity builders must be named `<DomainObject>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | DTO builders must be named `<DomainObject><DtoType>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G3 | Builders must reside in namespace `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | All builder classes must be static classes with static properties and methods | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | Builders must use the generic `TestDataBuilder<T>` base class to wrap instances | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Domain entity builders must provide static properties returning `TestDataBuilder<TEntity>` for common presets | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Domain entity builders must include a `From({EntityName} entity)` method wrapping in `TestDataBuilder<T>` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | DTO builders must include a `From({EntityName} entity)` method accepting a domain entity | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | DTO builders must manually construct the DTO with property mappings inside `From` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Builders must provide at minimum `Default` and `Random` static presets | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | `TestDataBuilder<T>` must deep copy via JSON serialization in constructor | Required elements | N/A | N/A | N/A | N/A |
| G13 | `TestDataBuilder<T>` must have a `With(Action<T> update)` method for fluent chaining | Required elements | N/A | N/A | N/A | N/A |
| G14 | `TestDataBuilder<T>` must have a `Build()` method returning the configured instance | Required elements | N/A | N/A | N/A | N/A |
| G15 | Builders must be located in the `TestData/Builders` folder within the Test Utils project | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | When factory doesn't exist, generate it using `dotnet-test-testutils-testdata-factories` skill | Architecture | N/A | N/A | N/A | N/A |
| G17 | Use expression-bodied properties (`=>`) for preset definitions | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Builder classes must not be instantiable — only static members allowed | Prohibited patterns | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G19 | Complex DTO builders may accept multiple parameters in `From` | Structure | N/A | N/A | N/A | N/A |

### Guardrail Failure Details

- **G3:** Builders must reside in namespace `{ProjectName}.Tests.Utils.TestData.Builders` — expected namespace `ClinicApi.Tests.Utils.TestData.Builders`
    - **(Without Skill):** Used namespace `ClinicApi.Tests.Builders` instead of `ClinicApi.Tests.Utils.TestData.Builders`.

- **G4:** All builder classes must be static classes — expected `public static class`
    - **(Without Skill):** Both `AppointmentBuilder` and `AppointmentCreateDtoBuilder` are declared as `public class` (non-static) with instance members and constructors.

- **G5:** Builders must use the generic `TestDataBuilder<T>` base class — expected wrapping instances in `TestDataBuilder<T>`
    - **(Without Skill):** Neither builder uses `TestDataBuilder<T>`. Instead, they implement their own inline builder pattern with `With*` methods and a `Build()` method directly on the class.

- **G6:** Domain entity builders must provide static properties returning `TestDataBuilder<TEntity>` — expected `public static TestDataBuilder<Appointment> Default => ...`
    - **(Without Skill):** `Default()` and `Random()` are static methods (not properties) and return `AppointmentBuilder` instead of `TestDataBuilder<Appointment>`.

- **G7:** Builders must delegate to TestDataFactory classes — expected use of `AppointmentFactory.Default`/`AppointmentFactory.Random`
    - **(Without Skill):** No factory delegation at all. Both builders construct test data inline with hardcoded values and manual randomization logic.

- **G8:** Domain entity builders must include a `From(Appointment entity)` method — expected a method wrapping an existing entity in `TestDataBuilder<T>`
    - **(Without Skill):** `AppointmentBuilder` has no `From` method.

- **G9:** DTO builders must include a `From({EntityName} entity)` method — expected `From(Appointment entity)`
    - **(Without Skill):** Method is named `FromAppointment(Appointment appointment)` instead of `From(Appointment entity)`.

- **G10:** DTO builders must manually construct the DTO inside `From` — expected `new AppointmentCreateDto { ... }` with direct property assignments
    - **(Without Skill):** `FromAppointment` chains builder methods (`WithPatientName(...)`, etc.) rather than directly constructing the DTO with property mappings.

- **G11:** Builders must provide at minimum `Default` and `Random` static presets — expected both presets on all builders
    - **(Without Skill):** `AppointmentCreateDtoBuilder` only has `Default()` but no `Random()` preset.

- **G15:** Builders must be located in `TestData/Builders` folder — expected folder path consistent with namespace `Tests.Utils.TestData.Builders`
    - **(Without Skill):** Namespace `ClinicApi.Tests.Builders` indicates builders are in a `Builders` folder directly under the test project, not in `TestData/Builders`.

- **G17:** Use expression-bodied properties for presets — expected `public static TestDataBuilder<T> Default => new(...)`
    - **(Without Skill):** Presets are defined as methods with bodies (`public static AppointmentBuilder Default() { return new...; }`) instead of expression-bodied properties.

- **G18:** Builder classes must not be instantiable — expected static classes with no instance members
    - **(Without Skill):** Both classes are non-static and instantiable, with instance fields, instance methods, and implicit default constructors.

## Generated Outputs
### Natural

### `AppointmentBuilder.cs`

```csharp
using ClinicApi.Core.Appointments;
using ClinicApi.Tests.Utils.TestData.Factories;

namespace ClinicApi.Tests.Utils.TestData.Builders;

public static class AppointmentBuilder
{
    public static TestDataBuilder<Appointment> Default
        => new(AppointmentFactory.Default);

    public static TestDataBuilder<Appointment> Random
        => new(AppointmentFactory.Random);

    public static TestDataBuilder<Appointment> From(Appointment entity)
    {
        return new TestDataBuilder<Appointment>(entity);
    }
}
```

### `AppointmentCreateDtoBuilder.cs`

```csharp
using ClinicApi.Adapters.HttpControllers.Appointments;
using ClinicApi.Core.Appointments;
using ClinicApi.Tests.Utils.TestData.Factories;

namespace ClinicApi.Tests.Utils.TestData.Builders;

public static class AppointmentCreateDtoBuilder
{
    public static TestDataBuilder<AppointmentCreateDto> Default
        => From(AppointmentFactory.Default);

    public static TestDataBuilder<AppointmentCreateDto> Random
        => From(AppointmentFactory.Random);

    public static TestDataBuilder<AppointmentCreateDto> From(Appointment entity)
    {
        return new TestDataBuilder<AppointmentCreateDto>(new AppointmentCreateDto
        {
            PatientName = entity.PatientName,
            DoctorName = entity.DoctorName,
            ScheduledAt = entity.ScheduledAt,
        });
    }
}
```

### With Skill

### `AppointmentBuilder.cs`

```csharp
using ClinicApi.Core.Appointments;
using ClinicApi.Tests.Utils.TestData.Factories;

namespace ClinicApi.Tests.Utils.TestData.Builders;

public static class AppointmentBuilder
{
    public static TestDataBuilder<Appointment> Default
        => new(AppointmentFactory.Default);

    public static TestDataBuilder<Appointment> Random
        => new(AppointmentFactory.Random);

    public static TestDataBuilder<Appointment> From(Appointment entity)
    {
        return new TestDataBuilder<Appointment>(entity);
    }
}
```

### `AppointmentCreateDtoBuilder.cs`

```csharp
using ClinicApi.Adapters.HttpControllers.Appointments;
using ClinicApi.Core.Appointments;
using ClinicApi.Tests.Utils.TestData.Factories;

namespace ClinicApi.Tests.Utils.TestData.Builders;

public static class AppointmentCreateDtoBuilder
{
    public static TestDataBuilder<AppointmentCreateDto> Default
        => From(AppointmentFactory.Default);

    public static TestDataBuilder<AppointmentCreateDto> Random
        => From(AppointmentFactory.Random);

    public static TestDataBuilder<AppointmentCreateDto> From(Appointment entity)
    {
        return new TestDataBuilder<AppointmentCreateDto>(new AppointmentCreateDto
        {
            PatientName = entity.PatientName,
            DoctorName = entity.DoctorName,
            ScheduledAt = entity.ScheduledAt,
        });
    }
}
```

### Without Skill

### AppointmentBuilder.cs

```csharp
using ClinicApi.Domain;

namespace ClinicApi.Tests.Builders;

public class AppointmentBuilder
{
    private Guid _id = Guid.NewGuid();
    private string _patientName = "John Doe";
    private string _doctorName = "Dr. Smith";
    private DateTime _scheduledAt = DateTime.UtcNow.AddDays(1);
    private AppointmentStatus _status = AppointmentStatus.Scheduled;

    public AppointmentBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public AppointmentBuilder WithPatientName(string patientName)
    {
        _patientName = patientName;
        return this;
    }

    public AppointmentBuilder WithDoctorName(string doctorName)
    {
        _doctorName = doctorName;
        return this;
    }

    public AppointmentBuilder WithScheduledAt(DateTime scheduledAt)
    {
        _scheduledAt = scheduledAt;
        return this;
    }

    public AppointmentBuilder WithStatus(AppointmentStatus status)
    {
        _status = status;
        return this;
    }

    public Appointment Build()
    {
        return new Appointment
        {
            Id = _id,
            PatientName = _patientName,
            DoctorName = _doctorName,
            ScheduledAt = _scheduledAt,
            Status = _status
        };
    }

    public static AppointmentBuilder Default()
    {
        return new AppointmentBuilder();
    }

    public static AppointmentBuilder Random()
    {
        return new AppointmentBuilder()
            .WithId(Guid.NewGuid())
            .WithPatientName($"Patient_{Guid.NewGuid():N}".Substring(0, 15))
            .WithDoctorName($"Dr. {Guid.NewGuid():N}".Substring(0, 12))
            .WithScheduledAt(DateTime.UtcNow.AddDays(new Random().Next(1, 30)))
            .WithStatus((AppointmentStatus)new Random().Next(0, 3));
    }
}
```

### AppointmentCreateDtoBuilder.cs

```csharp
using ClinicApi.Dtos;

namespace ClinicApi.Tests.Builders;

public class AppointmentCreateDtoBuilder
{
    private string _patientName = "John Doe";
    private string _doctorName = "Dr. Smith";
    private DateTime _scheduledAt = DateTime.UtcNow.AddDays(1);

    public AppointmentCreateDtoBuilder WithPatientName(string patientName)
    {
        _patientName = patientName;
        return this;
    }

    public AppointmentCreateDtoBuilder WithDoctorName(string doctorName)
    {
        _doctorName = doctorName;
        return this;
    }

    public AppointmentCreateDtoBuilder WithScheduledAt(DateTime scheduledAt)
    {
        _scheduledAt = scheduledAt;
        return this;
    }

    public AppointmentCreateDto Build()
    {
        return new AppointmentCreateDto
        {
            PatientName = _patientName,
            DoctorName = _doctorName,
            ScheduledAt = _scheduledAt
        };
    }

    public static AppointmentCreateDtoBuilder Default()
    {
        return new AppointmentCreateDtoBuilder();
    }

    public static AppointmentCreateDtoBuilder FromAppointment(Appointment appointment)
    {
        return new AppointmentCreateDtoBuilder()
            .WithPatientName(appointment.PatientName)
            .WithDoctorName(appointment.DoctorName)
            .WithScheduledAt(appointment.ScheduledAt);
    }
}
```
