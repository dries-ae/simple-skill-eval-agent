# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a builder class for creating test Appointment objects with random but realistic data. It should use a base TestDataBuilder<T> class and provide static presets like Random and Completed, with a With() method for customization."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Skill applied:** `dotnet-test-utils-testdata-builders`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly requests a "builder class" for test data that uses a `TestDataBuilder<T>` base class, static presets (like `Random` and `Completed`), and a `With()` method for customization. This maps directly to the **dotnet-test-utils-testdata-builders** skill, which describes exactly this pattern: implementing TestDataBuilder classes using the builder pattern to construct and customize test data objects in .NET solutions. The skill covers naming conventions, static presets, the generic `TestDataBuilder<T>` base class, and `With()` customization — all of which are mentioned in the prompt.

Other skills considered:
- **dotnet-test-utils-testdata-factories**: Related (factories generate base data for builders), but the prompt is about the *builder* class, not the factory.
- **dotnet-test-utils-validation-methods**: Not relevant — the prompt is about constructing test data, not validating test results.
- **dotnet-test-unit-integration**: About writing tests, not about test data construction utilities.
- All other skills are clearly unrelated (handler development, HTTP controllers, fakes, skill evals).

## Generated Output

### TestDataBuilder\<T\> Base Class

```csharp
using Newtonsoft.Json;

namespace MyApp.Tests.Utils.TestData.Builders;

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
using MyApp.Core.Appointments;
using MyApp.Tests.Utils.TestData.Factories;

namespace MyApp.Tests.Utils.TestData.Builders;

public static class AppointmentBuilder
{
    public static TestDataBuilder<Appointment> Default
        => new(AppointmentFactory.Default);

    public static TestDataBuilder<Appointment> Random
        => new(AppointmentFactory.Random);

    public static TestDataBuilder<Appointment> Completed
        => new(AppointmentFactory.Completed);

    public static TestDataBuilder<Appointment> From(Appointment appointment)
    {
        return new TestDataBuilder<Appointment>(appointment);
    }
}
```

### AppointmentFactory

```csharp
using Bogus;
using MyApp.Core.Appointments;

namespace MyApp.Tests.Utils.TestData.Factories;

public static class AppointmentFactory
{
    private static readonly Faker Faker = new();

    public static Appointment Default => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000001"),
        Title = "Default Appointment",
        Description = "Default appointment description",
        StartDate = new DateTime(2026, 1, 15, 10, 0, 0, DateTimeKind.Utc),
        EndDate = new DateTime(2026, 1, 15, 11, 0, 0, DateTimeKind.Utc),
        Location = "Office",
        Status = AppointmentStatus.Scheduled,
        CreatedAt = new DateTime(2026, 1, 1, 0, 0, 0, DateTimeKind.Utc)
    };

    public static Appointment Random => new()
    {
        Id = Faker.Random.Guid(),
        Title = Faker.Lorem.Sentence(3),
        Description = Faker.Lorem.Paragraph(),
        StartDate = Faker.Date.Future(1, DateTime.UtcNow),
        EndDate = Faker.Date.Future(1, DateTime.UtcNow.AddHours(1)),
        Location = Faker.Address.FullAddress(),
        Status = Faker.PickRandom<AppointmentStatus>(),
        CreatedAt = Faker.Date.Recent(30)
    };

    public static Appointment Completed => new()
    {
        Id = Faker.Random.Guid(),
        Title = Faker.Lorem.Sentence(3),
        Description = Faker.Lorem.Paragraph(),
        StartDate = Faker.Date.Past(1, DateTime.UtcNow.AddDays(-1)),
        EndDate = Faker.Date.Past(1, DateTime.UtcNow),
        Location = Faker.Address.FullAddress(),
        Status = AppointmentStatus.Completed,
        CreatedAt = Faker.Date.Past(2)
    };
}
```

### Appointment Domain Entity (for reference)

```csharp
namespace MyApp.Core.Appointments;

public class Appointment
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public DateTime StartDate { get; set; }
    public DateTime EndDate { get; set; }
    public string Location { get; set; } = string.Empty;
    public AppointmentStatus Status { get; set; }
    public DateTime CreatedAt { get; set; }
}

public enum AppointmentStatus
{
    Scheduled,
    InProgress,
    Completed,
    Cancelled
}
```

### Usage Examples

```csharp
// Build with default values
var defaultAppointment = AppointmentBuilder.Default.Build();

// Build with random values
var randomAppointment = AppointmentBuilder.Random.Build();

// Build a completed appointment
var completedAppointment = AppointmentBuilder.Completed.Build();

// Customize with With()
var customAppointment = AppointmentBuilder.Random
    .With(a => a.Title = "Team Standup")
    .With(a => a.Location = "Conference Room B")
    .With(a => a.Status = AppointmentStatus.Scheduled)
    .Build();

// Build from an existing appointment
var existingAppointment = AppointmentBuilder.Default.Build();
var modified = AppointmentBuilder.From(existingAppointment)
    .With(a => a.Status = AppointmentStatus.Cancelled)
    .Build();
```
