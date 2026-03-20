# Test Prompts: dotnet-test-unit-integration

## Skill Under Test
- **Name:** `dotnet-test-unit-integration`
- **Description:** This agent skill provides guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports. All examples are generic and adaptable to any domain.
- **Path:** `.github/skills/dotnet-test-unit-integration/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Test files must be placed in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Structure |
| G2 | Test class name must follow the pattern `{Entity}_{HttpAction}` (e.g., `Order_Create`, `Order_GetById`) | Naming |
| G3 | Test method name must follow the pattern `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` | Naming |
| G4 | Every test class must have the `[Collection(ApiCollectionFixture.Identifier)]` attribute | Structure |
| G5 | Constructor must inject `ApiFixture` and `ITestOutputHelper`, initialize a `RequestHelper`, and call `.Initialise()` on all Fakes | Structure |
| G6 | Tests must follow the Arrange-Act-Assert pattern | Structure |
| G7 | HTTP requests must always be made through `RequestHelper` methods (`GetAsync`, `PostAsync`, etc.) with the expected `HttpStatusCode` | Required Element |
| G8 | Test data must be created using TestDataBuilders with the `.Random.With().Build()` pattern | Required Element |
| G9 | Assertions must use validation extension methods (`ValidateContent()`, `ValidateBadRequest()`, etc.) — never raw FluentAssertions (except `.BeEquivalentTo()`) | Required Element / Prohibited Pattern |
| G10 | Fake interactions must be verified using NSubstitute's `Received()` / `DidNotReceive()` on `Fake.Substitute` | Required Element |
| G11 | Pre-populate shared test data using `Fake.Given()` and store as class fields; use `Fake.Get()` to retrieve entities from in-memory store | Required Element |
| G12 | Tests must be ordered: happy path first, then alternative scenarios, then error cases | Ordering |
| G13 | Each endpoint must include security tests: `WithoutAuthentication_ReturnsUnauthorized`, `ForDifferentUser_ReturnsForbidden`, role-based access | Required Element |
| G14 | Each endpoint must include validation tests (`WithoutRequiredProperties_ReturnsBadRequest`, `WithInvalidData_ReturnsBadRequest`) and error handling tests (`RepositoryError_ReturnsInternalServerError`) | Required Element |
| G15 | Required using statements must be present: `System.Net`, `FluentAssertions`, `Microsoft.AspNetCore.Mvc`, `NSubstitute`, `NSubstitute.ExceptionExtensions`, `NSubstitute.ReturnsExtensions`, `Xunit.Abstractions`, plus project-specific namespaces | Required Element |
| G16 | If a TestDataBuilder, Fake, or Validation extension is missing, generate it first using the appropriate companion skill | Dependency |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Write unit integration tests for the POST /api/orders/ endpoint that creates a new order. The handler uses IOrderRepository and IPaymentService. Include tests for successful creation, missing required fields, unauthorized access, and repository errors."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G12, G13, G14, G15
- **Justification:** This is a direct request to implement unit integration tests for a create (POST) endpoint. It names specific ports (IOrderRepository, IPaymentService) and explicitly asks for happy path, validation, auth, and error scenarios — covering the full test structure, naming conventions, constructor setup, AAA pattern, RequestHelper usage, assertion rules, and security/error coverage guardrails.

### TP2 (Positive)
- **Prompt:** "Generate the unit integration test class for GET /api/products/{id}. The endpoint requires authentication and uses FakeProductRepository. Make sure to test not found, forbidden for different users, and internal server error scenarios."
- **Guardrails exercised:** G2, G3, G4, G5, G6, G7, G10, G11, G12, G13, G14
- **Justification:** This prompt targets a GET-by-ID endpoint, exercising the given-data pattern (G11) with `Fake.Given()` stored as a class field, the Fake interaction verification pattern (G10), and the full set of error/auth scenarios (G13, G14). It also tests class naming for a Get action (G2) and ordering of tests (G12).

### TP3 (Positive)
- **Prompt:** "I need unit integration tests for the PATCH /api/invoices/{id} endpoint. The InvoicePatchDto has optional fields. Use InvoicePatchDtoBuilder for the request body and validate the response with ValidateContent. Also verify that the FakeInvoiceRepository received the update call."
- **Guardrails exercised:** G1, G3, G6, G7, G8, G9, G10, G15, G16
- **Justification:** This prompt specifically names TestDataBuilders (G8), validation extension methods (G9), and Fake interaction verification (G10) — the three core test utility guardrails. Mentioning a PATCH action tests method naming for update scenarios (G3). The reference to optional fields exercises edge-case coverage. If `InvoicePatchDtoBuilder` doesn't exist, G16 requires generating it first.

### TP4 (Negative)
- **Prompt:** "Create a FakeInvoiceRepository class for the IInvoiceRepository port. It should use NSubstitute, have an Initialise method to reset state, a Given method to seed data, and a Get method to retrieve entities from the in-memory collection."
- **Expected skill:** `dotnet-test-utils-testdoubles-fakes`
- **Justification:** Although this prompt mentions Fakes which are used heavily in unit integration tests, the request is specifically about creating the Fake test double class itself — not about writing test methods. This falls squarely within the `dotnet-test-utils-testdoubles-fakes` skill, which handles generating Fake implementations of outgoing ports, not the `dotnet-test-unit-integration` skill which consumes those Fakes in test classes.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .NET AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .NET AspNetCore using the Microsoft.AspNetCore.Mvc package, following the ports and adapters architecture pattern. |
| `dotnet-test-integration` | Guidelines for implementing Integration Tests for .NET APIs using the ports and adapters architecture. Tests verify adapter implementations against real infrastructure such as databases (via Testcontainers) and external APIs (via WireMock). |
| `dotnet-test-utils-testdata-builders` | Guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions, using the builder pattern to construct and customize test data objects. |
| `dotnet-test-utils-testdata-factories` | Automated generation of TestDataFactory utilities using the Bogus library to generate random, realistic data for domain entities. |
| `dotnet-test-utils-testdoubles-fakes` | Generate TestDoubles (Fakes) to support automated tests in a .NET solution using the ports and adapters architecture, implemented using NSubstitute. |
| `dotnet-test-utils-validation-methods` | Generate, use, and maintain validation extension methods for automated tests in .NET projects for reusable assertions. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills, covering skill selection and guardrail compliance evaluation dimensions. |
