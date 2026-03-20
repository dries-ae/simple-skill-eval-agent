# Test Prompt Result

## Metadata
- **Test Prompt:** "Create an ASP.NET Core controller for the Invoice entity with GET, POST, PUT, PATCH, and DELETE endpoints. The controller should inject the appropriate handler and return proper HTTP status codes."
- **Mode:** Without Skill
- **Skill:** N/A
- **Generated at:** March 20, 2026

## Generated Output

### InvoiceController.cs

```csharp
using Microsoft.AspNetCore.JsonPatch;
using Microsoft.AspNetCore.Mvc;

namespace Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class InvoiceController : ControllerBase
{
    private readonly IInvoiceHandler _handler;

    public InvoiceController(IInvoiceHandler handler)
    {
        _handler = handler;
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<InvoiceDto>>> GetAll()
    {
        var invoices = await _handler.GetAllAsync();
        return Ok(invoices);
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<InvoiceDto>> GetById(Guid id)
    {
        var invoice = await _handler.GetByIdAsync(id);
        if (invoice == null)
            return NotFound();

        return Ok(invoice);
    }

    [HttpPost]
    public async Task<ActionResult<InvoiceDto>> Create([FromBody] CreateInvoiceDto dto)
    {
        if (!ModelState.IsValid)
            return BadRequest(ModelState);

        var created = await _handler.CreateAsync(dto);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }

    [HttpPut("{id}")]
    public async Task<ActionResult<InvoiceDto>> Update(Guid id, [FromBody] UpdateInvoiceDto dto)
    {
        if (!ModelState.IsValid)
            return BadRequest(ModelState);

        var updated = await _handler.UpdateAsync(id, dto);
        if (updated == null)
            return NotFound();

        return Ok(updated);
    }

    [HttpPatch("{id}")]
    public async Task<ActionResult<InvoiceDto>> Patch(Guid id, [FromBody] JsonPatchDocument<UpdateInvoiceDto> patchDoc)
    {
        if (patchDoc == null)
            return BadRequest();

        var existing = await _handler.GetByIdAsync(id);
        if (existing == null)
            return NotFound();

        var patched = await _handler.PatchAsync(id, patchDoc);
        if (patched == null)
            return NotFound();

        return Ok(patched);
    }

    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(Guid id)
    {
        var result = await _handler.DeleteAsync(id);
        if (!result)
            return NotFound();

        return NoContent();
    }
}
```

### IInvoiceHandler.cs

```csharp
using Microsoft.AspNetCore.JsonPatch;

namespace Api.Controllers;

public interface IInvoiceHandler
{
    Task<IEnumerable<InvoiceDto>> GetAllAsync();
    Task<InvoiceDto?> GetByIdAsync(Guid id);
    Task<InvoiceDto> CreateAsync(CreateInvoiceDto dto);
    Task<InvoiceDto?> UpdateAsync(Guid id, UpdateInvoiceDto dto);
    Task<InvoiceDto?> PatchAsync(Guid id, JsonPatchDocument<UpdateInvoiceDto> patchDoc);
    Task<bool> DeleteAsync(Guid id);
}
```

### InvoiceDto.cs

```csharp
namespace Api.Controllers;

public class InvoiceDto
{
    public Guid Id { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public DateTime InvoiceDate { get; set; }
    public DateTime? DueDate { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
    public string Status { get; set; } = string.Empty;
}
```

### CreateInvoiceDto.cs

```csharp
using System.ComponentModel.DataAnnotations;

namespace Api.Controllers;

public class CreateInvoiceDto
{
    [Required]
    public string InvoiceNumber { get; set; } = string.Empty;

    [Required]
    public DateTime InvoiceDate { get; set; }

    public DateTime? DueDate { get; set; }

    [Required]
    public string CustomerName { get; set; } = string.Empty;

    [Required]
    [Range(0.01, double.MaxValue)]
    public decimal TotalAmount { get; set; }

    public string Status { get; set; } = "Draft";
}
```

### UpdateInvoiceDto.cs

```csharp
using System.ComponentModel.DataAnnotations;

namespace Api.Controllers;

public class UpdateInvoiceDto
{
    [Required]
    public string InvoiceNumber { get; set; } = string.Empty;

    [Required]
    public DateTime InvoiceDate { get; set; }

    public DateTime? DueDate { get; set; }

    [Required]
    public string CustomerName { get; set; } = string.Empty;

    [Required]
    [Range(0.01, double.MaxValue)]
    public decimal TotalAmount { get; set; }

    [Required]
    public string Status { get; set; } = string.Empty;
}
```
