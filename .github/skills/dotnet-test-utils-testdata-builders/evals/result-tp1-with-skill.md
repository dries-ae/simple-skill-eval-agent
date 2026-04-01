# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a TestDataBuilder for a domain entity called `Appointment` in my healthcare .NET project `ClinicApi`. The entity has properties Id (Guid), PatientName (string), DoctorName (string), ScheduledAt (DateTime), and Status (AppointmentStatus enum). The AppointmentFactory already exists with Default and Random presets. Also create an AppointmentCreateDtoBuilder for the AppointmentCreateDto which maps PatientName, DoctorName, and ScheduledAt from the domain entity."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 25, 2026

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
