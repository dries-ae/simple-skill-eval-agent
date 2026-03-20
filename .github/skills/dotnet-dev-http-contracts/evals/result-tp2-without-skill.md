# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a PatchDto and a DetailsViewDto for a TeamMember entity. TeamMember has an Id, a Name (max 50), an Email, a list of ProjectIds, a JoinDate, and an IsActive flag. Make sure collections and nullability follow our conventions."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;

namespace Api.DTOs;

public class TeamMemberPatchDto
{
    [MaxLength(50)]
    public string? Name { get; set; }

    [EmailAddress]
    public string? Email { get; set; }

    public List<Guid>? ProjectIds { get; set; }

    public DateTime? JoinDate { get; set; }

    public bool? IsActive { get; set; }
}

public class TeamMemberDetailsViewDto
{
    public Guid Id { get; set; }

    public string Name { get; set; } = string.Empty;

    public string Email { get; set; } = string.Empty;

    public List<Guid> ProjectIds { get; set; } = new();

    public DateTime JoinDate { get; set; }

    public bool IsActive { get; set; }
}
```
