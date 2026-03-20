# Test Prompt Result

## Metadata
- **Test Prompt:** "Add a CreateDto for an Appointment entity that has a required PatientId (foreign key), a required ScheduledDate that must not be in the past, a required Location (max 200), and an optional Notes field (max 1000). Also create the custom validation attribute needed for the date check."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### NotInThePastAttribute.cs

```csharp
using System;
using System.ComponentModel.DataAnnotations;

namespace MyApp.Api.Validation;

[AttributeUsage(AttributeTargets.Property | AttributeTargets.Field, AllowMultiple = false)]
public class NotInThePastAttribute : ValidationAttribute
{
    public NotInThePastAttribute()
        : base("The {0} field must not be in the past.")
    {
    }

    protected override ValidationResult? IsValid(object? value, ValidationContext validationContext)
    {
        if (value is DateTime dateTime)
        {
            if (dateTime < DateTime.UtcNow)
            {
                return new ValidationResult(
                    FormatErrorMessage(validationContext.DisplayName),
                    new[] { validationContext.MemberName! });
            }
        }

        return ValidationResult.Success;
    }
}
```

### CreateAppointmentDto.cs

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using MyApp.Api.Validation;

namespace MyApp.Api.Dtos;

public class CreateAppointmentDto
{
    [Required]
    public Guid PatientId { get; set; }

    [Required]
    [NotInThePast]
    public DateTime ScheduledDate { get; set; }

    [Required]
    [MaxLength(200)]
    public string Location { get; set; } = string.Empty;

    [MaxLength(1000)]
    public string? Notes { get; set; }
}
```
