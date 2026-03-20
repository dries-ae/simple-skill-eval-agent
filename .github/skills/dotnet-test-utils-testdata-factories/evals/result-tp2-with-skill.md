# Test Prompt Result

## Metadata
- **Test Prompt:** "Generate a factory class for the `Appointment` entity in the test utils project. The entity has Id (Guid), PatientId (Guid), DoctorId (Guid), ScheduledAt (DateTime), Notes (string), IsCancelled (bool), and Tags (List<string>). I need a Default, an Admin variant for doctor appointments, and a Random property."
- **Mode:** With Skill
- **Skill:** `dotnet-test-utils-testdata-factories`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using Bogus;
using TodoApi.Core.Appointments;

namespace TodoApi.Tests.Utils.TestData.Factories;

public static class AppointmentFactory
{
    private static readonly Faker<Appointment> Generator = new Faker<Appointment>()
        .RuleFor(x => x.Id, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.PatientId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.DoctorId, faker => faker.Database.Random.Uuid())
        .RuleFor(x => x.ScheduledAt, faker =>
        {
            var dt = faker.Date.Future();
            return new DateTime(dt.Year, dt.Month, dt.Day, dt.Hour, dt.Minute, dt.Second, DateTimeKind.Utc);
        })
        .RuleFor(x => x.Notes, faker => faker.Lorem.Paragraph())
        .RuleFor(x => x.IsCancelled, faker => faker.Random.Bool())
        .RuleFor(x => x.Tags, faker => faker.Make(3, () => faker.Lorem.Word()));

    public static Appointment Default
        => new()
        {
            Id = new Guid("55555555-eeee-eeee-eeee-555555555555"),
            PatientId = new Guid("66666666-ffff-ffff-ffff-666666666666"),
            DoctorId = new Guid("77777777-aaaa-aaaa-aaaa-777777777777"),
            ScheduledAt = new DateTime(),
            Notes = "Default Notes",
            IsCancelled = false,
            Tags = []
        };

    public static Appointment Admin
        => new()
        {
            Id = new Guid("88888888-bbbb-bbbb-bbbb-888888888888"),
            PatientId = new Guid("99999999-cccc-cccc-cccc-999999999999"),
            DoctorId = new Guid("00000000-dddd-dddd-dddd-000000000000"),
            ScheduledAt = new DateTime(),
            Notes = "Default Admin Notes",
            IsCancelled = false,
            Tags = []
        };

    public static Appointment Random
        => Generator.Generate();
}
```
