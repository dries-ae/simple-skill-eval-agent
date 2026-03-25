## Summary Detail: TP3 — `AppointmentDetailsDto validation`

### Test Prompt

"Add validation methods for AppointmentDetailsDto — it's a DTO that aggregates an Appointment entity with a list of related TimeSlot entities. I need to verify the DTO properties map correctly to the source Appointment and that the TimeSlot ids are all present."

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 11/11 (100%)
- **With-skill pass rate:** 11/11 (100%)
- **Without-skill pass rate:** 5/11 (45.5%)
- **Guardrails uniquely enforced by skill:** G1, G2, G4, G6, G8, G14
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G3, G7, G9, G10, G13
- **Natural vs with-skill alignment:** 100%

## Detailed Results

### Skill Selection (Natural Run)

- **Skill selected:** `dotnet-test-utils-validation-methods`
- **Expected:** `dotnet-test-utils-validation-methods` (positive)
- **Result:** ✅ Correct
- **Reasoning:** The prompt explicitly asks for "validation methods" for a DTO and mentions verifying property mappings and collection membership — concepts that map directly to the skill's description. The runner correctly identified this as a validation extension method task rather than a builder, factory, or test task.

### Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class named `{Type}Validation` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G2 | Intent-based method names (`ValidateContent`, etc.) | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | `public static class` with `public static` extension methods | Structure | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G4 | Namespace `{ProjectName}.Tests.Utils.Validation` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G5 | File in `Tests.Utils/Validation/` folder | Structure | N/A | N/A | N/A | N/A |
| G6 | Methods return `bool` (always `true`) for fluent chaining | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | All assertions use FluentAssertions | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G8 | Method overloading for multiple scenarios | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Extension methods with `this` keyword | Required elements | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G10 | `BeEquivalentTo` for structural comparison | Code style | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G11 | Validate generated/computed properties | Code style | N/A | N/A | N/A | N/A |
| G12 | `BeCloseTo` with 5-second tolerance | Code style | N/A | N/A | N/A | N/A |
| G13 | One validation class per entity/DTO type | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G14 | Method chaining between overloads | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G1 (Without Skill):** Class is named `AppointmentDetailsDtoValidationExtensions` instead of the required `AppointmentDetailsDtoValidation` pattern.
- **G2 (Without Skill):** Methods are named `ShouldMatchAppointment`, `ShouldContainAllTimeSlotIds`, and `ShouldMatchAppointmentDetails` instead of using the intent-based naming convention (`ValidateContent`).
- **G4 (Without Skill):** No namespace is declared in the output. The guardrail requires `{ProjectName}.Tests.Utils.Validation`.
- **G6 (Without Skill):** All methods return `void` instead of `bool`. The fluent chaining pattern (returning `true`) is not implemented.
- **G8 (Without Skill):** Methods use different names for different scenarios instead of overloading a single method name with different parameter types.
- **G14 (Without Skill):** The composite method `ShouldMatchAppointmentDetails` calls other methods, but these are differently-named methods, not overloads. The guardrail requires one overload to delegate to another overload of the same method.

## Generated Outputs

### Natural

```csharp
using FluentAssertions;
using MyProject.Adapters.HttpControllers.Appointments;
using MyProject.Core.Appointments;
using MyProject.Core.TimeSlots;

namespace MyProject.Tests.Utils.Validation;

public static class AppointmentDetailsDtoValidation
{
    public static bool ValidateContent(
        this AppointmentDetailsDto actual,
        Appointment appointment,
        TimeSlot timeSlot)
    {
        return ValidateContent(actual, appointment, [timeSlot]);
    }

    public static bool ValidateContent(
        this AppointmentDetailsDto actual,
        Appointment appointment,
        IEnumerable<TimeSlot> timeSlots)
    {
        actual.Id.Should().Be(appointment.Id);
        actual.Title.Should().Be(appointment.Title);
        actual.Description.Should().Be(appointment.Description);
        actual.Date.Should().Be(appointment.Date);
        actual.Duration.Should().Be(appointment.Duration);
        actual.Status.Should().Be(appointment.Status);
        actual.TimeSlotIds.Should().BeEquivalentTo(timeSlots.Select(x => x.Id));
        return true;
    }
}
```

### With Skill

```csharp
using FluentAssertions;
using MyProject.Adapters.HttpControllers.Appointments;
using MyProject.Core.Appointments;
using MyProject.Core.TimeSlots;

namespace MyProject.Tests.Utils.Validation;

public static class AppointmentDetailsDtoValidation
{
    // Validate with a single related TimeSlot
    public static bool ValidateContent(
        this AppointmentDetailsDto actual,
        Appointment appointment,
        TimeSlot timeSlot)
    {
        return ValidateContent(actual, appointment, [timeSlot]);
    }

    // Validate with multiple related TimeSlots
    public static bool ValidateContent(
        this AppointmentDetailsDto actual,
        Appointment appointment,
        IEnumerable<TimeSlot> timeSlots)
    {
        actual.Id.Should().Be(appointment.Id);
        actual.Title.Should().Be(appointment.Title);
        actual.Description.Should().Be(appointment.Description);
        actual.Date.Should().Be(appointment.Date);
        actual.TimeSlotIds.Should().BeEquivalentTo(timeSlots.Select(x => x.Id));
        return true;
    }
}
```

### Without Skill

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
