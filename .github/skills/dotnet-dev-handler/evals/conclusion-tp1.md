# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a handler for creating an Order entity in my TodoApi solution. The handler should validate that the current user has access, check that the provided CustomerId exists via an external CRM service, and then persist the new order to the repository."
- **Skill:** `dotnet-dev-handler`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Handler interface named `I<Entity><Action>Handler` (e.g., `IOrderCreateHandler`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Handler class named `<Entity><Action>Handler` (e.g., `OrderCreateHandler`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Namespace follows `<SolutionName>.Core.<EntityName>.Handlers` pattern | Naming | ✅ Pass | ❌ Fail | Positive |
| G4 | Primary constructor syntax for dependency injection (no traditional constructor with private fields) | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | Handler class implements its corresponding handler interface | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Dependencies injected as interfaces (ports) | Structure | ✅ Pass | ✅ Pass | None |
| G7 | Async method returning `Task<T>` or `Task` | Structure | ✅ Pass | ✅ Pass | None |
| G8 | Method signature: `HandleAsync(User currentUser, [Guid resourceId,] EntityDto dto)` — User passed as parameter, not injected as a service | Structure | ✅ Pass | ❌ Fail | Positive |
| G9 | Use domain-specific `UserException` exceptions (`Forbidden()`, `BadRequest(msg)`, etc.) — not generic .NET exceptions | Required elements | ✅ Pass | ❌ Fail | Positive |
| G10 | Authorization check performed first, before any business logic or persistence | Ordering | ✅ Pass | ✅ Pass | None |
| G11 | Full operation order followed: Authorization → Input Validation → External Validation → Business Logic → Persistence → Return | Ordering | ✅ Pass | ✅ Pass | None |
| G12 | Use mapping/extension methods for DTO-to-domain conversion (e.g., `dto.ToOrder()`) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G13 | Private helper methods for external service validations | Required elements | ✅ Pass | ❌ Fail | Positive |
| G14 | Authorization via `IUserAuthorizationService` with `HasAccess(currentUser, ...)` pattern | Required elements | ✅ Pass | ❌ Fail | Positive |
| G15 | No infrastructure or controller logic in handlers (separation of concerns) | Prohibited patterns | ✅ Pass | ✅ Pass | None |

## Summary

- **Total guardrails evaluated:** 15
- **With-skill pass rate:** 15/15 (100%)
- **Without-skill pass rate:** 5/15 (33%)
- **Guardrails uniquely enforced by skill:** G1 (interface naming), G2 (class naming), G3 (namespace), G4 (primary constructor), G5 (implements interface), G8 (User as method parameter), G9 (UserException), G12 (mapping methods), G13 (private helper for external validation), G14 (IUserAuthorizationService pattern)
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G6 (interfaces for DI), G7 (async Task<T>), G10 (auth first), G11 (operation order), G15 (separation of concerns)

## Verdict

SKILL EFFECTIVE

The skill achieved a 100% pass rate versus 33% without it, demonstrating strong guardrail enforcement across 10 unique guardrails. The without-skill output diverged significantly — using a CQRS-style command pattern, traditional constructor injection, generic .NET exceptions, inline entity construction, and an ambient `ICurrentUserService` instead of the skill's prescribed `User` parameter and `IUserAuthorizationService` pattern. The five guardrails that both outputs satisfied (async signatures, interface-based DI, auth-first ordering, separation of concerns) reflect general best practices rather than skill-specific constraints.
