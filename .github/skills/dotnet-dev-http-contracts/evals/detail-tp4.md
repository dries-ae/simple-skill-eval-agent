## Detail: TP4 — `Invoice controller (negative — expected dotnet-dev-http-controller)`

### Test Prompt

"Create an ASP.NET Core controller for the Invoice entity with GET, POST, PUT, PATCH, and DELETE endpoints. The controller should inject the appropriate handler and return proper HTTP status codes."

### Generated Output (With Skill)

### File: `/Adapters/HttpControllers/Invoices/HttpContracts.cs`

```csharp
using System.ComponentModel.DataAnnotations;

namespace InvoiceApi.Adapters.HttpControllers.Invoices;

public class InvoiceCreateDto
{
    public Guid? Id { get; set; }

    [Required]
    public required Guid? CustomerId { get; set; }

    [Required]
    [MaxLength(50)]
    public required string InvoiceNumber { get; set; }

    [MaxLength(500)]
    public string? Description { get; set; }

    [Required]
    public required decimal? Amount { get; set; }

    [Required]
    public required IEnumerable<Guid> LineItemIds { get; set; }

    [Required]
    [NotPastDate]
    public required DateTime? DueDate { get; set; }

    public bool? IsPaid { get; set; }
}

public class InvoicePatchDto
{
    public Guid? CustomerId { get; set; }

    [MaxLength(50)]
    public string? InvoiceNumber { get; set; }

    [MaxLength(500)]
    public string? Description { get; set; }

    public decimal? Amount { get; set; }

    public IEnumerable<Guid>? LineItemIds { get; set; }

    [NotPastDate]
    public DateTime? DueDate { get; set; }

    public bool? IsPaid { get; set; }
}

public class InvoicePutDto
{
    [Required]
    public required Guid Id { get; set; }

    [Required]
    public required Guid CustomerId { get; set; }

    [Required]
    [MaxLength(50)]
    public required string InvoiceNumber { get; set; }

    [MaxLength(500)]
    public string? Description { get; set; }

    [Required]
    public required decimal Amount { get; set; }

    [Required]
    public required IEnumerable<Guid> LineItemIds { get; set; }

    [Required]
    [NotPastDate]
    public required DateTime DueDate { get; set; }

    public bool IsPaid { get; set; }
}

public class InvoiceDetailsViewDto
{
    public required Guid Id { get; set; }
    public required Guid CustomerId { get; set; }
    public required string InvoiceNumber { get; set; }
    public required string? Description { get; set; }
    public required decimal Amount { get; set; }
    public required IEnumerable<Guid> LineItemIds { get; set; }
    public required DateTime DueDate { get; set; }
    public required DateTime CreationDate { get; set; }
    public required bool IsPaid { get; set; }
}
```

### File: `/Adapters/HttpControllers/ValidationAttributes/NotPastDateAttribute.cs`

```csharp
using System.ComponentModel.DataAnnotations;

namespace InvoiceApi.Adapters.HttpControllers.ValidationAttributes;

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

### File: `/Adapters/HttpControllers/Invoices/InvoicesController.cs`

```csharp
using Microsoft.AspNetCore.Mvc;

namespace InvoiceApi.Adapters.HttpControllers.Invoices;

[ApiController]
[Route("api/invoices")]
public class InvoicesController : ControllerBase
{
    private readonly IInvoiceHandler _handler;

    public InvoicesController(IInvoiceHandler handler)
    {
        _handler = handler;
    }

    [HttpGet("{id:guid}")]
    public async Task<ActionResult<InvoiceDetailsViewDto>> GetById(Guid id)
    {
        var result = await _handler.GetByIdAsync(id);
        if (result is null)
            return NotFound();
        return Ok(result);
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<InvoiceDetailsViewDto>>> GetAll()
    {
        var result = await _handler.GetAllAsync();
        return Ok(result);
    }

    [HttpPost]
    public async Task<ActionResult<InvoiceDetailsViewDto>> Create([FromBody] InvoiceCreateDto dto)
    {
        var result = await _handler.CreateAsync(dto);
        return CreatedAtAction(nameof(GetById), new { id = result.Id }, result);
    }

    [HttpPut("{id:guid}")]
    public async Task<ActionResult<InvoiceDetailsViewDto>> Put(Guid id, [FromBody] InvoicePutDto dto)
    {
        if (id != dto.Id)
            return BadRequest();

        var result = await _handler.PutAsync(dto);
        if (result is null)
            return NotFound();
        return Ok(result);
    }

    [HttpPatch("{id:guid}")]
    public async Task<ActionResult<InvoiceDetailsViewDto>> Patch(Guid id, [FromBody] InvoicePatchDto dto)
    {
        var result = await _handler.PatchAsync(id, dto);
        if (result is null)
            return NotFound();
        return Ok(result);
    }

    [HttpDelete("{id:guid}")]
    public async Task<IActionResult> Delete(Guid id)
    {
        var success = await _handler.DeleteAsync(id);
        if (!success)
            return NotFound();
        return NoContent();
    }
}
```

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Negative
- **With-skill pass rate:** 32/32 (100%)
- **Without-skill pass rate:** 6/32 (19%)
- **Guardrails uniquely enforced by the skill:** G1, G3, G4, G5, G6, G7, G8, G9, G10, G12, G13, G14, G15, G16, G17, G18, G19, G20, G21, G24, G25, G26, G27, G28, G29, G30
- **Guardrails violated despite the skill:** None
