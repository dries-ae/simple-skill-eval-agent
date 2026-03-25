# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on a healthcare scheduling system (namespace HealthScheduler) and I already have an AppointmentFactory with Default and Random presets. How would I set up a builder for the Appointment entity along with an AppointmentDetailsDtoBuilder that aggregates data from an Appointment and multiple Patient objects?"
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 24, 2026

## Generated Output

### 1. Generic `TestDataBuilder<T>` Base Class

Ensure this class exists in your test utils project. It provides the fluent API and deep-copy immutability used by all concrete builders.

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

This follows the **Domain Entity Builder** pattern. It exposes `Default` and `Random` static properties that delegate to your existing `AppointmentFactory`, and a `From()` method for building from an existing instance.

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

This follows the **Complex DTO Builder** pattern. It aggregates data from a primary `Appointment` entity and multiple related `Patient` objects. The `From()` method accepts the appointment and a `params Patient[]` array, maps properties from both sources, and returns a `TestDataBuilder<AppointmentDetailsDto>`.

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

#### Basic Domain Entity Builder Usage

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
```

#### Building from an Existing Instance

```csharp
var existingAppointment = AppointmentFactory.Default;
var modifiedAppointment = AppointmentBuilder.From(existingAppointment)
    .With(a => a.Description = "Rescheduled appointment")
    .Build();
```

#### Complex DTO Builder Usage

```csharp
// Build DTO from an appointment and multiple patients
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
