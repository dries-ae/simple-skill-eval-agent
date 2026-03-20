## Detail: TP2 — `TeamMember PatchDto & DetailsViewDto`

### Test Prompt

"I need a PatchDto and a DetailsViewDto for a TeamMember entity. TeamMember has an Id, a Name (max 50), an Email, a list of ProjectIds, a JoinDate, and an IsActive flag. Make sure collections and nullability follow our conventions."

### Generated Output (With Skill)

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 19/19 (100%)
- **Without-skill pass rate:** 14/19 (73%)
- **Guardrails uniquely enforced by the skill:** G8 (PatchDto collections use `IEnumerable<T>?`), G9 (DetailsViewDto `required` keyword), G12 (DetailsViewDto collections use `required IEnumerable<T>`), G13 (`IEnumerable<T>` over `List<T>`), G15 (namespace pattern)
- **Guardrails violated despite the skill:** None
