# Test Prompts: dotnet-test-utils-validation-methods

## Skill Under Test
- **Name:** `dotnet-test-utils-validation-methods`
- **Description:** This skill enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects. These methods provide user-friendly, reusable assertions for validating test results, improving test readability, maintainability, and consistency. The skill covers the concept, implementation guidance, and examples for various validation extension types, supporting best practices in test automation.
- **Path:** `.github/skills/dotnet-test-utils-validation-methods/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Class name must follow the `{Type}Validation` pattern (e.g., `OrderValidation`, `ProblemDetailsValidation`) | Naming |
| G2 | Class must be declared as `public static class` | Structure |
| G3 | Methods must be `public static` extension methods (first parameter uses `this` keyword) | Structure |
| G4 | Every validation method must return `bool` and always return `true` | Structure |
| G5 | Namespace must follow `{ProjectName}.Tests.Utils.Validation` | Naming |
| G6 | File must be placed in the `Tests.Utils/Validation/` folder | Structure |
| G7 | Use FluentAssertions for all assertion logic | Required elements |
| G8 | Use method overloading (same method name, different parameter types) to support different validation scenarios | Code style |
| G9 | Method names must be intent-based: `ValidateContent` for entity/DTO content, `Validate{ErrorType}` for error responses, `ValidateExpression` for LINQ expressions, `ValidateContains` for collection/dictionary membership | Naming |
| G10 | Use `BeEquivalentTo` for structural comparison when source and target structures match | Code style |
| G11 | Validate generated properties explicitly: Id with `NotBeEmpty()`, timestamps with `BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5))` | Required elements |
| G12 | Implement method chaining by calling one validation method from another for overloads with optional parameters | Code style |
| G13 | Create one validation class per entity or DTO type | Architecture |
| G14 | Use `BeEquivalentTo` for exact collection matches and `Contain` for partial/subset collection matches | Code style |
| G15 | Use LINQ `Select()` projections when validating specific properties from a collection of related entities | Code style |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a validation extension class for the `Order` entity in my e-commerce project `ShopApi`. I need `ValidateContent` overloads that compare an Order against another Order, an OrderCreateDto (the entity has generated Id and CreationDate properties not present on the DTO, plus Title, TotalAmount, and CustomerId), and an OrderPatchDto. Place it in the test utils and use FluentAssertions."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G13
- **Justification:** This is a direct, specific request to create a validation extension class for a domain entity with multiple DTO overloads and generated property validation — the core use case of this skill.

### TP2 (Positive)
- **Prompt:** "How would I set up validation methods for ProblemDetails error responses in my HealthCareApi test project? I want methods to validate BadRequest, NotFound, and Forbidden responses, and some of those should accept an optional instance path parameter alongside the detail message."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G12
- **Justification:** This question-style prompt targets the ProblemDetails validation pattern specifically, exercising error-type method naming, method overloading with optional parameters, and the method-chaining pattern for delegation between overloads.

### TP3 (Positive)
- **Prompt:** "I'm working on an HR management system called StaffApi and I already have TestDataBuilders and Fakes wired up. Now I need validation extensions for the `Employee` entity and a `DepartmentDetailsDto` that aggregates department info along with a collection of related employee IDs and profile IDs drawn from associated Employee objects."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G9, G13, G14, G15
- **Justification:** This contextual, medium-detail prompt covers the complex entity validation pattern with relationships, collection validation using both exact and partial matches, and LINQ projected property validation — exercising guardrails that the other positive prompts do not emphasize.

### TP4 (Negative)
- **Prompt:** "Generate a TestDataBuilder for the Order entity in my e-commerce ShopApi project. It should have a Random static preset that uses Bogus to populate realistic fake data, and fluent With methods for overriding individual properties like Title, TotalAmount, and CustomerId."
- **Expected skill:** `dotnet-test-utils-testdata-builders`
- **Justification:** Although this prompt is in the same .NET test utilities domain and even references the same entity type as TP1, it asks for a TestDataBuilder (builder pattern for constructing test data) rather than a validation extension method — it should trigger the `dotnet-test-utils-testdata-builders` skill instead.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .NET AspNetCore using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .NET AspNetCore using Microsoft.AspNetCore.Mvc, following ports and adapters architecture. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using ports and adapters architecture with ApiFixture, WebApplicationFactory, and Fakes. |
| `dotnet-test-integration` | Guidelines for implementing Integration Tests for .NET APIs that verify adapter implementations against real infrastructure using Testcontainers and WireMock. |
| `dotnet-test-utils-testdata-builders` | Guidelines for implementing TestDataBuilder classes using the builder pattern to construct and customize test data objects. |
| `dotnet-test-utils-testdata-factories` | Guidelines for generating TestDataFactory utilities that use Bogus to generate random, realistic test data for domain entities. |
| `dotnet-test-utils-testdoubles-fakes` | Guidelines for generating Fakes (test doubles) using NSubstitute to support automated tests in a hexagonal architecture. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills, covering skill selection and guardrail compliance. |
