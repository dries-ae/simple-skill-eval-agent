# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a builder class for creating test Appointment objects with random but realistic data. It should use a base TestDataBuilder<T> class and provide static presets like Random and Completed, with a With() method for customization."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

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

### Usage Examples

```csharp
// Create a random appointment
var appointment = AppointmentBuilder.Random.Build();

// Create a completed appointment
var completedAppointment = AppointmentBuilder.Completed.Build();

// Create a customized appointment using With()
var customAppointment = AppointmentBuilder.Random
    .With(a => a.Title = "Team Standup")
    .WithLocation("Conference Room B")
    .Build();

// Create multiple random appointments
var appointments = AppointmentBuilder.Random.Build(5);

// Create a scheduled appointment with specific details
var specificAppointment = AppointmentBuilder.Scheduled
    .WithTitle("Sprint Review")
    .WithAttendeeName("John Doe")
    .WithAttendeeEmail("john.doe@example.com")
    .Build();
```
