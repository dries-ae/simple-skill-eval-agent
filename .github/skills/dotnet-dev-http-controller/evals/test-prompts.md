# Test Prompts: dotnet-dev-http-controller

## Skill Under Test
- **Name:** `dotnet-dev-http-controller`
- **Description:** This agent skill provides guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package. Guidelines in this skill follow the ports and adapters architecture pattern.
- **Path:** `.github/skills/dotnet-dev-http-controller/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Controller class must have `[ApiController]`, `[Route]`, `[Authorize]`, and `[Produces("application/json")]` attributes. | Structure |
| G2 | Controllers must be placed in `Adapters/HttpControllers/{Domain}/` folder structure. | Structure |
| G3 | Controllers must be named `{Domain}ApiController` and inherit from `ControllerBase`. | Naming |
| G4 | Handler interfaces must be injected via primary constructor parameters using concise primary constructor syntax. | Dependency Injection |
| G5 | Handler interfaces must be named `I{Domain}{Action}Handler` and reside in `Core.{Domain}.Handlers` namespace. | Naming |
| G6 | Endpoints must accept and return DTOs following naming patterns (`{Domain}CreateDto`, `{Domain}PatchDto`, `{Domain}PutDto`, `{Domain}DetailsDto`); never expose domain models directly. | DTO Usage |
| G7 | Use `[Route("{domain}")]` for base path, HTTP verb attributes (`[HttpGet]`, `[HttpPost]`, etc.) for endpoints, and route constraints for resource IDs (`{resourceId:Guid}`). | Routing |
| G8 | Apply `[Authorize(Roles = nameof(UserRole.Admin))]` for admin-only endpoints; class-level `[Authorize]` for default authentication. | Authorization |
| G9 | Document all possible HTTP status codes with `[ProducesResponseType]` and return `ActionResult<T>` for typed responses. | Response Documentation |
| G10 | Controllers must not contain business logic; delegate all operations to injected handler interfaces. | Separation of Concerns |
| G11 | Extract current user via `User.ToUser()` and pass to handlers needing authorization context. | User Context |
| G12 | Use extension methods for mapping results to DTOs (e.g., `result.ToEntityDetailsDto()`); use LINQ `.Select()` for collections. | Mapping |
| G13 | Mapping extension methods must reside in `Core.{Domain}.Mapping` namespace. | Organization |
| G14 | Do not map DTOs to domain commands in the controller unless the DTO **is** the command; pass DTOs directly to handlers. | Mapping |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create an HTTP controller for the Orders domain with full CRUD operations (create, get by id, get all, update via patch, and delete) following ports and adapters architecture in my ASP.NET Core API."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14
- **Justification:** This is a direct request to generate a complete HTTP controller, which is the primary purpose of the skill. A full CRUD controller exercises nearly all guardrails: class-level attributes (G1), folder placement (G2), naming convention (G3), primary constructor injection (G4), handler interface naming (G5), DTO usage across all verb types (G6), routing and route constraints (G7), authorization patterns including admin-only endpoints (G8), response type documentation (G9), separation of concerns (G10), user context extraction (G11), mapping with extension methods (G12, G13), and passing DTOs directly to handlers (G14).

### TP2 (Positive)
- **Prompt:** "Add a PATCH endpoint to the existing ProductsApiController that accepts a ProductPatchDto, calls the product patch handler, maps the result to a ProductDetailsDto, and documents all response types including 404 and 403."
- **Guardrails exercised:** G6, G7, G9, G10, G11, G12, G14
- **Justification:** This is a targeted request to add a single endpoint to an existing controller, exercising the per-endpoint guardrails. It requires correct DTO naming (G6), HTTP verb attribute and route constraint for the resource ID (G7), `[ProducesResponseType]` for all status codes including 404/403 (G9), delegating to the handler without business logic (G10), extracting the user (G11), mapping the result via extension method (G12), and passing the DTO directly to the handler (G14).

### TP3 (Positive)
- **Prompt:** "Generate an API controller for the Invoices domain that injects IInvoiceGetHandler and IInvoiceGetByIdHandler via primary constructor. The GET list endpoint should be admin-only, and the GET by ID endpoint should be available to any authenticated user. Place it in the correct folder following the ports and adapters architecture."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G8, G9, G11
- **Justification:** This prompt focuses on controller structure and authorization patterns. It requires the full set of class-level attributes (G1), correct folder placement (G2), controller naming (G3), primary constructor injection (G4), handler interface naming (G5), differentiated authorization between admin-only and default-auth endpoints (G8), response type documentation (G9), and user context extraction for the user-scoped endpoint (G11).

### TP4 (Negative)
- **Prompt:** "Implement the OrderCreateHandler class that validates the order total is positive, checks inventory availability via the IInventoryPort, and persists the order using the IOrderRepository. It should throw a ValidationException if the total is zero or negative."
- **Expected skill:** `dotnet-dev-handler`
- **Justification:** Although this prompt is in the same domain (ASP.NET Core, ports and adapters architecture) and references handler naming conventions that overlap with the controller skill, it is explicitly asking for business logic implementation inside a handler class. The controller skill explicitly states that controllers must NOT contain business logic (G10) and delegates to handlers. Implementing a handler with validation rules, port interactions, and repository calls falls squarely under the `dotnet-dev-handler` skill.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | This agent skill provides guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-test-unit-integration` | This agent skill provides guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports. All examples are generic and adaptable to any domain. |
| `dotnet-test-integration` | This agent skill provides guidelines for implementing Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Integration tests verify that adapter implementations (e.g. repositories, external service clients) work correctly against real infrastructure such as databases (via Testcontainers) and external APIs (via WireMock). |
| `dotnet-test-utils-testdata-builders` | This agent skill provides comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. It defines clear instructions and code patterns for creating builder classes that use the builder pattern to construct, configure, and customize test data objects. |
| `dotnet-test-utils-testdata-factories` | This agent skill enables the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects. TestDataFactories use the factory pattern to provide centralized, user-friendly logic for configuring and generating test data objects. |
| `dotnet-test-utils-testdoubles-fakes` | This skill enables the AI agent to generate TestDoubles, specifically Fakes, to support automated tests in a .NET solution using the ports and adapters (hexagonal) architecture. Fakes are managed in the test fixture and implemented using NSubstitute. |
| `dotnet-test-utils-validation-methods` | This skill enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects. These methods provide user-friendly, reusable assertions for validating test results. |
| `skill-evals` | This agent skill provides guidelines for evaluating the quality of Copilot agent skills. It covers two evaluation dimensions — skill selection and guardrail compliance. |
