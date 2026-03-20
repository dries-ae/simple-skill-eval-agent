## Detail: TP2 — `PUT handler for Appointment entity`

### Test Prompt

"Implement a PUT handler for the Appointment entity that supports both creating a new appointment and updating an existing one. It should validate that the resource ID in the route matches the DTO ID, check authorization, and use the appointment repository for persistence."

### Generated Output (With Skill)

```csharp
// File: <SolutionName>.Core.Appointments.Handlers/IAppointmentPutHandler.cs

public interface IAppointmentPutHandler
{
    Task<Appointment> HandleAsync(User currentUser, Guid resourceId, AppointmentPutDto dto);
}
```

```csharp
// File: <SolutionName>.Core.Appointments.Handlers/AppointmentCreateOrUpdateHandler.cs

public class AppointmentCreateOrUpdateHandler(
    IAppointmentRepository appointmentRepository,
    IUserAuthorizationService authorizationService)
    : IAppointmentPutHandler
{
    public async Task<Appointment> HandleAsync(User currentUser, Guid resourceId, AppointmentPutDto dto)
    {
        // 1. Authorization check first
        if (!authorizationService.HasAccess(currentUser, dto.ProfileId))
            throw UserException.Forbidden();

        // 2. ID mismatch validation
        if (resourceId != dto.Id)
            throw UserException.BadRequest("Mismatch between resource ID in URI and request body");

        // 3. Check if resource exists
        var original = appointmentRepository.Get(resourceId);

        if (original == null)
        {
            // Create new resource
            return CreateAppointment(dto);
        }

        // 4. Additional validation for updates (e.g., prevent ownership change)
        if (original.ProfileId != dto.ProfileId)
            throw UserException.Forbidden();

        // 5. Update existing resource
        var result = appointmentRepository.Update(resourceId, x => dto.ToAppointment(x));
        appointmentRepository.SaveChanges();

        return result;
    }

    private Appointment CreateAppointment(AppointmentPutDto dto)
    {
        var appointment = dto.ToNewAppointment();
        var result = appointmentRepository.Create(appointment);
        appointmentRepository.SaveChanges();

        return result;
    }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 21/21 (100%)
- **Without-skill pass rate:** 5/21 (24%)
- **Guardrails uniquely enforced by the skill:** G1, G2, G3, G4, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G18, G19
- **Guardrails violated despite the skill:** None

The skill had a decisive impact on the generated output. The with-skill output achieved 100% compliance across all 21 guardrails, while the without-skill output passed only 5 (24%). The without-skill output deviated substantially by using a result-object pattern instead of domain exceptions, traditional constructors instead of primary constructors, no handler interface, a non-standard method signature missing `User currentUser`, and incorrect operation ordering — all of which were correctly enforced when the skill was active.
