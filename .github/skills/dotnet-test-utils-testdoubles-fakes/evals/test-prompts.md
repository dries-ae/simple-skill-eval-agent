# Test Prompts: dotnet-test-utils-testdoubles-fakes

## Skill Under Test
- **Name:** `dotnet-test-utils-testdoubles-fakes`
- **Description:** This skill enables the AI agent to generate TestDoubles, specifically Fakes, to support automated tests (e.g. unit integration tests) in a .NET solution using the ports and adapters (hexagonal) architecture. Fakes are managed in the test fixture and are used in combination with the WebApplicationFactory to replace outgoing ports (interfaces) and provide a reusable, controllable test harness. They are implemented using NSubstitute to mock method behaviors and allow tests to alter or validate interactions.
- **Path:** `.github/skills/dotnet-test-utils-testdoubles-fakes/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Fake class must be named `Fake[PortName]` (e.g., `FakeProfileRepository`, `FakeGithubService`) | Naming |
| G2 | Namespace must follow pattern `[YourNamespace].Tests.Utils.TestDoubles.Fakes` | Naming |
| G3 | Class must expose a `Substitute` property of the port interface type | Structure |
| G4 | Repositories must maintain an in-memory `List<T>` collection; services typically must NOT have one | Structure |
| G5 | Constructor must initialize `Substitute` via `NSubstitute.Substitute.For<T>()` and call `Initialise()` | Structure |
| G6 | `Initialise()` must reset the in-memory collection to `[]` (if applicable) and call `Substitute.ClearSubstitute()` | Structure |
| G7 | Required using directives: `NSubstitute` and `NSubstitute.ClearExtensions` | Required Elements |
| G8 | `Initialise()` must set up default method behaviors using `.Returns()` or `.ReturnsForAnyArgs()` | Required Elements |
| G9 | Mutating methods (Create, Update, Delete) must update the in-memory collection accordingly | Behavior |
| G10 | Query methods (Get, Find, GetAll) must return data from the in-memory collection | Behavior |
| G11 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern | Behavior |
| G12 | Async methods returning `Task<bool>` can use `.Returns(_ => true/false)` (NSubstitute auto-wraps) | Behavior |
| G13 | `Expression<Func<T, bool>>` parameters must use `.Compile()` to execute against the in-memory collection | Behavior |
| G14 | Repository Fakes must provide a `Given([Entity] entity)` helper to pre-populate the in-memory collection | Test Harness |
| G15 | Repository Fakes must provide a `Get(Guid id)` helper to retrieve an entity from the in-memory collection | Test Harness |
| G16 | Fakes are integrated into `WebApplicationFactory` by replacing services via `ConfigureTestServices` | Integration |
| G17 | Tests must call `Initialise()` to reset fakes between tests | Integration |
| G18 | Use `Arg.Any<T>()` in `Initialise()` for flexible default behavior | Code Style |
| G19 | Prefer `Returns(_ => value)` over `Returns(value)` for clearer lambda syntax | Code Style |
| G20 | Use `x.Arg<T>()` to extract actual argument values within `.Returns()` callbacks | Code Style |
| G21 | Fakes wrap NSubstitute substitutes for outgoing ports (interfaces) in the ports and adapters architecture | Architecture |
| G22 | Two distinct patterns: Repository pattern (with in-memory collection) vs Service pattern (without in-memory collection) | Architecture |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a Fake for the IOrderRepository interface. It has these methods: Create(Order order), Get(Guid id), GetAll(), Find(Expression<Func<Order, bool>> predicate), Update(Guid id, Action<Order> updateAction), and Delete(Order order). All methods are async and return Task<T>."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G13, G14, G15, G18, G19, G20
- **Justification:** This prompt directly asks for a repository-pattern Fake, exercising the full repository template including class naming, in-memory collection, Initialise method with ClearSubstitute, all CRUD behavior setups, Expression compilation, Given/Get helpers, and NSubstitute code style conventions.

### TP2 (Positive)
- **Prompt:** "I need a Fake for my IEmailNotificationService port. It has two async methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateEmailAsync(string email) which returns Task<bool>. Generate the Fake class for use in my unit integration tests."
- **Guardrails exercised:** G1, G2, G3, G5, G6, G7, G8, G11, G12, G17, G19, G21, G22
- **Justification:** This prompt requests a service-pattern Fake (no in-memory collection), exercising the distinct service template, async Task<bool> auto-wrapping behavior, ClearSubstitute reset, and the architectural distinction between service and repository fakes.

### TP3 (Positive)
- **Prompt:** "Add a FakePaymentGateway to the existing AppFactory (WebApplicationFactory) test fixture. The IPaymentGateway interface has ProcessPaymentAsync(PaymentRequest request) returning Task<PaymentResult> and RefundAsync(Guid transactionId) returning Task<bool>. Show me the Fake class and how to register it in the fixture."
- **Guardrails exercised:** G1, G3, G5, G6, G7, G8, G11, G12, G16, G17, G21, G22
- **Justification:** This prompt exercises the integration with WebApplicationFactory via ConfigureTestServices, the service-pattern Fake with mixed async return types (Task<T> and Task<bool>), and the fixture registration pattern including Initialise reset between tests.

### TP4 (Negative)
- **Prompt:** "Create a TestDataBuilder for the Order entity in my .NET test project. The Order has properties Id (Guid), CustomerName (string), TotalAmount (decimal), Status (OrderStatus enum), and CreatedAt (DateTime). I need a builder with preset methods like ValidOrder and CancelledOrder."
- **Expected skill:** `dotnet-test-utils-testdata-builders`
- **Justification:** Although this prompt is in the same testing domain and .NET hexagonal architecture context, it asks for a TestDataBuilder (builder pattern for constructing test data objects), not a Fake/test double. The TestDataBuilder skill handles builder classes with presets and fluent configuration, which is fundamentally different from creating NSubstitute-backed Fakes for outgoing port interfaces.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package. Guidelines follow the ports and adapters architecture pattern. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports. |
| `dotnet-test-integration` | Guidelines for implementing Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Integration tests verify that adapter implementations work correctly against real infrastructure such as databases (via Testcontainers) and external APIs (via WireMock). |
| `dotnet-test-utils-testdata-builders` | Guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. Covers naming conventions, static presets, the generic TestDataBuilder base class, DTO builder patterns, and best practices. |
| `dotnet-test-utils-testdata-factories` | Automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects using the Bogus library to generate random, realistic data for domain entities. |
| `dotnet-test-utils-validation-methods` | Guidelines for generating validation extension methods for automated tests in .NET projects, providing reusable assertions for validating test results. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills, covering skill selection and guardrail compliance evaluation dimensions. |
