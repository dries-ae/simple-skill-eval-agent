## Detail: TP3 — `Delete handler for Invoice entity`

### Test Prompt

"I need a delete handler for the Invoice entity. Before deleting, it should check if the invoice has any related InvoiceLine items and reject the deletion if it does. Also make sure only the owner can delete their own invoices."

### Generated Output (With Skill)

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

### Conclusion

- **Verdict:** SKILL EFFECTIVE
- **Test case type:** Positive
- **With-skill pass rate:** 18/18 (100%)
- **Without-skill pass rate:** 0/18 (0%)
- **Guardrails uniquely enforced by the skill:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18
- **Guardrails violated despite the skill:** None

The skill produced a perfect 100% compliance rate across all 18 guardrails, while the without-skill output followed none of them. The without-skill output used an entirely different architectural approach (MediatR + DbContext + result objects) that diverges from every convention defined in the skill. The with-skill output precisely matched the delete handler template from the skill, including idempotent delete semantics, primary constructor syntax, repository port injection, `UserException` error handling, and the prescribed operation order.
