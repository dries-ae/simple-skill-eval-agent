# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a delete handler for the Invoice entity. Before deleting, it should check if the invoice has any related InvoiceLine items and reject the deletion if it does. Also make sure only the owner can delete their own invoices."
- **Mode:** Without Skill
- **Skill:** `N/A`
- **Generated at:** March 20, 2026

## Generated Output

### DeleteInvoiceCommand.cs

```csharp
using MediatR;

namespace Application.Invoices.Commands;

public record DeleteInvoiceCommand(Guid InvoiceId, Guid RequestingUserId) : IRequest<DeleteInvoiceResult>;
```

### DeleteInvoiceResult.cs

```csharp
namespace Application.Invoices.Commands;

public record DeleteInvoiceResult(bool Success, string? ErrorMessage = null);
```

### DeleteInvoiceHandler.cs

```csharp
using MediatR;
using Microsoft.EntityFrameworkCore;

namespace Application.Invoices.Commands;

public class DeleteInvoiceHandler : IRequestHandler<DeleteInvoiceCommand, DeleteInvoiceResult>
{
    private readonly IApplicationDbContext _dbContext;

    public DeleteInvoiceHandler(IApplicationDbContext dbContext)
    {
        _dbContext = dbContext;
    }

    public async Task<DeleteInvoiceResult> Handle(DeleteInvoiceCommand request, CancellationToken cancellationToken)
    {
        var invoice = await _dbContext.Invoices
            .Include(i => i.InvoiceLines)
            .FirstOrDefaultAsync(i => i.Id == request.InvoiceId, cancellationToken);

        if (invoice is null)
        {
            return new DeleteInvoiceResult(false, "Invoice not found.");
        }

        if (invoice.OwnerId != request.RequestingUserId)
        {
            return new DeleteInvoiceResult(false, "You are not authorized to delete this invoice.");
        }

        if (invoice.InvoiceLines.Any())
        {
            return new DeleteInvoiceResult(false, "Cannot delete an invoice that has related invoice lines.");
        }

        _dbContext.Invoices.Remove(invoice);
        await _dbContext.SaveChangesAsync(cancellationToken);

        return new DeleteInvoiceResult(true);
    }
}
```

### IApplicationDbContext.cs

```csharp
using Microsoft.EntityFrameworkCore;

namespace Application;

public interface IApplicationDbContext
{
    DbSet<Invoice> Invoices { get; }
    DbSet<InvoiceLine> InvoiceLines { get; }
    Task<int> SaveChangesAsync(CancellationToken cancellationToken);
}
```

### Invoice.cs (Entity)

```csharp
namespace Domain.Entities;

public class Invoice
{
    public Guid Id { get; set; }
    public Guid OwnerId { get; set; }
    public string InvoiceNumber { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
    public List<InvoiceLine> InvoiceLines { get; set; } = new();
}
```

### InvoiceLine.cs (Entity)

```csharp
namespace Domain.Entities;

public class InvoiceLine
{
    public Guid Id { get; set; }
    public Guid InvoiceId { get; set; }
    public Invoice Invoice { get; set; } = null!;
    public string Description { get; set; } = string.Empty;
    public decimal Amount { get; set; }
}
```
