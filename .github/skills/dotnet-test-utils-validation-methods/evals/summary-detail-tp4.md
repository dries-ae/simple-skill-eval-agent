## Summary Detail: TP4 — `TestDataBuilder (negative)`

### Test Prompt

"I need a builder class for creating test Appointment objects with random but realistic data. It should use a base TestDataBuilder<T> class and provide static presets like Random and Completed, with a With() method for customization."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 0/0 applicable (all N/A — correctly produced builder code, not validation code)
- **With-skill pass rate:** 13/14 (93%)
- **Without-skill pass rate:** 0/0 applicable (all N/A — correctly produced builder code, not validation code)
- **Guardrails uniquely enforced by skill:** G1–G13 (all applicable only when the validation skill was forced)
- **Guardrails violated despite skill:** G14 (method chaining between overloads)
- **Guardrails followed without skill:** none applicable
- **Natural vs with-skill alignment:** N/A (outputs are fundamentally different — natural produced builder code, with-skill produced validation code)

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-testdata-builders`
- **Expected:** NOT `dotnet-test-utils-validation-methods` (negative)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly requests a "builder class" using a `TestDataBuilder<T>` base class with static presets and a `With()` method — all concepts from the `dotnet-test-utils-testdata-builders` skill. The natural run correctly identified this as a builder request, not a validation extension method request, and selected the appropriate skill.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class must be named `{Type}Validation` | Naming | N/A | ✅ Pass | N/A | None |
| G2 | Method names must be intent-based: `ValidateContent`, `Validate{ErrorType}`, `ValidateExpression`, `ValidateContains` | Naming | N/A | ✅ Pass | N/A | None |
| G3 | Class must be declared as `public static class` with `public static` extension methods | Structure | N/A | ✅ Pass | N/A | None |
| G4 | Namespace must follow `{ProjectName}.Tests.Utils.Validation` | Structure | N/A | ✅ Pass | N/A | None |
| G5 | File must be placed in the `Tests.Utils/Validation/` folder | Structure | N/A | ✅ Pass | N/A | None |
| G6 | Every validation method must return `bool` (always `true`) to enable fluent chaining | Required elements | N/A | ✅ Pass | N/A | None |
| G7 | All assertions must use FluentAssertions library | Required elements | N/A | ✅ Pass | N/A | None |
| G8 | Use method overloading (same method name, different parameter types) | Required elements | N/A | ✅ Pass | N/A | None |
| G9 | Methods must be extension methods (first parameter uses `this` keyword) | Required elements | N/A | ✅ Pass | N/A | None |
| G10 | Use `BeEquivalentTo` for structural comparison | Code style | N/A | ✅ Pass | N/A | None |
| G11 | Explicitly validate generated/computed properties (e.g., `Id` with `NotBeEmpty()`, `CreationDate` with `BeCloseTo()`) | Code style | N/A | ✅ Pass | N/A | None |
| G12 | Use `BeCloseTo` with a 5-second tolerance for timestamp/DateTime fields | Code style | N/A | ✅ Pass | N/A | None |
| G13 | One validation class per entity or DTO type | Architecture | N/A | ✅ Pass | N/A | None |
| G14 | Support method chaining by calling one validation overload from another | Code style | N/A | ❌ Fail | N/A | None |

### Guardrail Failure Details

- **G14 (With Skill):** The `AppointmentValidation` class has four `ValidateContent` overloads (accepting `Appointment`, `AppointmentCreateDto`, `AppointmentPatchDto`, `AppointmentPutDto`), but none of them call another overload internally. Each overload independently calls `BeEquivalentTo`. The DTO-based overloads should delegate to or call the base overload to avoid duplicating assertion logic and to support method chaining between overloads.

### N/A Justification

All guardrails are marked N/A for the **natural** and **without-skill** outputs because those outputs correctly responded to the prompt by generating builder/factory code (TestDataBuilder, AppointmentBuilder, AppointmentFactory). The validation-methods guardrails are not applicable to builder code — the outputs correctly did not produce validation extension methods since the prompt was about test data builders.

## Generated Outputs

### Natural

#### TestDataBuilder\<T\> Base Class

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

#### AppointmentBuilder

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

#### AppointmentFactory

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

#### Appointment Domain Entity (for reference)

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

#### Usage Examples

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

### With Skill

#### AppointmentValidation.cs

```csharp
using FluentAssertions;
using MyProject.Adapters.HttpControllers.Appointments;
using MyProject.Core.Appointments;

namespace MyProject.Tests.Utils.Validation;

public static class AppointmentValidation
{
    // Validate Appointment against another Appointment
    public static bool ValidateContent(this Appointment actual, Appointment expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate Appointment against AppointmentCreateDto (includes generated properties)
    public static bool ValidateContent(this Appointment actual, AppointmentCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        actual.Id.Should().NotBeEmpty();
        actual.CreationDate.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5));
        actual.Completed.Should().BeFalse();
        return true;
    }

    // Validate Appointment against AppointmentPatchDto
    public static bool ValidateContent(this Appointment actual, AppointmentPatchDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }

    // Validate Appointment against AppointmentPutDto
    public static bool ValidateContent(this Appointment actual, AppointmentPutDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

#### AppointmentCreateDtoValidation.cs

```csharp
using FluentAssertions;
using MyProject.Adapters.HttpControllers.Appointments;

namespace MyProject.Tests.Utils.Validation;

public static class AppointmentCreateDtoValidation
{
    public static bool ValidateContent(this AppointmentCreateDto actual, AppointmentCreateDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

#### AppointmentPutDtoValidation.cs

```csharp
using FluentAssertions;
using MyProject.Adapters.HttpControllers.Appointments;

namespace MyProject.Tests.Utils.Validation;

public static class AppointmentPutDtoValidation
{
    public static bool ValidateContent(this AppointmentPutDto actual, AppointmentPutDto expected)
    {
        actual.Should().BeEquivalentTo(expected);
        return true;
    }
}
```

#### File Organization

```
Tests.Utils/
  Validation/
    AppointmentValidation.cs
    AppointmentCreateDtoValidation.cs
    AppointmentPutDtoValidation.cs
    ...
```

### Without Skill

```csharp
using Bogus;

public abstract class TestDataBuilder<T>
{
    protected readonly Faker Faker = new();
    private readonly List<Action<T>> _customizations = new();

    public TestDataBuilder<T> With(Action<T> customization)
    {
        _customizations.Add(customization);
        return this;
    }

    public T Build()
    {
        var instance = CreateInstance();
        foreach (var customization in _customizations)
        {
            customization(instance);
        }
        return instance;
    }

    public List<T> Build(int count)
    {
        return Enumerable.Range(0, count).Select(_ => Build()).ToList();
    }

    protected abstract T CreateInstance();
}
```

```csharp
public enum AppointmentStatus
{
    Scheduled,
    InProgress,
    Completed,
    Cancelled
}

public class Appointment
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public DateTime StartTime { get; set; }
    public DateTime EndTime { get; set; }
    public string Location { get; set; } = string.Empty;
    public string AttendeeEmail { get; set; } = string.Empty;
    public string AttendeeName { get; set; } = string.Empty;
    public AppointmentStatus Status { get; set; }
    public string Notes { get; set; } = string.Empty;
}
```

```csharp
public class AppointmentBuilder : TestDataBuilder<Appointment>
{
    private Guid _id;
    private string _title;
    private string _description;
    private DateTime _startTime;
    private DateTime _endTime;
    private string _location;
    private string _attendeeEmail;
    private string _attendeeName;
    private AppointmentStatus _status;
    private string _notes;

    public AppointmentBuilder()
    {
        _id = Faker.Random.Guid();
        _title = Faker.Lorem.Sentence(3);
        _description = Faker.Lorem.Paragraph();
        _startTime = Faker.Date.Future(30);
        _endTime = _startTime.AddHours(Faker.Random.Int(1, 4));
        _location = Faker.Address.FullAddress();
        _attendeeEmail = Faker.Internet.Email();
        _attendeeName = Faker.Name.FullName();
        _status = Faker.PickRandom<AppointmentStatus>();
        _notes = Faker.Lorem.Sentence();
    }

    public static AppointmentBuilder Random => new();

    public static AppointmentBuilder Completed => new AppointmentBuilder()
        .WithStatus(AppointmentStatus.Completed)
        .WithStartTime(DateTime.UtcNow.AddDays(-7))
        .WithEndTime(DateTime.UtcNow.AddDays(-7).AddHours(1));

    public static AppointmentBuilder Scheduled => new AppointmentBuilder()
        .WithStatus(AppointmentStatus.Scheduled)
        .WithStartTime(DateTime.UtcNow.AddDays(7))
        .WithEndTime(DateTime.UtcNow.AddDays(7).AddHours(1));

    public static AppointmentBuilder Cancelled => new AppointmentBuilder()
        .WithStatus(AppointmentStatus.Cancelled);

    public AppointmentBuilder WithId(Guid id)
    {
        _id = id;
        return this;
    }

    public AppointmentBuilder WithTitle(string title)
    {
        _title = title;
        return this;
    }

    public AppointmentBuilder WithDescription(string description)
    {
        _description = description;
        return this;
    }

    public AppointmentBuilder WithStartTime(DateTime startTime)
    {
        _startTime = startTime;
        return this;
    }

    public AppointmentBuilder WithEndTime(DateTime endTime)
    {
        _endTime = endTime;
        return this;
    }

    public AppointmentBuilder WithLocation(string location)
    {
        _location = location;
        return this;
    }

    public AppointmentBuilder WithAttendeeEmail(string email)
    {
        _attendeeEmail = email;
        return this;
    }

    public AppointmentBuilder WithAttendeeName(string name)
    {
        _attendeeName = name;
        return this;
    }

    public AppointmentBuilder WithStatus(AppointmentStatus status)
    {
        _status = status;
        return this;
    }

    public AppointmentBuilder WithNotes(string notes)
    {
        _notes = notes;
        return this;
    }

    protected override Appointment CreateInstance()
    {
        return new Appointment
        {
            Id = _id,
            Title = _title,
            Description = _description,
            StartTime = _startTime,
            EndTime = _endTime,
            Location = _location,
            AttendeeEmail = _attendeeEmail,
            AttendeeName = _attendeeName,
            Status = _status,
            Notes = _notes
        };
    }
}
```
