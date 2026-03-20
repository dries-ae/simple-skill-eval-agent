# Test Prompts: dotnet-test-utils-validation-methods

## Skill Under Test
- **Name:** `dotnet-test-utils-validation-methods`
- **Description:** This skill enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects. These methods provide user-friendly, reusable assertions for validating test results, improving test readability, maintainability, and consistency. The skill covers the concept, implementation guidance, and examples for various validation extension types, supporting best practices in test automation.
- **Path:** `.github/skills/dotnet-test-utils-validation-methods/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Class must be named `{Type}Validation` (e.g., `TodoItemValidation`, `ProblemDetailsValidation`) | Naming |
| G2 | Class must be declared as `public static class` with `public static` extension methods | Structure |
| G3 | Namespace must follow `{ProjectName}.Tests.Utils.Validation` | Naming |
| G4 | File must be placed in the `Tests.Utils/Validation/` folder | Structure |
| G5 | Every validation method must return `bool` (always `true`) to enable fluent chaining | Structure |
| G6 | All assertions must use FluentAssertions library | Library |
| G7 | Method names must be intent-based: `ValidateContent`, `ValidateBadRequest`, `ValidateNotFound`, `ValidateExpression`, `ValidateContains`, etc. | Naming |
| G8 | Use method overloading (same method name, different parameter types) to support multiple validation scenarios for the same entity type | Structure |
| G9 | Generated/computed properties (Id, CreationDate) must be validated explicitly — Id with `NotBeEmpty()`, timestamps with `BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5))` | Logic |
| G10 | One validation class per entity or DTO type | Structure |
| G11 | Method chaining pattern: overloaded methods should call base validation methods to avoid duplication | Structure |
| G12 | Use `BeEquivalentTo` for structural comparison when properties match; use property-by-property assertions when structures differ or generated properties need validation | Logic |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a validation extension class for a Customer entity that can validate a Customer against another Customer, a CustomerCreateDto, and a CustomerPatchDto. The Customer has an Id (Guid) and a CreatedAt (DateTime) that are generated server-side."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G12
- **Justification:** This prompt directly asks to create an entity validation extension class with multiple overloads, requiring the agent to apply the naming convention (`CustomerValidation`), use a `public static class` with extension methods, return `bool`, use FluentAssertions, provide `ValidateContent` overloads for each DTO type, and explicitly validate generated properties (Id, CreatedAt) with the prescribed assertion patterns.

### TP2 (Positive)
- **Prompt:** "Add a ValidateConflict method to ProblemDetailsValidation. It should validate that the ProblemDetails Type is 'Conflict', Title is 'Resource Conflict', and Status is 409. Provide an overload that also accepts an instance path parameter, and chain it to the base ValidateConflict method."
- **Guardrails exercised:** G1, G2, G5, G6, G7, G8, G11
- **Justification:** This prompt asks to extend an existing ProblemDetails validation class with a new error-type validation method, requiring intent-based naming (`ValidateConflict`), method overloading with/without the instance parameter, method chaining from the overloaded variant to the base method, FluentAssertions usage, and returning `true`.

### TP3 (Positive)
- **Prompt:** "Create a validation extension for an InvoiceDetailsDto that validates the DTO against an Invoice entity and a collection of related InvoiceLineItem entities. The validation should check that the DTO's Id, Number, and TotalAmount match the Invoice, and that the LineItemIds contain all Ids from the InvoiceLineItem collection. Place it in the Tests.Utils.Validation folder."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G10, G12
- **Justification:** This prompt targets the complex entity validation with relationships pattern, requiring the agent to create a dedicated class (`InvoiceDetailsDtoValidation`) in the correct namespace and folder, accept multiple related entity parameters, use both property-by-property and collection-based assertions (`BeEquivalentTo`/`Contain` with LINQ projections), use FluentAssertions, and return `true`.

### TP4 (Negative)
- **Prompt:** "Create a TestDataBuilder for the Customer entity with a Random preset that generates realistic test data using Bogus. The builder should support With methods for overriding Name, Email, and CreatedAt properties."
- **Expected skill:** `dotnet-test-utils-testdata-builders`
- **Justification:** Although this prompt is in the same automated testing domain and references a Customer entity (similar to TP1), it asks for a TestDataBuilder — a builder-pattern class for constructing test data — not a validation extension method. The mention of Bogus, presets, `With` methods, and the `Build()` pattern are all hallmarks of the test data builders skill, not the validation methods skill.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .NET AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .NET AspNetCore using Microsoft.AspNetCore.Mvc, following the ports and adapters architecture pattern. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture, leveraging an ApiFixture with WebApplicationFactory. |
| `dotnet-test-integration` | Guidelines for implementing Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture, verifying adapter implementations against real infrastructure via Testcontainers and WireMock. |
| `dotnet-test-utils-testdata-builders` | Guidelines for implementing TestDataBuilder classes using the builder pattern to construct, configure, and customize test data objects in a centralized, reusable way. |
| `dotnet-test-utils-testdata-factories` | Automated generation of TestDataFactory utilities using Bogus to provide centralized logic for generating random, realistic test data for domain entities. |
| `dotnet-test-utils-testdoubles-fakes` | Generation of Fake test doubles using NSubstitute to replace outgoing ports (interfaces) in a hexagonal architecture test harness. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills, covering skill selection and guardrail compliance evaluation dimensions. |
