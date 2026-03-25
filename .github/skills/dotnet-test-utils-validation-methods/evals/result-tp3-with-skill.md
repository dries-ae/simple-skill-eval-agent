# Test Prompt Result

## Metadata
- **Test Prompt:** "Add validation methods for AppointmentDetailsDto — it's a DTO that aggregates an Appointment entity with a list of related TimeSlot entities. I need to verify the DTO properties map correctly to the source Appointment and that the TimeSlot ids are all present."
- **Mode:** With Skill
- **Skill selected:** `none`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 24, 2026

## Generated Output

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
