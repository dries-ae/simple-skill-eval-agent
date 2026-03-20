# Test Prompt Result

## Metadata
- **Test Prompt:** "I need a delete handler for the Invoice entity. Before deleting, it should check if the invoice has any related InvoiceLine items and reject the deletion if it does. Also make sure only the owner can delete their own invoices."
- **Mode:** With Skill
- **Skill:** `dotnet-dev-handler`
- **Generated at:** March 20, 2026

## Generated Output

```csharp
public interface IInvoiceDeleteHandler
{
    Task HandleAsync(User currentUser, Guid resourceId);
}

public class InvoiceDeleteHandler(
    IInvoiceRepository invoiceRepository,
    IInvoiceLineRepository invoiceLineRepository,
    IUserAuthorizationService authorizationService)
    : IInvoiceDeleteHandler
{
    public async Task HandleAsync(User currentUser, Guid resourceId)
    {
        // 1. Get the resource
        var invoice = invoiceRepository.Get(resourceId);

        // 2. Silently succeed if not found (idempotent delete)
        if (invoice is null)
            return;

        // 3. Authorization check - only the owner can delete their own invoices
        if (!authorizationService.HasAccess(currentUser, invoice.ProfileId))
            throw UserException.Forbidden();

        // 4. Check for related entities (business rule)
        var invoiceLines = invoiceLineRepository.Find(x => x.InvoiceId == resourceId).ToList();
        if (invoiceLines.Count > 0)
            throw UserException.UnprocessableEntity("Cannot delete invoice with related invoice lines");

        // 5. Delete and persist
        invoiceRepository.Delete(invoice);
        invoiceRepository.SaveChanges();
    }
}
```
