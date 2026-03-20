# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a CreateDto for an Appointment entity that has a required PatientId (foreign key), a required ScheduledDate that must not be in the past, a required Location (max 200), and an optional Notes field (max 1000). Also create the custom validation attribute needed for the date check."
- **Mode:** With Skill
- **Skill:** `dotnet-dev-http-contracts`
- **Generated at:** March 20, 2026

## Generated Output

### Custom Validation Attribute

**File:** `/Adapters/HttpControllers/ValidationAttributes/NotPastDateAttribute.cs`

```csharp
using System.ComponentModel.DataAnnotations;

namespace AppointmentApi.Adapters.HttpControllers.ValidationAttributes;

public class NotPastDateAttribute : ValidationAttribute
{
    public override bool IsValid(object value)
    {
        if (value is DateTime date)
        {
            return date.Date >= DateTime.Now.Date;
        }
        return true;
    }

    public override string FormatErrorMessage(string name)
    {
        return $"{name} cannot be in the past.";
    }
}
```

### AppointmentCreateDto

**File:** `/Adapters/HttpControllers/Appointment/ApiContracts.cs`

```csharp
using System.ComponentModel.DataAnnotations;
using AppointmentApi.Adapters.HttpControllers.ValidationAttributes;

namespace AppointmentApi.Adapters.HttpControllers.Appointment;

public class AppointmentCreateDto
{
    public Guid? Id { get; set; }
    [Required]
    public required Guid? PatientId { get; set; }
    [Required]
    [MaxLength(200)]
    public required string Location { get; set; }
    [MaxLength(1000)]
    public string? Notes { get; set; }
    [Required]
    [NotPastDate]
    public required DateTime? ScheduledDate { get; set; }
}
```
