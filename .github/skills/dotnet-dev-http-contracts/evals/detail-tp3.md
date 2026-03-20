## Detail: TP3 — `Appointment CreateDto & custom validation attribute`

### Test Prompt

"Add a CreateDto for an Appointment entity that has a required PatientId (foreign key), a required ScheduledDate that must not be in the past, a required Location (max 200), and an optional Notes field (max 1000). Also create the custom validation attribute needed for the date check."

### Generated Output (With Skill)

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 19/19 (100%)
- **Without-skill pass rate:** 3/19 (15.8%)
- **Guardrails uniquely enforced by the skill:** G1 (DTO naming), G2 (custom attribute naming), G3 (DTO namespace), G4 (validation attribute namespace), G6 (custom attribute structure with IsValid + FormatErrorMessage), G7 (DTO file placement), G8 (validation attribute file placement), G9 (nullable Guid? Id), G10 (required + [Required] pairing), G11 (foreign key nullable Guid with required), G12 (DateTime with validation uses required DateTime?), G15 ([NotPastDate] applied), G16 (property ordering), G17 (date comparison pattern), G18 (no non-nullable foreign keys in CreateDto), G19 (required keyword paired with [Required])
- **Guardrails violated despite the skill:** None
