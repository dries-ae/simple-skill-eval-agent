# Test Prompt Result

## Metadata
- **Test Prompt:** "Add validation methods for AppointmentDetailsDto — it's a DTO that aggregates an Appointment entity with a list of related TimeSlot entities. I need to verify the DTO properties map correctly to the source Appointment and that the TimeSlot ids are all present."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** March 24, 2026

## Generated Output

```csharp
public class AppointmentDetailsDto
{
    public Guid Id { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    public DateTime Date { get; set; }
    public string Status { get; set; }
    public List<TimeSlotDto> TimeSlots { get; set; } = new();
}

public class TimeSlotDto
{
    public Guid Id { get; set; }
    public DateTime StartTime { get; set; }
    public DateTime EndTime { get; set; }
}

public class Appointment
{
    public Guid Id { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    public DateTime Date { get; set; }
    public string Status { get; set; }
}

public class TimeSlot
{
    public Guid Id { get; set; }
    public DateTime StartTime { get; set; }
    public DateTime EndTime { get; set; }
}
```

```csharp
using FluentAssertions;

public static class AppointmentDetailsDtoValidationExtensions
{
    public static void ShouldMatchAppointment(this AppointmentDetailsDto dto, Appointment appointment)
    {
        dto.Should().NotBeNull();
        dto.Id.Should().Be(appointment.Id);
        dto.Title.Should().Be(appointment.Title);
        dto.Description.Should().Be(appointment.Description);
        dto.Date.Should().Be(appointment.Date);
        dto.Status.Should().Be(appointment.Status);
    }

    public static void ShouldContainAllTimeSlotIds(this AppointmentDetailsDto dto, IEnumerable<TimeSlot> expectedTimeSlots)
    {
        dto.Should().NotBeNull();
        dto.TimeSlots.Should().NotBeNull();

        var expectedIds = expectedTimeSlots.Select(ts => ts.Id).ToList();
        var actualIds = dto.TimeSlots.Select(ts => ts.Id).ToList();

        actualIds.Should().BeEquivalentTo(expectedIds);
    }

    public static void ShouldMatchAppointmentDetails(
        this AppointmentDetailsDto dto,
        Appointment appointment,
        IEnumerable<TimeSlot> expectedTimeSlots)
    {
        dto.ShouldMatchAppointment(appointment);
        dto.ShouldContainAllTimeSlotIds(expectedTimeSlots);
    }
}
```

### Example Usage in Tests

```csharp
using Xunit;

public class AppointmentDetailsDtoTests
{
    [Fact]
    public void AppointmentDetailsDto_ShouldMapCorrectlyFromAppointment()
    {
        // Arrange
        var appointment = new Appointment
        {
            Id = Guid.NewGuid(),
            Title = "Checkup",
            Description = "Annual health checkup",
            Date = new DateTime(2026, 4, 15),
            Status = "Confirmed"
        };

        var timeSlots = new List<TimeSlot>
        {
            new TimeSlot { Id = Guid.NewGuid(), StartTime = new DateTime(2026, 4, 15, 9, 0, 0), EndTime = new DateTime(2026, 4, 15, 9, 30, 0) },
            new TimeSlot { Id = Guid.NewGuid(), StartTime = new DateTime(2026, 4, 15, 10, 0, 0), EndTime = new DateTime(2026, 4, 15, 10, 30, 0) }
        };

        // Act
        var dto = new AppointmentDetailsDto
        {
            Id = appointment.Id,
            Title = appointment.Title,
            Description = appointment.Description,
            Date = appointment.Date,
            Status = appointment.Status,
            TimeSlots = timeSlots.Select(ts => new TimeSlotDto
            {
                Id = ts.Id,
                StartTime = ts.StartTime,
                EndTime = ts.EndTime
            }).ToList()
        };

        // Assert
        dto.ShouldMatchAppointmentDetails(appointment, timeSlots);
    }

    [Fact]
    public void AppointmentDetailsDto_ShouldMatchAppointmentProperties()
    {
        // Arrange
        var appointment = new Appointment
        {
            Id = Guid.NewGuid(),
            Title = "Consultation",
            Description = "Initial consultation",
            Date = new DateTime(2026, 5, 1),
            Status = "Pending"
        };

        var dto = new AppointmentDetailsDto
        {
            Id = appointment.Id,
            Title = appointment.Title,
            Description = appointment.Description,
            Date = appointment.Date,
            Status = appointment.Status
        };

        // Assert
        dto.ShouldMatchAppointment(appointment);
    }

    [Fact]
    public void AppointmentDetailsDto_ShouldContainAllTimeSlotIds()
    {
        // Arrange
        var timeSlots = new List<TimeSlot>
        {
            new TimeSlot { Id = Guid.NewGuid() },
            new TimeSlot { Id = Guid.NewGuid() },
            new TimeSlot { Id = Guid.NewGuid() }
        };

        var dto = new AppointmentDetailsDto
        {
            Id = Guid.NewGuid(),
            TimeSlots = timeSlots.Select(ts => new TimeSlotDto { Id = ts.Id }).ToList()
        };

        // Assert
        dto.ShouldContainAllTimeSlotIds(timeSlots);
    }
}
```
