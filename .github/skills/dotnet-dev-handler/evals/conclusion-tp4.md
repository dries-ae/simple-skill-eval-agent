# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create an HTTP controller for the Order entity with POST, PUT, GET, and DELETE endpoints. The controller should inject the corresponding handler interfaces, map HTTP status codes, and follow RESTful conventions."
- **Skill:** `dotnet-dev-handler`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Handler interface naming: `I<Entity><Action>Handler` (e.g., `IOrderCreateHandler`, `IOrderPutHandler`, `IOrderDeleteHandler`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Handler class naming: `<Entity><Action>Handler` (e.g., `OrderCreateHandler`, `OrderCreateOrUpdateHandler`, `OrderDeleteHandler`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Handlers placed in `<SolutionName>.Core.<EntityName>.Handlers` namespace (e.g., `OrderApi.Core.Orders.Handlers`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G4 | Constructor injection of ports (repositories, services) as interfaces | Structure | ✅ Pass | ✅ Pass | None |
| G5 | Primary constructor syntax used (no field assignments or traditional constructor body) | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Port types follow naming conventions: `I<Entity>Repository`, `IUserAuthorizationService` | Naming | ✅ Pass | ❌ Fail | Positive |
| G7 | Handlers orchestrate business logic; no infrastructure or controller logic in handlers | Structure | ✅ Pass | ✅ Pass | None |
| G8 | Use mapping extension methods for DTO-to-domain conversions (e.g., `dto.ToOrder()`, `dto.ToEntity(x)`) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G9 | All handler methods are `async` and return `Task<T>` or `Task` | Structure | ✅ Pass | ✅ Pass | None |
| G10 | Standard method signature: `Task<Entity> HandleAsync(User currentUser, [Guid resourceId,] EntityDto dto)` — includes `User currentUser` parameter | Structure | ✅ Pass | ❌ Fail | Positive |
| G11 | Domain-specific exceptions used: `UserException.Forbidden()`, `UserException.BadRequest(...)`, `UserException.NotFound()`, `UserException.UnprocessableEntity(...)` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G12 | Authorization check using `authorizationService.HasAccess(currentUser, ...)` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G13 | Validate input and authorization before performing business actions | Ordering | ✅ Pass | ❌ Fail | Positive |
| G14 | Handler operation order: Authorization → Input Validation → External Validations → Resource Checks → Business Logic → Persistence → Return Result | Ordering | ✅ Pass | ❌ Fail | Positive |
| G15 | Create handler: accepts `EntityCreateDto`, returns `Task<Entity>`, follows create template pattern | Structure | ✅ Pass | ❌ Fail | Positive |
| G16 | Put handler interface named `IEntityPutHandler`, class named `EntityCreateOrUpdateHandler`, handles both create and update | Structure | ✅ Pass | ❌ Fail | Positive |
| G17 | Put handler includes ID mismatch validation: `if (resourceId != dto.Id) throw UserException.BadRequest(...)` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G18 | Delete handler: idempotent delete — silently succeed if resource not found (return, don't throw) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G19 | Delete handler checks for related entities before deleting and throws `UserException.UnprocessableEntity` if they exist | Required elements | ✅ Pass | ❌ Fail | Positive |
| G20 | Delete handler returns `Task` (void), not `Task<bool>` or other return types | Structure | ✅ Pass | ❌ Fail | Positive |
| G21 | Get handler returns `Task<IEnumerable<Entity>>` for collection queries | Structure | ✅ Pass | ❌ Fail | Positive |
| G22 | Resource existence check pattern: `var original = repository.Get(resourceId); if (original is null) throw UserException.NotFound();` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G23 | Controller delegates all business logic to handlers — no business logic in controller | Structure | ✅ Pass | ❌ Fail | Positive |
| G24 | Separate handler per operation (Create, Put, Get, GetById, Delete) — not a single handler for all operations | Structure | ✅ Pass | ✅ Pass | None |
| G25 | Handler method named `HandleAsync` (not `ExecuteAsync`, `RunAsync`, etc.) | Naming | ✅ Pass | ✅ Pass | None |
| G26 | Private helper methods within handlers for validation or complex logic encapsulation | Code style | ❌ Fail | ❌ Fail | None |

## Summary

- **Total guardrails evaluated:** 26
- **With-skill pass rate:** 25/26 (96%)
- **Without-skill pass rate:** 6/26 (23%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G5, G6, G8, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G20, G21, G22, G23
- **Guardrails violated despite skill:** G26 (private helper methods for validation — Create handler had no external validation requiring a helper)
- **Guardrails followed without skill:** G4, G7, G9, G24, G25

## Verdict

SKILL EFFECTIVE

The skill dramatically improved guardrail compliance from 23% to 96%. The with-skill output correctly followed handler naming conventions (`I<Entity><Action>Handler`), used primary constructors, included `User currentUser` in all signatures, applied `UserException` domain exceptions, followed the prescribed operation order, and implemented idiomatic patterns like idempotent delete and PUT create-or-update semantics. The without-skill output used generic naming (`ICreateOrderHandler`), traditional constructors, lacked authorization, and omitted nearly all domain-specific patterns.
