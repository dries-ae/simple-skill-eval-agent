# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a TestDataBuilder for a domain entity called `Appointment` in my healthcare .NET project `ClinicApi`. The entity has properties Id (Guid), PatientName (string), DoctorName (string), ScheduledAt (DateTime), and Status (AppointmentStatus enum). The AppointmentFactory already exists with Default and Random presets. Also create an AppointmentCreateDtoBuilder for the AppointmentCreateDto which maps PatientName, DoctorName, and ScheduledAt from the domain entity."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 25, 2026

## Generated Output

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
