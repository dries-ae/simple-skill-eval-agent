# Test Prompts: dotnet-test-unit-integration

## Skill Under Test
- **Name:** `dotnet-test-unit-integration`
- **Description:** This agent skill provides guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports. All examples are generic and adaptable to any domain.
- **Path:** `.github/skills/dotnet-test-unit-integration/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Test files must be placed in `{ProjectName}.Tests.Unit.Integration/{EntityPlural}/{Entity}_{HttpAction}.cs` | Structure |
| G2 | Test class name must follow the pattern `{Entity}_{HttpAction}` (e.g., `Order_Create`, `Invoice_GetById`) | Naming |
| G3 | Every test class must have the `[Collection(ApiCollectionFixture.Identifier)]` attribute | Required elements |
| G4 | Test method names must follow `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` pattern | Naming |
| G5 | Constructor must inject `ApiFixture` and `ITestOutputHelper`, and initialize Fakes, RequestHelper, and optionally authorize | Structure |
| G6 | All Fakes must have `.Initialise()` called in the constructor to reset state between tests | Ordering |
| G7 | Pre-populate shared test data using `Fake.Given()` and store as class-level fields | Structure |
| G8 | All HTTP requests must go through `RequestHelper` with an expected `HttpStatusCode` and generic `<T>` for typed responses | Required elements |
| G9 | Tests must follow the Arrange-Act-Assert pattern | Structure |
| G10 | Always use validation extension methods (`ValidateContent()`, `ValidateBadRequest()`, `ValidateNotFound()`, etc.) — never write inline assertions | Required elements |
| G11 | Never use FluentAssertions directly in test methods except for `.BeEquivalentTo()` | Prohibited patterns |
| G12 | Verify Fake interactions using NSubstitute `.Received()` / `.DidNotReceive()` after Act | Required elements |
| G13 | Use TestDataBuilders with `.Random.With(...).Build()` pattern for constructing test data | Required elements |
| G14 | Include the required set of using statements (`System.Net`, `FluentAssertions`, `NSubstitute`, etc.) | Required elements |
| G15 | Cover all six scenario categories per endpoint: happy path, not found, bad request, unauthorized, forbidden, internal server error | Required elements |
| G16 | Include authentication/authorization tests: without auth returns 401, wrong role returns 403, different user returns 403 | Required elements |
| G17 | Order tests: happy path first, then alternative paths, then error cases | Ordering |
| G18 | If required TestDataBuilders, Fakes, or Validation extensions are missing, generate them first using the referenced skills | Ordering |
| G19 | Namespace must follow `{Project}.Tests.Unit.Integration.{EntityPlural}` | Naming |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create the unit integration tests for the POST /api/appointments/ endpoint. The Appointment entity has properties Id (Guid), PatientId (Guid), DoctorId (Guid), ScheduledAt (DateTime), Duration (TimeSpan), and Notes (string, optional). The endpoint requires the User role. The handler calls IAppointmentRepository.Create and ISchedulingService.CheckAvailability before persisting. The project is called ClinicApi."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G8, G9, G10, G12, G13, G14, G15, G16, G17, G19
- **Justification:** This is a detailed, specific request to write unit integration tests for a Create (POST) endpoint, directly matching the skill's primary purpose. It names the entity, lists properties with types, specifies the role, and identifies the Fakes involved — exercising file organization, class/method naming, constructor setup, Fake initialization, RequestHelper usage, AAA pattern, validation extensions, interaction verification, builder usage, using statements, full coverage scenarios, auth tests, ordering, and namespace conventions.

### TP2 (Positive)
- **Prompt:** "I already have the FakeProductRepository and ProductBuilder in my ECommerceApi project. How would I write the full test class for GET /api/products/{id}? The endpoint is accessible to both Admin and Customer roles, and it should return a 404 when the product doesn't exist and a 403 when a Customer tries to access another tenant's product."
- **Guardrails exercised:** G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G15, G16, G17
- **Justification:** This prompt frames a question with existing context (Fakes and builders already present), focuses on a GET-by-ID endpoint with role-based access and multi-tenancy. It exercises class naming, collection attribute, method naming, constructor with given data, Fake init, pre-populated data via Given(), RequestHelper, AAA, validation extensions, the prohibition on direct FluentAssertions, interaction verification, full coverage, auth/forbidden tests, and test ordering.

### TP3 (Positive)
- **Prompt:** "Scaffold unit integration tests for deleting an employee in our HrPlatform solution."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G13, G14, G15, G16, G18, G19
- **Justification:** This is an intentionally brief prompt that provides only the entity name, HTTP action, and project context. The skill must infer the full test structure. It exercises file placement, class/method naming, collection attribute, constructor pattern, Fake initialization, given data setup, RequestHelper, AAA, builder usage, using statements, all six coverage scenarios, auth tests, generating missing utils, and namespace. The vagueness tests whether the skill can apply its guardrails without detailed input.

### TP4 (Negative)
- **Prompt:** "Write integration tests for the PostgreSQL AppointmentRepository adapter in the ClinicApi project using Testcontainers. The repository implements IAppointmentRepository and I need to verify that Create, GetById, and Delete work correctly against a real database."
- **Expected skill:** `dotnet-test-integration`
- **Justification:** This prompt is about testing an infrastructure adapter (repository) against a real database using Testcontainers, which falls under the `dotnet-test-integration` skill (integration tests against real infrastructure). It should NOT trigger `dotnet-test-unit-integration`, which tests API endpoints in-memory using Fakes and WebApplicationFactory, not real infrastructure.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package following the ports and adapters architecture pattern. |
| `dotnet-test-integration` | Guidelines for implementing Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture, verifying adapter implementations against real infrastructure such as databases (via Testcontainers) and external APIs (via WireMock). |
| `dotnet-test-utils-testdata-builders` | Comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions using the builder pattern. |
| `dotnet-test-utils-testdata-factories` | Automated generation of TestDataFactory utilities using the Bogus library to generate random, realistic data for domain entities. |
| `dotnet-test-utils-testdoubles-fakes` | Generation of TestDoubles (Fakes) to support automated tests in a .NET solution using the ports and adapters architecture, implemented using NSubstitute. |
| `dotnet-test-utils-validation-methods` | Generation and maintenance of validation extension methods for automated tests in .NET projects, providing reusable assertions for test results. |
