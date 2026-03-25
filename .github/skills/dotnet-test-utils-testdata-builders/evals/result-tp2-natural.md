# Test Prompt Result

## Metadata
- **Test Prompt:** "I'm working on a healthcare scheduling system (namespace HealthScheduler) and I already have an AppointmentFactory with Default and Random presets. How would I set up a builder for the Appointment entity along with an AppointmentDetailsDtoBuilder that aggregates data from an Appointment and multiple Patient objects?"
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks about setting up a **builder** for a domain entity (`Appointment`) and a **DTO builder** (`AppointmentDetailsDtoBuilder`) that aggregates data from multiple sources. This maps directly to the `dotnet-test-utils-testdata-builders` skill, which provides comprehensive guidelines for implementing TestDataBuilder classes using the builder pattern. Key matching signals:

- The user mentions "builder" twice — once for a domain entity, once for a DTO.
- The user references an existing `AppointmentFactory` with `Default` and `Random` presets, which is the standard factory dependency that TestDataBuilders wrap.
- The DTO builder aggregating data from multiple entities (an `Appointment` and multiple `Patient` objects) matches the "Complex DTO Builder Structure" pattern in the skill.
- No other skill is relevant: this is not about handlers, controllers, tests, fakes, validation methods, or factories — it's specifically about builder classes.

Other skills considered:
- `dotnet-test-utils-testdata-factories`: Covers factory generation, but the user already has a factory and is asking about builders.
- `dotnet-test-unit-integration`: Covers test structure, not test data builder utilities.
- `dotnet-dev-handler` / `dotnet-dev-http-controller`: Completely unrelated (application code, not test utilities).

## Generated Output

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
