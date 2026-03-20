# Test Prompts: dotnet-test-utils-testdata-builders

## Skill Under Test
- **Name:** `dotnet-test-utils-testdata-builders`
- **Description:** This agent skill provides comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. It defines clear instructions and code patterns for creating builder classes that use the builder pattern to construct, configure, and customize test data objects in a centralized, reusable, and user-friendly way. The skill covers naming conventions, static presets, the generic TestDataBuilder<T> base class, DTO builder patterns, and best practices for consistency and discoverability, supporting efficient and maintainable automated test development.
- **Path:** `.github/skills/dotnet-test-utils-testdata-builders/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Domain entity builders must be named `<DomainObject>Builder` (e.g., `ProfileBuilder`, `TodoItemBuilder`) | Naming |
| G2 | DTO builders must be named `<DomainObject><DtoType>Builder` (e.g., `ProfileCreateDtoBuilder`, `GroupActivityDetailsDtoBuilder`) | Naming |
| G3 | All builder classes must be `static` classes containing only static properties and methods | Structure |
| G4 | Builders must reside in the `TestData/Builders` folder within the Test Utils project | Structure |
| G5 | Namespace must follow `{ProjectName}.Tests.Utils.TestData.Builders` convention | Structure |
| G6 | Every builder must provide at minimum `Default` and `Random` static properties returning `TestDataBuilder<T>` | Required Elements |
| G7 | Every domain entity builder must include a `From()` method that accepts the entity and returns `TestDataBuilder<T>` | Required Elements |
| G8 | Preset properties (`Default`, `Random`, etc.) must delegate to the corresponding `TestDataFactory` class for base instances | Dependency |
| G9 | All builders must use the shared generic `TestDataBuilder<T>` base class — no custom builder logic per type | Architecture |
| G10 | `TestDataBuilder<T>` must use JSON serialization (Newtonsoft.Json) to create a deep copy in its constructor to ensure immutability | Code Pattern |
| G11 | `TestDataBuilder<T>` must expose a `With(Action<T>)` method that returns `this` for fluent method chaining | Code Pattern |
| G12 | DTO builders' `From()` method must accept a domain entity (not a DTO) and manually map properties to construct the DTO | Code Pattern |
| G13 | When a required TestDataFactory class or method does not exist, it must be generated using the `dotnet-test-utils-testdata-factories` skill | Dependency |
| G14 | Complex DTO builders may accept additional parameters (e.g., `params` related entities) in their `From()` method for aggregation | Structure |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a TestDataBuilder for the `Invoice` domain entity in our .NET test utils project. The entity has properties like Id, Amount, Currency, and IssuedDate. We already have an InvoiceFactory with Default and Random presets."
- **Guardrails exercised:** G1, G3, G4, G5, G6, G7, G8, G9
- **Justification:** This is a direct request to create a domain entity builder. It should produce a static `InvoiceBuilder` class in the `TestData/Builders` folder, with `Default` and `Random` presets delegating to `InvoiceFactory`, a `From(Invoice)` method, and using the generic `TestDataBuilder<Invoice>` class. Exercises the core naming, structure, preset, and factory delegation guardrails.

### TP2 (Positive)
- **Prompt:** "I need a builder for `OrderCreateDto` that maps from our `Order` domain entity. The DTO has CustomerId, ProductIds, and TotalPrice. Also create the generic TestDataBuilder<T> base class if it doesn't exist yet."
- **Guardrails exercised:** G2, G3, G5, G9, G10, G11, G12
- **Justification:** This requests a DTO builder, exercising the DTO naming convention (G2), the `From()` method accepting a domain entity and mapping properties (G12), and also explicitly asks for the generic `TestDataBuilder<T>` base class — exercising the deep copy via JSON serialization (G10) and fluent `With()` method (G11) guardrails.

### TP3 (Positive)
- **Prompt:** "Generate a TestDataBuilder for the `ProjectSummaryDto` that aggregates data from a `Project` entity and its associated `Task[]` items. There is no ProjectFactory yet so please create that too."
- **Guardrails exercised:** G2, G6, G8, G13, G14
- **Justification:** This exercises the complex DTO builder pattern with multiple source parameters (G14), the requirement to auto-generate a missing TestDataFactory using the factories skill (G13), and the factory delegation rule (G8). The DTO naming convention (G2) and preset requirements (G6) also apply.

### TP4 (Negative)
- **Prompt:** "Create a TestDataFactory for the `Customer` domain entity using Bogus to generate random realistic data for Name, Email, and PhoneNumber properties."
- **Expected skill:** `dotnet-test-utils-testdata-factories`
- **Justification:** This prompt asks for a TestDataFactory, not a TestDataBuilder. Factories use the Bogus library to generate random data and follow a different pattern (factory methods, `Faker<T>` rules). While both skills are in the test data domain and builders depend on factories, the request is specifically about generating factory logic, which is the responsibility of the `dotnet-test-utils-testdata-factories` skill.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .NET AspNetCore using ports and adapters architecture. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .NET AspNetCore using Microsoft.AspNetCore.Mvc following ports and adapters architecture. |
| `dotnet-test-integration` | Guidelines for implementing Integration Tests for .NET APIs using ports and adapters architecture, verifying adapter implementations against real infrastructure via Testcontainers and WireMock. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using ports and adapters architecture, leveraging ApiFixture with WebApplicationFactory and Fake implementations. |
| `dotnet-test-utils-testdata-factories` | Guidelines for implementing TestDataFactory utilities using the Bogus library to generate random, realistic test data for domain entities. |
| `dotnet-test-utils-testdoubles-fakes` | Guidelines for generating Fakes (test doubles) using NSubstitute to replace outgoing ports in automated tests. |
| `dotnet-test-utils-validation-methods` | Guidelines for generating reusable validation extension methods for assertions in automated .NET tests. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills covering skill selection and guardrail compliance. |
