# Test Prompts: dotnet-test-unit-integration

## Skill Under Test
- **Name:** `dotnet-test-unit-integration`
- **Description:** This agent skill provides guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports. All examples are generic and adaptable to any domain.
- **Path:** `.github/skills/dotnet-test-unit-integration/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Test files must be placed in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Naming |
| G2 | Test class names must follow `{Entity}_{HttpAction}` pattern (e.g., `Order_Create`, `Order_GetById`) | Naming |
| G3 | Test method names must follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` pattern | Naming |
| G4 | Test classes must have `[Collection(ApiCollectionFixture.Identifier)]` attribute | Required elements |
| G5 | Constructor must accept `ApiFixture fixture` and `ITestOutputHelper output` and store them as private readonly fields | Structure |
| G6 | Constructor must call `.Initialise()` on all Fakes to reset state between tests | Ordering |
| G7 | Constructor must initialize `RequestHelper` with `_output`, `_fixture.HttpClient`, and the base endpoint URL | Structure |
| G8 | All tests must follow the Arrange-Act-Assert pattern with explicit comments | Structure |
| G9 | All HTTP requests must be made through `RequestHelper` methods (`GetAsync`, `PostAsync`, `PatchAsync`, `PutAsync`, `DeleteAsync`) | Required elements |
| G10 | Every HTTP request must specify the expected `HttpStatusCode` | Required elements |
| G11 | Test data must be created using `TestDataBuilders` with `.Random` and `.With()` for overrides — never inline | Required elements |
| G12 | Assertions must use validation extension methods (`ValidateContent()`, `ValidateBadRequest()`, `ValidateNotFound()`, etc.) — never raw FluentAssertions except `.BeEquivalentTo()` | Prohibited patterns |
| G13 | Pre-populate test data using `Fake.Given()` and store as class-level fields when shared across tests | Required elements |
| G14 | Verify both response content AND repository/service interactions using NSubstitute `Received()` / `DidNotReceive()` | Required elements |
| G15 | Tests must be ordered: happy path first, then alternative paths, then error cases | Ordering |
| G16 | Must include authentication/authorization test scenarios: Unauthorized (no token), Forbidden (insufficient role/different user) | Required elements |
| G17 | Must include validation test scenarios: missing required fields, invalid data, invalid format | Required elements |
| G18 | Must include error handling test scenarios: repository errors, external service errors returning InternalServerError | Required elements |
| G19 | Must include edge case test scenarios: unknown ID returns NotFound, invalid ID format, empty collections | Required elements |
| G20 | Required using statements must include `System.Net`, `FluentAssertions`, `Microsoft.AspNetCore.Mvc`, `NSubstitute`, `NSubstitute.ExceptionExtensions`, `NSubstitute.ReturnsExtensions`, `Xunit.Abstractions`, and project-specific namespaces | Required elements |
| G21 | Use NSubstitute patterns: `.Substitute` property for mocking, `Arg.Is<T>()` / `Arg.Any<T>()` for argument matching, `.Returns()` / `.Throws()` for behavior setup | Code style |
| G22 | Test methods must be `async Task` with `[Fact]` attribute | Code style |
| G23 | Use `RequestHelper.AuthorizeHttpClient()` and `RemoveAuthorization()` to control auth state per test | Required elements |
| G24 | If required TestDataBuilders, Fakes, or Validation extensions are missing, generate them first using the appropriate companion skills | Required elements |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "I'm building a healthcare API with a Patient entity that has properties like FirstName (string), LastName (string), DateOfBirth (DateTime), Email (string), and InsuranceNumber (string). The Patient resource lives at /api/patients/ and supports POST to create a new patient. The endpoint requires Admin role authorization and calls an external validation service to verify the insurance number. Set up the full unit integration test class covering the create operation, including all edge cases and security checks."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G14, G15, G16, G17, G18, G20, G21, G22, G23, G24
- **Justification:** This is an explicit request to create a unit integration test class for a POST/Create endpoint with specific domain details, auth requirements, and external service dependency. It directly falls within the skill's scope and should exercise naming conventions, constructor setup, AAA pattern, comprehensive test scenarios, and interaction verification.

### TP2 (Positive)
- **Prompt:** "How would I write unit integration tests for retrieving a single Appointment by ID and for listing all Appointments in our scheduling module? The GET endpoints are at /api/appointments/{id} and /api/appointments/. Both require the user to be authenticated but the GetAll endpoint is admin-only. We already have AppointmentBuilder, FakeAppointmentRepository, and the validation extensions in place."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G12, G13, G14, G15, G16, G19, G20, G22, G23
- **Justification:** This question-style prompt asks for GET by ID and GET all test classes, covering both single-resource and collection retrieval patterns. It references existing test utils and asks about auth differentiation (user vs admin), which exercises the authorization testing guardrails, edge cases like NotFound and empty collections, and the pattern for pre-populating given data.

### TP3 (Positive)
- **Prompt:** "Add unit integration tests for the Invoice PATCH endpoint."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G20, G21, G22, G23, G24
- **Justification:** This intentionally brief prompt gives only the entity name and HTTP action. The skill must infer the full test structure — file location, class name, method names, constructor setup, comprehensive test scenarios (happy path, validation, auth, errors), and generate or reference any missing test utilities. The vagueness forces the skill to apply all conventions by default.

### TP4 (Negative)
- **Prompt:** "Create a FakeInvoiceRepository class for the Invoice entity. The repository interface IInvoiceRepository has methods GetById, GetAll, Create, Update, and Delete. The Fake should use NSubstitute and support Given/Get/Initialise methods."
- **Expected skill:** `dotnet-test-utils-testdoubles-fakes`
- **Justification:** Although this prompt involves the same testing ecosystem and mentions NSubstitute and Fakes (which are referenced in the unit integration test skill), it is specifically asking for the creation of a test double — a Fake implementation of an outgoing port. This falls under the `dotnet-test-utils-testdoubles-fakes` skill, not the unit integration test skill which consumes Fakes but does not define how to build them.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | This agent skill provides guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | This agent skill provides guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package. Guidelines in this skill follow the ports and adapters architecture pattern. |
| `dotnet-test-utils-testdata-builders` | This agent skill provides comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. |
| `dotnet-test-utils-testdata-factories` | This agent skill enables the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects. |
| `dotnet-test-utils-testdoubles-fakes` | This skill enables the AI agent to generate TestDoubles, specifically Fakes, to support automated tests in a .NET solution using the ports and adapters architecture. |
| `dotnet-test-utils-validation-methods` | This skill enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects. |
| `skill-evals` | This agent skill provides guidelines for evaluating the quality of Copilot agent skills. |
| `agent-customization` | Create, update, review, fix, or debug VS Code agent customization files. |
