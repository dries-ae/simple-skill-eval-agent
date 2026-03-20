## Detail: TP1 — `BookReview full CRUD DTOs`

### Test Prompt

"Create the HTTP contract DTOs (Create, Patch, Put, and DetailsView) for a BookReview entity. A BookReview has a required BookId (foreign key), a required Title (max 100 chars), an optional Body (max 2000 chars), a required Rating (int), and an optional PublishedAt date. Place them in the appropriate contracts file."

### Generated Output (With Skill)

### File: `/Adapters/HttpControllers/BookReview/HttpContracts.cs`

```csharp
using System.ComponentModel.DataAnnotations;

namespace ProjectName.Adapters.HttpControllers.BookReviews;

public class BookReviewCreateDto
{
    public Guid? Id { get; set; }
    [Required]
    public required Guid? BookId { get; set; }
    [Required]
    [MaxLength(100)]
    public required string Title { get; set; }
    [MaxLength(2000)]
    public string? Body { get; set; }
    [Required]
    public required int? Rating { get; set; }
    public DateTime? PublishedAt { get; set; }
}

public class BookReviewPatchDto
{
    public Guid? BookId { get; set; }
    [MaxLength(100)]
    public string? Title { get; set; }
    [MaxLength(2000)]
    public string? Body { get; set; }
    public int? Rating { get; set; }
    public DateTime? PublishedAt { get; set; }
}

public class BookReviewPutDto
{
    [Required]
    public required Guid Id { get; set; }
    [Required]
    public required Guid BookId { get; set; }
    [Required]
    [MaxLength(100)]
    public required string Title { get; set; }
    [MaxLength(2000)]
    public string? Body { get; set; }
    [Required]
    public required int Rating { get; set; }
    public DateTime? PublishedAt { get; set; }
}

public class BookReviewDetailsViewDto
{
    public required Guid Id { get; set; }
    public required Guid BookId { get; set; }
    public required string Title { get; set; }
    public required string? Body { get; set; }
    public required int Rating { get; set; }
    public required DateTime? PublishedAt { get; set; }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 21/22 (95.5%)
- **Without-skill pass rate:** 12/22 (54.5%)
- **Guardrails uniquely enforced by the skill:** G1 (DTO naming pattern), G6 (file placement), G7 (namespace), G8 (CreateDto nullable Guid? Id), G9 (CreateDto required + [Required]), G10 (CreateDto foreign key nullable Guid with required), G16 (PutDto required non-nullable Id), G17 (PutDto required + [Required]), G19 (DetailsViewDto required keyword)
- **Guardrails violated despite the skill:** G22 (Property ordering — Rating, a core/required property, placed after Body, a descriptive/optional property, in all four DTOs)
