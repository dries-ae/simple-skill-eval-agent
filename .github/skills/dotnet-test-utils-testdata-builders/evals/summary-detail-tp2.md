## Summary Detail: TP2 — `Appointment builder + complex DTO with params`

### Test Prompt

"I'm working on a healthcare scheduling system (namespace HealthScheduler) and I already have an AppointmentFactory with Default and Random presets. How would I set up a builder for the Appointment entity along with an AppointmentDetailsDtoBuilder that aggregates data from an Appointment and multiple Patient objects?"

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 17/17 (100%)
- **With-skill pass rate:** 17/17 (100%)
- **Without-skill pass rate:** 2/17 (11.8%)
- **Guardrails uniquely enforced by skill:** G1, G2, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G17, G18
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G3, G4
- **Natural vs with-skill alignment:** 100%

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Expected:** `dotnet-test-utils-testdata-builders` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks about setting up a "builder" for a domain entity and a DTO builder that aggregates data from multiple sources. The mention of an existing `AppointmentFactory` with `Default` and `Random` presets further aligns with the factory-delegation pattern central to the skill. The runner correctly identified this as a TestDataBuilder task rather than a factory, test, or handler task.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Builder classes must be placed in the `TestData/Builders` folder within the Test Utils project | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Namespace must follow `{ProjectName}.Tests.Utils.TestData.Builders` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Domain entity builders must be named `<DomainObject>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | DTO builders must be named `<DomainObject><DtoType>Builder` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G5 | All builder classes must be static classes with static properties and methods | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Static preset properties must return `TestDataBuilder<TEntity>` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | Every builder must include a `From()` method for creating builders from existing instances | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Every builder must provide at minimum `Default` and `Random` static presets | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | DTO builder `From()` methods must accept a domain entity (not the DTO) and map properties manually | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G11 | Complex DTO builders may accept multiple parameters using `params` for related entities | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G12 | All builders must use the generic `TestDataBuilder<T>` base class for fluent configuration | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G13 | `TestDataBuilder<T>` must use JSON serialization (Newtonsoft.Json) for deep copy in the constructor | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | `TestDataBuilder<T>` must have a `With(Action<T>)` method that returns `this` for fluent chaining | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G15 | `TestDataBuilder<T>` must have a `Build()` method that returns the configured instance | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G16 | When a required TestDataFactory class or method does not exist, it must be generated using the `dotnet-test-testutils-testdata-factories` skill | Ordering | N/A | N/A | N/A | N/A |
| G17 | Builders must follow consistent APIs — same structure and naming patterns across all builders | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | Builders must use proper using statements referencing Core domain and Factories namespaces | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G1 (Without Skill):** Builder classes are placed in a `HealthScheduler.Tests.Builders` namespace, implying a `Builders` folder directly under the test project rather than the required `TestData/Builders` folder within the Test Utils project.
- **G2 (Without Skill):** Namespace is `HealthScheduler.Tests.Builders` instead of the required `HealthScheduler.Tests.Utils.TestData.Builders`.
- **G5 (Without Skill):** Both `AppointmentBuilder` and `AppointmentDetailsDtoBuilder` are non-static instance classes with instance methods and fields, instead of static classes with static properties and methods.
- **G6 (Without Skill):** `Default()` is a static method returning `AppointmentBuilder` (the builder's own type), not `TestDataBuilder<Appointment>`.
- **G7 (Without Skill):** Builders use hardcoded default values in private fields instead of delegating to `AppointmentFactory` for base instance creation.
- **G8 (Without Skill):** Neither builder includes a `From()` method. The domain builder has no way to create a builder from an existing entity; the DTO builder uses `WithAppointment()` and `WithPatient()` methods instead.
- **G9 (Without Skill):** `AppointmentBuilder` has only a `Default()` method (not a property), and no `Random` preset. `AppointmentDetailsDtoBuilder` has only `Default()` with no `Random`.
- **G10 (Without Skill):** The DTO builder does not have a `From()` method that accepts a domain entity. Instead, it uses `WithAppointment()` and `WithPatient()` instance methods to compose data.
- **G11 (Without Skill):** The DTO builder does not use `params` for related entities. Instead, patients are added individually via `WithPatient(Patient)` or as a collection via `WithPatients(IEnumerable<Patient>)`.
- **G12 (Without Skill):** No `TestDataBuilder<T>` base class is defined or used. Each builder is a standalone instance class with property-specific `With*` methods.
- **G13 (Without Skill):** No `TestDataBuilder<T>` class exists; no JSON serialization deep copy is implemented.
- **G14 (Without Skill):** No generic `With(Action<T>)` method exists. Instead, individual `With*` methods set specific properties.
- **G15 (Without Skill):** While a `Build()` method exists on each builder, it is not on a `TestDataBuilder<T>` base class — it's on each concrete builder directly.
- **G17 (Without Skill):** The two builders follow inconsistent patterns: the domain builder uses individual property-setter `With*` methods, while the DTO builder uses entity-setter `With*` methods and an `Action<AppointmentBuilder>` callback overload. Neither follows the expected static-class-with-presets pattern.
- **G18 (Without Skill):** Using statements reference only `HealthScheduler` (the root namespace). There are no references to `Core` domain namespaces (e.g., `HealthScheduler.Core.Appointments`) or Factories namespaces (e.g., `HealthScheduler.Tests.Utils.TestData.Factories`).

## Generated Outputs

### Natural

### TestDataBuilder\<T\> (Generic Base Class)

```csharp
using Newtonsoft.Json;

namespace HealthScheduler.Tests.Utils.TestData.Builders;

public class TestDataBuilder<T>
{
    private readonly T _data;

    public TestDataBuilder(T data)
    {
        // Create a deep copy to prevent side effects
        var serialized = JsonConvert.SerializeObject(data);
        _data = JsonConvert.DeserializeObject<T>(serialized)!;
    }

    public TestDataBuilder<T> With(Action<T> update)
    {
        update(_data);
        return this;
    }

    public T Build()
    {
        return _data;
    }
}
```

### AppointmentBuilder

```csharp
using HealthScheduler.Core.Appointments;
using HealthScheduler.Tests.Utils.TestData.Factories;

namespace HealthScheduler.Tests.Utils.TestData.Builders;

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

### AppointmentDetailsDtoBuilder

```csharp
using HealthScheduler.Adapters.HttpControllers.Appointments;
using HealthScheduler.Core.Appointments;
using HealthScheduler.Core.Patients;

namespace HealthScheduler.Tests.Utils.TestData.Builders;

public static class AppointmentDetailsDtoBuilder
{
    public static TestDataBuilder<AppointmentDetailsDto> From(Appointment appointment, params Patient[] patients)
    {
        var data = new AppointmentDetailsDto
        {
            Id = appointment.Id,
            Title = appointment.Title,
            Description = appointment.Description,
            ScheduledDate = appointment.ScheduledDate,
            CreationDate = appointment.CreationDate,
            PatientIds = patients.Select(x => x.Id),
            PatientNames = patients.Select(x => $"{x.FirstName} {x.LastName}")
        };
        return new TestDataBuilder<AppointmentDetailsDto>(data);
    }
}
```

### Usage Examples

```csharp
// Build with default values
var defaultAppointment = AppointmentBuilder.Default.Build();

// Build with random values
var randomAppointment = AppointmentBuilder.Random.Build();

// Customize a single property
var appointment = AppointmentBuilder.Default
    .With(a => a.Title = "Annual Checkup")
    .Build();

// Customize multiple properties
var customAppointment = AppointmentBuilder.Random
    .With(a => a.Title = "Follow-up Visit")
    .With(a => a.ScheduledDate = new DateTime(2026, 4, 15, 10, 0, 0))
    .Build();

// Build from an existing entity
var clonedAppointment = AppointmentBuilder.From(existingAppointment)
    .With(a => a.Description = "Updated description")
    .Build();

// Build a details DTO from an appointment and patients
var detailsDto = AppointmentDetailsDtoBuilder
    .From(appointment, patient1, patient2)
    .Build();

// Build and customize a details DTO
var customDetailsDto = AppointmentDetailsDtoBuilder
    .From(appointment, patient1, patient2)
    .With(d => d.Title = "Overridden Title")
    .Build();
```

### With Skill

### 1. Generic `TestDataBuilder<T>` Base Class

```csharp
using Newtonsoft.Json;

namespace HealthScheduler.Tests.Utils.TestData.Builders;

public class TestDataBuilder<T>
{
    private readonly T _data;

    public TestDataBuilder(T data)
    {
        // Create a deep copy to prevent side effects
        var serialized = JsonConvert.SerializeObject(data);
        _data = JsonConvert.DeserializeObject<T>(serialized)!;
    }

    public TestDataBuilder<T> With(Action<T> update)
    {
        update(_data);
        return this;
    }

    public T Build()
    {
        return _data;
    }
}
```

### 2. `AppointmentBuilder` — Domain Entity Builder

```csharp
using HealthScheduler.Core.Appointments;
using HealthScheduler.Tests.Utils.TestData.Factories;

namespace HealthScheduler.Tests.Utils.TestData.Builders;

public static class AppointmentBuilder
{
    public static TestDataBuilder<Appointment> Default
        => new(AppointmentFactory.Default);

    public static TestDataBuilder<Appointment> Random
        => new(AppointmentFactory.Random);

    public static TestDataBuilder<Appointment> From(Appointment appointment)
    {
        return new TestDataBuilder<Appointment>(appointment);
    }
}
```

### 3. `AppointmentDetailsDtoBuilder` — Complex DTO Builder

```csharp
using HealthScheduler.Adapters.HttpControllers.Appointments;
using HealthScheduler.Core.Appointments;
using HealthScheduler.Core.Patients;

namespace HealthScheduler.Tests.Utils.TestData.Builders;

public static class AppointmentDetailsDtoBuilder
{
    public static TestDataBuilder<AppointmentDetailsDto> From(Appointment appointment, params Patient[] patients)
    {
        var data = new AppointmentDetailsDto
        {
            Id = appointment.Id,
            Title = appointment.Title,
            Description = appointment.Description,
            ScheduledDate = appointment.ScheduledDate,
            CreationDate = appointment.CreationDate,
            PatientIds = patients.Select(p => p.Id),
            PatientNames = patients.Select(p => $"{p.FirstName} {p.LastName}")
        };
        return new TestDataBuilder<AppointmentDetailsDto>(data);
    }
}
```

### 4. Usage Examples

```csharp
// Build with default values
var defaultAppointment = AppointmentBuilder.Default.Build();

// Build with random values
var randomAppointment = AppointmentBuilder.Random.Build();

// Customize a single property
var appointment = AppointmentBuilder.Default
    .With(a => a.Title = "Follow-up Consultation")
    .Build();

// Customize multiple properties
var customAppointment = AppointmentBuilder.Random
    .With(a => a.Title = "Annual Checkup")
    .With(a => a.ScheduledDate = new DateTime(2026, 6, 15, 10, 0, 0))
    .Build();

// Building from an existing instance
var existingAppointment = AppointmentFactory.Default;
var modifiedAppointment = AppointmentBuilder.From(existingAppointment)
    .With(a => a.Description = "Rescheduled appointment")
    .Build();

// Complex DTO builder usage
var appointment = AppointmentFactory.Default;
var patients = new[]
{
    PatientFactory.Default,
    PatientFactory.Random
};
var detailsDto = AppointmentDetailsDtoBuilder
    .From(appointment, patients)
    .With(dto => dto.Title = "Updated Title")
    .Build();
```

### Without Skill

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
