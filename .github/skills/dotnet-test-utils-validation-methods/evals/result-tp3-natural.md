# Test Prompt Result

## Metadata
- **Test Prompt:** "Add validation methods for AppointmentDetailsDto — it's a DTO that aggregates an Appointment entity with a list of related TimeSlot entities. I need to verify the DTO properties map correctly to the source Appointment and that the TimeSlot ids are all present."
- **Mode:** Natural
- **Skill selected:** `dotnet-test-utils-validation-methods`
- **Skill applied:** `dotnet-test-utils-validation-methods`
- **Generated at:** March 24, 2026

## Skill Selection Reasoning

The prompt explicitly asks for "validation methods" for a DTO used in automated tests. This maps directly to the `dotnet-test-utils-validation-methods` skill, which is described as enabling "AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects." The prompt's requirements — verifying DTO properties map to a source entity and that related entity ids are present — align precisely with the skill's "Complex Entity Validation with Relationships" pattern (Section 5), which demonstrates validating aggregate DTOs against a primary entity and a collection of related entities. No other skill was a reasonable match: the handler, controller, test-integration, builder, factory, fake, and eval skills all address different concerns.

## Generated Output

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
