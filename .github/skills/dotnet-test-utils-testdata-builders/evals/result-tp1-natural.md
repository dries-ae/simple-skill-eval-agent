# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a TestDataBuilder for a domain entity called `Appointment` in my healthcare .NET project `ClinicApi`. The entity has properties Id (Guid), PatientName (string), DoctorName (string), ScheduledAt (DateTime), and Status (AppointmentStatus enum). The AppointmentFactory already exists with Default and Random presets. Also create an AppointmentCreateDtoBuilder for the AppointmentCreateDto which maps PatientName, DoctorName, and ScheduledAt from the domain entity."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 25, 2026

## Skill Selection Reasoning

The prompt explicitly asks for **TestDataBuilder** classes for a domain entity and a DTO, following the builder pattern for test data construction. This directly matches the `dotnet-test-utils-testdata-builders` skill, which is described as providing "comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. It defines clear instructions and code patterns for creating builder classes that use the builder pattern to construct, configure, and customize test data objects in a centralized, reusable, and user-friendly way."

Other skills considered:
- `dotnet-test-utils-testdata-factories`: Covers TestDataFactory generation using Bogus. The prompt mentions the factory already exists, so this skill is not needed.
- `dotnet-test-utils-testdoubles-fakes`: Covers Fakes/TestDoubles with NSubstitute — not relevant to builder creation.
- `dotnet-test-unit-integration`: Covers unit integration tests — not relevant to test data builder creation.
- `dotnet-dev-handler`, `dotnet-dev-http-controller`: Application code skills — not relevant.

The `dotnet-test-utils-testdata-builders` skill is the clear and unambiguous match.

## Generated Output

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
