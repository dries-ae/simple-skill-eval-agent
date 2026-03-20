# Test Prompts: dotnet-dev-handler

## Skill Under Test
- **Name:** `dotnet-dev-handler`
- **Description:** This agent skill provides guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern.
- **Path:** `.github/skills/dotnet-dev-handler/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Handler interface must be named `I<Entity><Action>Handler` (e.g., `IProfileCreateHandler`) | Naming |
| G2 | Handler class must be named `<Entity><Action>Handler` (e.g., `ProfileCreateHandler`) | Naming |
| G3 | Handlers must be placed in `<SolutionName>.Core.<EntityName>.Handlers` namespace/folder | Structure |
| G4 | Always use primary constructor syntax for injecting dependencies | Structure |
| G5 | Inject all dependencies as interfaces (ports) via constructor dependency injection | Structure |
| G6 | Use mapping classes or extension methods for DTO-to-domain conversions (e.g., `dto.ToEntity()`) rather than inline mapping | Separation of Concerns |
| G7 | Do not include infrastructure or controller logic in handlers | Separation of Concerns |
| G8 | All handler methods must be `async` and return `Task<T>` or `Task` | Async Signatures |
| G9 | Standard method signature: `Task<Entity> HandleAsync(User currentUser, [Guid resourceId,] EntityDto dto)` | Method Signature |
| G10 | Use domain-specific `UserException` factory methods for errors (`Forbidden()`, `BadRequest()`, `NotFound()`, `UnprocessableEntity()`, `Unauthorized()`, `InternalProblem()`) | Error Handling |
| G11 | Follow the standard operation order: Authorization → Input Validation → External Validations → Resource Checks → Business Logic → Persistence → Return Result | Ordering |
| G12 | Validate authorization before performing any business actions | Ordering |
| G13 | Use private helper methods within handlers for external validations and complex logic encapsulation | Structure |
| G14 | For PUT operations, validate ID mismatch between resource ID in URI and request body | Validation Pattern |
| G15 | Check resource existence with null checks and throw `UserException.NotFound()` | Validation Pattern |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a handler for creating an Order entity in my TodoApi solution. The handler should validate that the current user has access, check that the provided CustomerId exists via an external CRM service, and then persist the new order to the repository."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G8, G9, G10, G11, G12, G13
- **Justification:** This is a direct request to create a handler class for a create operation. It requires naming the interface and class correctly, placing it in the right namespace, using primary constructor injection with port interfaces, an async HandleAsync method, authorization-first ordering, UserException-based error handling, and a private helper for the external CRM validation.

### TP2 (Positive)
- **Prompt:** "Implement a PUT handler for the Appointment entity that supports both creating a new appointment and updating an existing one. It should validate that the resource ID in the route matches the DTO ID, check authorization, and use the appointment repository for persistence."
- **Guardrails exercised:** G1, G2, G4, G5, G6, G9, G10, G11, G14, G15
- **Justification:** This requests a create-or-update (PUT) handler, which exercises the ID mismatch validation guardrail (G14), DTO-to-domain mapping via extension methods (G6), resource existence checks (G15), the standard operation ordering (G11), and all core structural/naming conventions.

### TP3 (Positive)
- **Prompt:** "I need a delete handler for the Invoice entity. Before deleting, it should check if the invoice has any related InvoiceLine items and reject the deletion if it does. Also make sure only the owner can delete their own invoices."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G7, G8, G10, G11, G12, G15
- **Justification:** This requests a delete handler with business rule validation (related entities check using `UserException.UnprocessableEntity`), authorization enforcement, and resource existence checks. It exercises the separation of concerns guardrail (G7) by requiring pure business logic without infrastructure concerns, and the ordering guardrail (G11) for the delete flow pattern.

### TP4 (Negative)
- **Prompt:** "Create an HTTP controller for the Order entity with POST, PUT, GET, and DELETE endpoints. The controller should inject the corresponding handler interfaces, map HTTP status codes, and follow RESTful conventions."
- **Expected skill:** `dotnet-dev-http-controller`
- **Justification:** While this prompt operates in the same domain (ports and adapters, .NET AspNetCore) and references handler interfaces, it is explicitly requesting an HTTP controller, not a handler. Controller development—including route mapping, HTTP status code responses, and RESTful endpoint structure—falls under the `dotnet-dev-http-controller` skill, not the handler skill.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-http-controller` | This agent skill provides guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package. Guidelines in this skill follow the ports and adapters architecture pattern. |
| `dotnet-test-unit-integration` | This agent skill provides guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports. |
| `dotnet-test-integration` | This agent skill provides guidelines for implementing Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Integration tests verify that adapter implementations work correctly against real infrastructure such as databases (via Testcontainers) and external APIs (via WireMock). |
| `dotnet-test-utils-testdata-builders` | This agent skill provides comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. |
| `dotnet-test-utils-testdata-factories` | This agent skill enables the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects using the Bogus library. |
| `dotnet-test-utils-testdoubles-fakes` | This skill enables the AI agent to generate TestDoubles, specifically Fakes, to support automated tests in a .NET solution using the ports and adapters (hexagonal) architecture. |
| `dotnet-test-utils-validation-methods` | This skill enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects. |
| `skill-evals` | This agent skill provides guidelines for evaluating the quality of Copilot agent skills. It covers skill selection and guardrail compliance evaluation dimensions. |
