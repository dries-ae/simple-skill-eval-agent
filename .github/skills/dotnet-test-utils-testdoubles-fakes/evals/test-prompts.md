# Test Prompts: dotnet-test-utils-testdoubles-fakes

## Skill Under Test
- **Name:** `dotnet-test-utils-testdoubles-fakes`
- **Description:** This skill enables the AI agent to generate TestDoubles, specifically Fakes, to support automated tests (e.g. unit integration tests) in a .NET solution using the ports and adapters (hexagonal) architecture. Fakes are managed in the test fixture and are used in combination with the WebApplicationFactory to replace outgoing ports (interfaces) and provide a reusable, controllable test harness. They are implemented using NSubstitute to mock method behaviors and allow tests to alter or validate interactions.
- **Path:** `.github/skills/dotnet-test-utils-testdoubles-fakes/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Class must be named `Fake[PortName]` (e.g., `FakeProfileRepository`, `FakeGithubService`) | Naming |
| G2 | Namespace must follow `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming |
| G3 | Class must expose a `Substitute` property typed as the port interface (e.g., `IProfileRepository`) | Structure |
| G4 | Repository fakes must maintain an in-memory `List<T>` collection property for tracking state | Structure |
| G5 | Service fakes must NOT have in-memory collections unless the service explicitly manages state | Structure |
| G6 | Constructor must initialize substitute via `NSubstitute.Substitute.For<T>()` and call `Initialise()` | Structure |
| G7 | Must include `using NSubstitute;` and `using NSubstitute.ClearExtensions;` directives | Required elements |
| G8 | Must have an `Initialise()` method that resets in-memory collection with `[]` syntax and calls `Substitute.ClearSubstitute()` | Required elements |
| G9 | `Initialise()` must set up default method behaviors using `.Returns()` or `.ReturnsForAnyArgs()` | Required elements |
| G10 | Repository fakes must provide a `Given([Entity])` helper method to pre-populate the in-memory collection | Required elements |
| G11 | Repository fakes must provide a `Get(Guid)` helper method to retrieve an entity by ID from the in-memory collection | Required elements |
| G12 | Mutating methods (Create, Update, Delete) must update the in-memory collection and return the modified entity | Code style |
| G13 | Use `Arg.Any<T>()` for flexible argument matching in default behavior setup within `Initialise()` | Code style |
| G14 | Use `x.Arg<T>()` to extract actual argument values within `.Returns()` callbacks | Code style |
| G15 | Query methods must return data from the in-memory collection using LINQ (`.SingleOrDefault()`, `.Where()`, etc.) | Code style |
| G16 | Async methods returning `Task<T>` must use `Task.FromResult(value)` pattern | Code style |
| G17 | Async methods returning `Task<bool>` can leverage NSubstitute auto-wrapping with `.Returns(_ => true/false)` | Code style |
| G18 | `Expression<Func<T, bool>>` parameters must use `.Compile()` to execute the expression against the in-memory collection | Code style |
| G19 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style |
| G20 | Fakes are specifically for outgoing ports (interfaces) in the ports and adapters architecture | Architecture |
| G21 | Integration with WebApplicationFactory: register `Substitute` in DI via `ConfigureTestServices`, using `RemoveAll` + `AddSingleton`/`AddTransient` | Architecture |
| G22 | Tests can override default behavior by accessing the `Substitute` property directly with `.Returns()`, `.Throws()`, etc. | Architecture |
| G23 | Must support NSubstitute verification patterns: `Received(n)`, `DidNotReceive()`, `Arg.Is<T>(predicate)` | Architecture |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a FakeOrderRepository for my IOrderRepository port. The interface has these async methods: Create(Order order) returning Task<Order>, Get(Guid id) returning Task<Order?>, GetAll() returning Task<IEnumerable<Order>>, Find(Expression<Func<Order, bool>> predicate) returning Task<IEnumerable<Order>>, Update(Guid id, Action<Order> updateAction) returning Task<Order>, and Delete(Order order) returning Task. The Order entity has an Id (Guid), CustomerName (string), TotalAmount (decimal), and Status (string). The namespace is ECommerce.Api."
- **Guardrails exercised:** G1, G2, G3, G4, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G18, G19
- **Justification:** This is a highly specific, imperative request to create a Fake for a repository port with detailed method signatures and entity properties. It directly exercises the repository pattern template including in-memory collection, CRUD method setups, Given/Get helpers, LINQ queries, Expression compilation, and async Task patterns.

### TP2 (Positive)
- **Prompt:** "How would I set up a fake for our INotificationService interface so I can use it in unit integration tests? The service has two methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateRecipientAsync(string email) which returns Task<bool>. We're using ports and adapters in our HealthCare.Api project and I need this to plug into our existing AppFactory that extends WebApplicationFactory."
- **Guardrails exercised:** G1, G2, G3, G5, G6, G7, G8, G9, G13, G17, G19, G20, G21, G22, G23
- **Justification:** This question-style prompt with medium detail asks about a service fake (no in-memory collection) and explicitly mentions integration with WebApplicationFactory. It exercises the service pattern guardrails, async Task<bool> auto-wrapping, DI registration, and the absence of in-memory collections for service fakes.

### TP3 (Positive)
- **Prompt:** "I'm working on an HR management system (HrPlatform.Api) and I already have FakeEmployeeRepository and FakePayrollService set up in our test doubles. Now I need to add a fake for ILeaveRequestRepository — it follows the standard repository pattern with the usual CRUD operations. Can you generate it?"
- **Guardrails exercised:** G1, G2, G3, G4, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G19, G20
- **Justification:** This brief, contextual prompt mentions existing fakes in the project and asks to add a new repository fake with minimal detail, relying on the skill to infer the standard repository pattern. It exercises the repository template guardrails including naming, structure, in-memory collection, Given/Get helpers, and default CRUD behavior setup while being intentionally vague about specific method signatures.

### TP4 (Negative)
- **Prompt:** "I need a builder class for constructing Order test data objects in my .NET test project. It should use the builder pattern with fluent methods like WithCustomerName, WithTotalAmount, and WithStatus so I can easily create Order instances in my tests with sensible defaults."
- **Expected skill:** `dotnet-test-utils-testdata-builders`
- **Justification:** While this prompt is in the same testing domain and mentions test data construction, it explicitly asks for a builder class using the builder pattern with fluent API methods — not a Fake/test double for an outgoing port. This should trigger the TestDataBuilder skill, which covers builder classes with With-methods and preset defaults, rather than the Fakes skill which covers NSubstitute-based test doubles for interfaces.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. |
| `dotnet-test-utils-testdata-builders` | Guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. |
| `dotnet-test-utils-testdata-factories` | Guidelines for generating TestDataFactory utilities to support TestDataBuilders in .NET projects. |
| `dotnet-test-utils-validation-methods` | Guidelines to generate validation extension methods for automated tests in .NET projects. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills. |
| `agent-customization` | Create, update, review, fix, or debug VS Code agent customization files. |
