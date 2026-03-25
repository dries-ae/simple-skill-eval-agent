# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on a healthcare scheduling system (namespace HealthScheduler) and I already have an AppointmentFactory with Default and Random presets. How would I set up a builder for the Appointment entity along with an AppointmentDetailsDtoBuilder that aggregates data from an Appointment and multiple Patient objects?"
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

### Domain Entities and DTO

```csharp
namespace HealthScheduler;

public class Appointment
{
    public Guid Id { get; set; }
    public DateTime ScheduledAt { get; set; }
    public TimeSpan Duration { get; set; }
    public string Location { get; set; } = string.Empty;
    public string Status { get; set; } = "Scheduled";
    public Guid PrimaryPatientId { get; set; }
    public string Notes { get; set; } = string.Empty;
}
```

```csharp
namespace HealthScheduler;

public class Patient
{
    public Guid Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public DateTime DateOfBirth { get; set; }
    public string Email { get; set; } = string.Empty;
}
```

```csharp
namespace HealthScheduler;

public class AppointmentDetailsDto
{
    public Guid AppointmentId { get; set; }
    public DateTime ScheduledAt { get; set; }
    public TimeSpan Duration { get; set; }
    public string Location { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public string Notes { get; set; } = string.Empty;
    public List<PatientSummary> Patients { get; set; } = new();
}

public class PatientSummary
{
    public Guid PatientId { get; set; }
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}
```

### AppointmentBuilder

```csharp
using HealthScheduler;

namespace HealthScheduler.Tests.Builders;

public class AppointmentBuilder
{
    private Guid _id = Guid.NewGuid();
    private DateTime _scheduledAt = DateTime.UtcNow.AddDays(1);
    private TimeSpan _duration = TimeSpan.FromMinutes(30);
    private string _location = "Room 101";
    private string _status = "Scheduled";
    private Guid _primaryPatientId = Guid.NewGuid();
    private string _notes = string.Empty;

    public AppointmentBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public AppointmentBuilder WithScheduledAt(DateTime scheduledAt)
    {
        _scheduledAt = scheduledAt;
        return this;
    }

    public AppointmentBuilder WithDuration(TimeSpan duration)
    {
        _duration = duration;
        return this;
    }

    public AppointmentBuilder WithLocation(string location)
    {
        _location = location;
        return this;
    }

    public AppointmentBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public AppointmentBuilder WithPrimaryPatientId(Guid primaryPatientId)
    {
        _primaryPatientId = primaryPatientId;
        return this;
    }

    public AppointmentBuilder WithNotes(string notes)
    {
        _notes = notes;
        return this;
    }

    public Appointment Build()
    {
        return new Appointment
        {
            Id = _id,
            ScheduledAt = _scheduledAt,
            Duration = _duration,
            Location = _location,
            Status = _status,
            PrimaryPatientId = _primaryPatientId,
            Notes = _notes
        };
    }

    public static AppointmentBuilder Default()
    {
        return new AppointmentBuilder();
    }
}
```

### AppointmentDetailsDtoBuilder

```csharp
using HealthScheduler;

namespace HealthScheduler.Tests.Builders;

public class AppointmentDetailsDtoBuilder
{
    private Appointment _appointment;
    private readonly List<Patient> _patients = new();

    public AppointmentDetailsDtoBuilder()
    {
        _appointment = AppointmentBuilder.Default().Build();
    }

    public AppointmentDetailsDtoBuilder WithAppointment(Appointment appointment)
    {
        _appointment = appointment;
        return this;
    }

    public AppointmentDetailsDtoBuilder WithAppointment(Action<AppointmentBuilder> configure)
    {
        var builder = AppointmentBuilder.Default();
        configure(builder);
        _appointment = builder.Build();
        return this;
    }

    public AppointmentDetailsDtoBuilder WithPatient(Patient patient)
    {
        _patients.Add(patient);
        return this;
    }

    public AppointmentDetailsDtoBuilder WithPatients(IEnumerable<Patient> patients)
    {
        _patients.AddRange(patients);
        return this;
    }

    public AppointmentDetailsDto Build()
    {
        return new AppointmentDetailsDto
        {
            AppointmentId = _appointment.Id,
            ScheduledAt = _appointment.ScheduledAt,
            Duration = _appointment.Duration,
            Location = _appointment.Location,
            Status = _appointment.Status,
            Notes = _appointment.Notes,
            Patients = _patients.Select(p => new PatientSummary
            {
                PatientId = p.Id,
                FullName = $"{p.FirstName} {p.LastName}",
                Email = p.Email
            }).ToList()
        };
    }

    public static AppointmentDetailsDtoBuilder Default()
    {
        return new AppointmentDetailsDtoBuilder();
    }
}
```

### Usage Example

```csharp
using HealthScheduler.Tests.Builders;

public class AppointmentServiceTests
{
    [Fact]
    public void Should_Create_Appointment_Details_With_Multiple_Patients()
    {
        // Arrange
        var patient1 = new Patient
        {
            Id = Guid.NewGuid(),
            FirstName = "John",
            LastName = "Doe",
            DateOfBirth = new DateTime(1985, 3, 15),
            Email = "john.doe@example.com"
        };

        var patient2 = new Patient
        {
            Id = Guid.NewGuid(),
            FirstName = "Jane",
            LastName = "Smith",
            DateOfBirth = new DateTime(1990, 7, 22),
            Email = "jane.smith@example.com"
        };

        var appointment = AppointmentBuilder.Default()
            .WithScheduledAt(new DateTime(2026, 4, 1, 10, 0, 0, DateTimeKind.Utc))
            .WithDuration(TimeSpan.FromMinutes(45))
            .WithLocation("Consultation Room B")
            .WithNotes("Follow-up appointment")
            .Build();

        var dto = AppointmentDetailsDtoBuilder.Default()
            .WithAppointment(appointment)
            .WithPatient(patient1)
            .WithPatient(patient2)
            .Build();

        // Assert
        Assert.Equal(appointment.Id, dto.AppointmentId);
        Assert.Equal("Consultation Room B", dto.Location);
        Assert.Equal(2, dto.Patients.Count);
        Assert.Equal("John Doe", dto.Patients[0].FullName);
        Assert.Equal("Jane Smith", dto.Patients[1].FullName);
    }
}
```
