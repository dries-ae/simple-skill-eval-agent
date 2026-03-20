# Test Prompt Result

## Metadata
- **Test Prompt:** "Implement a PUT handler for the Appointment entity that supports both creating a new appointment and updating an existing one. It should validate that the resource ID in the route matches the DTO ID, check authorization, and use the appointment repository for persistence."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### PutAppointmentRequest.cs

```csharp
namespace MyApp.Application.Appointments;

public class PutAppointmentRequest
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public DateTime StartTime { get; set; }
    public DateTime EndTime { get; set; }
    public string? Description { get; set; }
    public Guid PatientId { get; set; }
    public Guid DoctorId { get; set; }
}
```

### PutAppointmentResponse.cs

```csharp
namespace MyApp.Application.Appointments;

public class PutAppointmentResponse
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public DateTime StartTime { get; set; }
    public DateTime EndTime { get; set; }
    public string? Description { get; set; }
    public Guid PatientId { get; set; }
    public Guid DoctorId { get; set; }
    public bool WasCreated { get; set; }
}
```

### IAppointmentRepository.cs

```csharp
namespace MyApp.Application.Appointments;

public interface IAppointmentRepository
{
    Task<Appointment?> GetByIdAsync(Guid id, CancellationToken cancellationToken);
    Task<Appointment> CreateAsync(Appointment appointment, CancellationToken cancellationToken);
    Task<Appointment> UpdateAsync(Appointment appointment, CancellationToken cancellationToken);
}
```

### IAuthorizationService.cs

```csharp
namespace MyApp.Application.Common;

public interface IAuthorizationService
{
    Task<bool> IsAuthorizedAsync(string action, string resource, CancellationToken cancellationToken);
}
```

### Appointment.cs

```csharp
namespace MyApp.Application.Appointments;

public class Appointment
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public DateTime StartTime { get; set; }
    public DateTime EndTime { get; set; }
    public string? Description { get; set; }
    public Guid PatientId { get; set; }
    public Guid DoctorId { get; set; }
}
```

### PutAppointmentHandler.cs

```csharp
using MyApp.Application.Common;

namespace MyApp.Application.Appointments;

public class PutAppointmentHandler
{
    private readonly IAppointmentRepository _appointmentRepository;
    private readonly IAuthorizationService _authorizationService;

    public PutAppointmentHandler(
        IAppointmentRepository appointmentRepository,
        IAuthorizationService authorizationService)
    {
        _appointmentRepository = appointmentRepository;
        _authorizationService = authorizationService;
    }

    public async Task<PutAppointmentResult> HandleAsync(
        Guid routeId,
        PutAppointmentRequest request,
        CancellationToken cancellationToken)
    {
        // Validate that route ID matches DTO ID
        if (routeId != request.Id)
        {
            return PutAppointmentResult.IdMismatch();
        }

        // Check authorization
        var isAuthorized = await _authorizationService.IsAuthorizedAsync(
            "Write", "Appointment", cancellationToken);

        if (!isAuthorized)
        {
            return PutAppointmentResult.Unauthorized();
        }

        // Check if the appointment already exists
        var existingAppointment = await _appointmentRepository.GetByIdAsync(
            routeId, cancellationToken);

        if (existingAppointment is null)
        {
            // Create new appointment
            var newAppointment = new Appointment
            {
                Id = request.Id,
                Title = request.Title,
                StartTime = request.StartTime,
                EndTime = request.EndTime,
                Description = request.Description,
                PatientId = request.PatientId,
                DoctorId = request.DoctorId
            };

            var created = await _appointmentRepository.CreateAsync(
                newAppointment, cancellationToken);

            return PutAppointmentResult.Created(MapToResponse(created));
        }
        else
        {
            // Update existing appointment
            existingAppointment.Title = request.Title;
            existingAppointment.StartTime = request.StartTime;
            existingAppointment.EndTime = request.EndTime;
            existingAppointment.Description = request.Description;
            existingAppointment.PatientId = request.PatientId;
            existingAppointment.DoctorId = request.DoctorId;

            var updated = await _appointmentRepository.UpdateAsync(
                existingAppointment, cancellationToken);

            return PutAppointmentResult.Updated(MapToResponse(updated));
        }
    }

    private static PutAppointmentResponse MapToResponse(Appointment appointment)
    {
        return new PutAppointmentResponse
        {
            Id = appointment.Id,
            Title = appointment.Title,
            StartTime = appointment.StartTime,
            EndTime = appointment.EndTime,
            Description = appointment.Description,
            PatientId = appointment.PatientId,
            DoctorId = appointment.DoctorId
        };
    }
}
```

### PutAppointmentResult.cs

```csharp
namespace MyApp.Application.Appointments;

public class PutAppointmentResult
{
    public bool IsSuccess { get; private set; }
    public bool WasCreated { get; private set; }
    public bool IsUnauthorized { get; private set; }
    public bool IsIdMismatch { get; private set; }
    public PutAppointmentResponse? Response { get; private set; }
    public string? ErrorMessage { get; private set; }

    public static PutAppointmentResult Created(PutAppointmentResponse response)
    {
        return new PutAppointmentResult
        {
            IsSuccess = true,
            WasCreated = true,
            Response = response
        };
    }

    public static PutAppointmentResult Updated(PutAppointmentResponse response)
    {
        return new PutAppointmentResult
        {
            IsSuccess = true,
            WasCreated = false,
            Response = response
        };
    }

    public static PutAppointmentResult Unauthorized()
    {
        return new PutAppointmentResult
        {
            IsUnauthorized = true,
            ErrorMessage = "You are not authorized to perform this action."
        };
    }

    public static PutAppointmentResult IdMismatch()
    {
        return new PutAppointmentResult
        {
            IsIdMismatch = true,
            ErrorMessage = "The resource ID in the route does not match the ID in the request body."
        };
    }
}
```

### AppointmentsController.cs

```csharp
using Microsoft.AspNetCore.Mvc;

namespace MyApp.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class AppointmentsController : ControllerBase
{
    private readonly PutAppointmentHandler _putAppointmentHandler;

    public AppointmentsController(PutAppointmentHandler putAppointmentHandler)
    {
        _putAppointmentHandler = putAppointmentHandler;
    }

    [HttpPut("{id:guid}")]
    public async Task<IActionResult> Put(
        [FromRoute] Guid id,
        [FromBody] PutAppointmentRequest request,
        CancellationToken cancellationToken)
    {
        var result = await _putAppointmentHandler.HandleAsync(id, request, cancellationToken);

        if (result.IsIdMismatch)
        {
            return BadRequest(result.ErrorMessage);
        }

        if (result.IsUnauthorized)
        {
            return Forbid();
        }

        if (result.WasCreated)
        {
            return CreatedAtAction(nameof(Put), new { id = result.Response!.Id }, result.Response);
        }

        return Ok(result.Response);
    }
}
```
