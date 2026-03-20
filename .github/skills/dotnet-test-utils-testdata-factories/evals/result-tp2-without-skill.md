# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a factory class for the `Appointment` entity in the test utils project. The entity has Id (Guid), PatientId (Guid), DoctorId (Guid), ScheduledAt (DateTime), Notes (string), IsCancelled (bool), and Tags (List<string>). I need a Default, an Admin variant for doctor appointments, and a Random property."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using Bogus;

namespace TestUtils.Factories;

public static class AppointmentFactory
{
    private static readonly Faker _faker = new();

    public static Appointment Default => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000001"),
        PatientId = Guid.Parse("00000000-0000-0000-0000-000000000010"),
        DoctorId = Guid.Parse("00000000-0000-0000-0000-000000000020"),
        ScheduledAt = new DateTime(2026, 6, 15, 10, 0, 0, DateTimeKind.Utc),
        Notes = "Routine checkup",
        IsCancelled = false,
        Tags = new List<string> { "general", "checkup" }
    };

    public static Appointment Admin => new()
    {
        Id = Guid.Parse("00000000-0000-0000-0000-000000000002"),
        PatientId = Guid.Parse("00000000-0000-0000-0000-000000000010"),
        DoctorId = Guid.Parse("00000000-0000-0000-0000-000000000030"),
        ScheduledAt = new DateTime(2026, 6, 20, 14, 0, 0, DateTimeKind.Utc),
        Notes = "Doctor-scheduled admin appointment",
        IsCancelled = false,
        Tags = new List<string> { "admin", "doctor-scheduled" }
    };

    public static Appointment Random => new Faker<Appointment>()
        .RuleFor(a => a.Id, f => f.Random.Guid())
        .RuleFor(a => a.PatientId, f => f.Random.Guid())
        .RuleFor(a => a.DoctorId, f => f.Random.Guid())
        .RuleFor(a => a.ScheduledAt, f => f.Date.Future())
        .RuleFor(a => a.Notes, f => f.Lorem.Sentence())
        .RuleFor(a => a.IsCancelled, f => f.Random.Bool())
        .RuleFor(a => a.Tags, f => f.Make(f.Random.Int(1, 5), () => f.Lorem.Word()))
        .Generate();
}
```
