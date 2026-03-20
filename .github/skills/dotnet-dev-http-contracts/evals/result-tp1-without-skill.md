# Test Prompt Result

## Metadata
- **Test Prompt:** "Create the HTTP contract DTOs (Create, Patch, Put, and DetailsView) for a BookReview entity. A BookReview has a required BookId (foreign key), a required Title (max 100 chars), an optional Body (max 2000 chars), a required Rating (int), and an optional PublishedAt date. Place them in the appropriate contracts file."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
using System.ComponentModel.DataAnnotations;

namespace Api.Contracts.BookReviews;

public class CreateBookReviewRequest
{
    [Required]
    public Guid BookId { get; set; }

    [Required]
    [MaxLength(100)]
    public string Title { get; set; } = string.Empty;

    [MaxLength(2000)]
    public string? Body { get; set; }

    [Required]
    public int Rating { get; set; }

    public DateTime? PublishedAt { get; set; }
}

public class PutBookReviewRequest
{
    [Required]
    public Guid BookId { get; set; }

    [Required]
    [MaxLength(100)]
    public string Title { get; set; } = string.Empty;

    [MaxLength(2000)]
    public string? Body { get; set; }

    [Required]
    public int Rating { get; set; }

    public DateTime? PublishedAt { get; set; }
}

public class PatchBookReviewRequest
{
    public Guid? BookId { get; set; }

    [MaxLength(100)]
    public string? Title { get; set; }

    [MaxLength(2000)]
    public string? Body { get; set; }

    public int? Rating { get; set; }

    public DateTime? PublishedAt { get; set; }
}

public class BookReviewDetailsView
{
    public Guid Id { get; set; }
    public Guid BookId { get; set; }
    public string Title { get; set; } = string.Empty;
    public string? Body { get; set; }
    public int Rating { get; set; }
    public DateTime? PublishedAt { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
}
```
