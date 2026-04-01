# Test Prompts: dotnet-test-utils-testdoubles-fakes

## Skill Under Test
- **Name:** `dotnet-test-utils-testdoubles-fakes`
- **Description:** This skill enables the AI agent to generate TestDoubles, specifically Fakes, to support automated tests (e.g. unit integration tests) in a .NET solution using the ports and adapters (hexagonal) architecture. Fakes are managed in the test fixture and are used in combination with the WebApplicationFactory to replace outgoing ports (interfaces) and provide a reusable, controllable test harness. They are implemented using NSubstitute to mock method behaviors and allow tests to alter or validate interactions.
- **Path:** `.github/skills/dotnet-test-utils-testdoubles-fakes/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Fake class must be named `Fake[PortName]` (e.g., `FakeProfileRepository`, `FakeGithubService`) | Naming |
| G2 | Class must expose a `Substitute` property typed as the port interface (e.g., `IProfileRepository`) | Structure |
| G3 | Repository Fakes must maintain an in-memory `List<T>` collection representing a simplified data store | Structure |
| G4 | Service Fakes typically do NOT maintain in-memory collections unless the service manages state | Structure |
| G5 | Constructor must initialize the substitute using `NSubstitute.Substitute.For<T>()` and call an `Initialise()` method | Structure |
| G6 | Required using directives: `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements |
| G7 | `Initialise()` must reset the in-memory collection (if applicable) to an empty collection using `[]` syntax | Structure |
| G8 | `Initialise()` must call `Substitute.ClearSubstitute()` to reset NSubstitute state | Required elements |
| G9 | `Initialise()` must set up default method behaviors using NSubstitute `.Returns()` or `.ReturnsForAnyArgs()` | Required elements |
| G10 | Mutating methods (Create, Update, Delete) must update the in-memory collection using `Arg.Any<T>()` and `x.Arg<T>()` pattern | Code style |
| G11 | Query methods (Get, Find, GetAll) must return data from the in-memory collection using LINQ methods (e.g., `SingleOrDefault`, `Where`) | Code style |
| G12 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern; for `Task<bool>` NSubstitute auto-wraps | Code style |
| G13 | `Expression<Func<T, bool>>` parameters must use `.Compile()` to execute against the in-memory collection | Code style |
| G14 | Repository Fakes must provide `Given([Entity] entity)` and `Get(Guid id)` helper methods for test setup and verification | Required elements |
| G15 | Service Fakes typically only need default behavior setup in `Initialise()` — no helper methods required | Structure |
| G16 | Fakes must integrate into test fixtures via WebApplicationFactory, registered through `ConfigureTestServices` replacing real implementations with the `Substitute` property | Architecture |
| G17 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style |
| G18 | Use `Arg.Any<T>()` in `Initialise()` for flexible defaults; use `Arg.Is<T>(predicate)` in tests for precise verification | Code style |
| G19 | Namespace must follow the pattern `[YourNamespace].Tests.Utils.TestDoubles.Fakes` | Naming |
| G20 | Fakes replace outgoing ports (interfaces) in a ports and adapters (hexagonal) architecture | Architecture |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a FakeOrderRepository for the IOrderRepository interface in our e-commerce .NET solution. The interface has these methods: Task<Order> Create(Order order), Task<Order?> Get(Guid id), Task<IEnumerable<Order>> GetAll(), Task<IEnumerable<Order>> Find(Expression<Func<Order, bool>> predicate), Task<Order> Update(Guid id, Action<Order> updateAction), and void Delete(Order order). The namespace is ECommerceApi."
- **Guardrails exercised:** G1, G2, G3, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G17, G19
- **Justification:** This is a direct, highly specific request to create a repository Fake with all method signatures listed. It should trigger the skill because it explicitly asks for a Fake class wrapping a repository interface, exercising the repository-pattern template including in-memory collection, CRUD behavior setup, expression compilation, and helper methods.

### TP2 (Positive)
- **Prompt:** "How would I set up a Fake for our INotificationService in a healthcare .NET project? The service has async methods SendEmailAsync(string recipient, string message) returning Task<bool> and ValidateRecipientAsync(string recipient) returning Task<bool>. We're using the ports and adapters architecture and NSubstitute for our test doubles."
- **Guardrails exercised:** G1, G2, G4, G5, G6, G8, G9, G12, G15, G17, G18, G19, G20
- **Justification:** This question-format prompt asks about building a Fake for a service (not a repository), exercising the service-pattern template. It explicitly mentions ports and adapters and NSubstitute, and the service manages no state, so it should produce a Fake without in-memory collections and with only default behavior setup.

### TP3 (Positive)
- **Prompt:** "I'm working on an HR management system using hexagonal architecture. We already have the IEmployeeRepository port and the AppFixture with WebApplicationFactory wired up. I need to add a fake for the employee repository so our unit integration tests can run against an in-memory substitute."
- **Guardrails exercised:** G1, G2, G3, G5, G6, G7, G8, G9, G10, G11, G14, G16, G19, G20
- **Justification:** This contextual, medium-detail prompt mentions an existing fixture and WebApplicationFactory, exercising the fixture-integration guardrails. It is intentionally vague about the interface methods, requiring the skill to infer standard repository operations. The hexagonal architecture framing and mention of "fake" and "in-memory substitute" clearly target this skill.

### TP4 (Negative)
- **Prompt:** "Write a TestDataBuilder for the Order entity in our e-commerce .NET project. The Order has properties: Guid Id, string CustomerName, DateTime OrderDate, decimal TotalAmount, and List<OrderLine> Lines. I need static presets for a ValidOrder and an EmptyOrder."
- **Expected skill:** `dotnet-test-utils-testdata-builders`
- **Justification:** This prompt is in the same .NET testing domain but asks for a TestDataBuilder (builder pattern for constructing test data objects), not a Fake/test double. TestDataBuilders are focused on constructing domain entities with preset configurations, while Fakes are focused on replacing interface implementations with NSubstitute. This should trigger the testdata-builders skill instead.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package, following ports and adapters architecture. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture with ApiFixture and WebApplicationFactory. |
| `dotnet-test-integration` | Guidelines for implementing Integration Tests for .NET APIs using ports and adapters architecture, verifying adapter implementations against real infrastructure via Testcontainers and WireMock. |
| `dotnet-test-utils-testdata-builders` | Guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions using the builder pattern. |
| `dotnet-test-utils-testdata-factories` | Guidelines for generating TestDataFactory utilities using the Bogus library to generate random, realistic test data for domain entities. |
| `dotnet-test-utils-validation-methods` | Guidelines for generating validation extension methods for automated tests providing reusable assertions for test result validation. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills covering skill selection and guardrail compliance. |
