# Test Prompt Result

## Metadata
- **Test Prompt:** "Create the HTTP contract DTOs (Create, Patch, Put, and DetailsView) for a BookReview entity. A BookReview has a required BookId (foreign key), a required Title (max 100 chars), an optional Body (max 2000 chars), a required Rating (int), and an optional PublishedAt date. Place them in the appropriate contracts file."
- **Mode:** With Skill
- **Skill:** `dotnet-dev-http-contracts`
- **Generated at:** March 20, 2026

## Generated Output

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
