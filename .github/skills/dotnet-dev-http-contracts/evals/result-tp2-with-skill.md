# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a PatchDto and a DetailsViewDto for a TeamMember entity. TeamMember has an Id, a Name (max 50), an Email, a list of ProjectIds, a JoinDate, and an IsActive flag. Make sure collections and nullability follow our conventions."
- **Mode:** With Skill
- **Skill:** `dotnet-dev-http-contracts`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using System.ComponentModel.DataAnnotations;

namespace ProjectName.Adapters.HttpControllers.TeamMembers;

public class TeamMemberPatchDto
{
    [MaxLength(50)]
    public string? Name { get; set; }
    [EmailAddress]
    public string? Email { get; set; }
    public IEnumerable<Guid>? ProjectIds { get; set; }
    public DateTime? JoinDate { get; set; }
    public bool? IsActive { get; set; }
}

public class TeamMemberDetailsViewDto
{
    public required Guid Id { get; set; }
    public required string Name { get; set; }
    public required string Email { get; set; }
    public required IEnumerable<Guid> ProjectIds { get; set; }
    public required DateTime JoinDate { get; set; }
    public required bool IsActive { get; set; }
}
```
