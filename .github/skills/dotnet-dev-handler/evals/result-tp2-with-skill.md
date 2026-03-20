# Test Prompt Result

## Metadata
- **Test Prompt:** "Implement a PUT handler for the Appointment entity that supports both creating a new appointment and updating an existing one. It should validate that the resource ID in the route matches the DTO ID, check authorization, and use the appointment repository for persistence."
- **Mode:** With Skill
- **Skill:** `dotnet-dev-handler`
- **Generated at:** March 20, 2026

## Generated Output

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
