# Test Prompts: dotnet-test-utils-validation-methods

## Skill Under Test
- **Name:** `dotnet-test-utils-validation-methods`
- **Description:** This skill enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects. These methods provide user-friendly, reusable assertions for validating test results, improving test readability, maintainability, and consistency. The skill covers the concept, implementation guidance, and examples for various validation extension types, supporting best practices in test automation.
- **Path:** `.github/skills/dotnet-test-utils-validation-methods/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Class must be named `{Type}Validation` (e.g., `OrderValidation`, `ProblemDetailsValidation`) | Naming |
| G2 | Method names must be intent-based: `ValidateContent` for entity/DTO content, `Validate{ErrorType}` for error responses, `ValidateExpression` for LINQ expressions, `ValidateContains` for collection/dictionary membership | Naming |
| G3 | Class must be declared as `public static class` with `public static` extension methods | Structure |
| G4 | Namespace must follow `{ProjectName}.Tests.Utils.Validation` | Structure |
| G5 | File must be placed in the `Tests.Utils/Validation/` folder | Structure |
| G6 | Every validation method must return `bool` (always `true`) to enable fluent chaining | Required elements |
| G7 | All assertions must use FluentAssertions library | Required elements |
| G8 | Use method overloading (same method name, different parameter types) to support multiple validation scenarios for the same entity type | Required elements |
| G9 | Methods must be extension methods (first parameter uses `this` keyword) | Required elements |
| G10 | Use `BeEquivalentTo` for structural comparison when source and target have matching properties | Code style |
| G11 | Explicitly validate generated/computed properties (e.g., `Id` with `NotBeEmpty()`, `CreationDate` with `BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5))`) | Code style |
| G12 | Use `BeCloseTo` with a 5-second tolerance for timestamp/DateTime fields | Code style |
| G13 | One validation class per entity or DTO type — do not combine multiple types in a single class | Architecture |
| G14 | Support method chaining by calling one validation overload from another (e.g., overloaded method with extra parameters calls the base overload) | Code style |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a validation extension method class for our `Invoice` entity. It should validate an Invoice against another Invoice, against an InvoiceCreateDto (checking that Id is generated and CreationDate is recent), and against an InvoicePatchDto. We're using FluentAssertions in the project and the test utils namespace is BillingApi.Tests.Utils.Validation."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12
- **Justification:** This is a direct, detailed request to create a validation extension class for a domain entity with multiple DTO overloads. It explicitly mentions FluentAssertions and the namespace, and requires generated property validation (Id, CreationDate), exercising the majority of guardrails.

### TP2 (Positive)
- **Prompt:** "I'm working on error handling tests for our healthcare API and I need reusable assertion helpers for ProblemDetails responses. We need to validate BadRequest, NotFound, and Forbidden error responses with their detail messages and instance paths. Some overloads should accept just the detail string, others should also take the instance."
- **Guardrails exercised:** G1, G2, G3, G5, G6, G7, G8, G9, G13, G14
- **Justification:** This prompt targets the ProblemDetails validation pattern — a specific validation extension type documented in the skill. It requires intent-based method naming (ValidateBadRequest, ValidateNotFound, ValidateForbidden), method overloading with optional parameters, and method chaining between overloads, covering guardrails not fully exercised by TP1.

### TP3 (Positive)
- **Prompt:** "Add validation methods for AppointmentDetailsDto — it's a DTO that aggregates an Appointment entity with a list of related TimeSlot entities. I need to verify the DTO properties map correctly to the source Appointment and that the TimeSlot ids are all present."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G9, G10, G13
- **Justification:** This brief, contextual prompt exercises the complex entity validation with relationships pattern. It requires validating an aggregate DTO against multiple related entities, collection validation with projected values, and a dedicated validation class for the DTO type — all patterns explicitly covered in the skill.

### TP4 (Negative)
- **Prompt:** "I need a builder class for creating test Appointment objects with random but realistic data. It should use a base TestDataBuilder<T> class and provide static presets like Random and Completed, with a With() method for customization."
- **Expected skill:** `dotnet-test-utils-testdata-builders`
- **Justification:** This prompt is in the same test utilities domain but asks for a TestDataBuilder, not a validation extension method. It references the builder pattern, static presets, and a generic base class — all concepts from the TestDataBuilder skill, not the validation methods skill.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package, following ports and adapters architecture. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture with ApiFixture and WebApplicationFactory. |
| `dotnet-test-integration` | Guidelines for implementing Integration Tests for .NET APIs using ports and adapters architecture, verifying adapter implementations against real infrastructure (Testcontainers, WireMock). |
| `dotnet-test-utils-testdata-builders` | Guidelines for implementing TestDataBuilder classes using the builder pattern to construct and customize test data objects in .NET solutions. |
| `dotnet-test-utils-testdata-factories` | Guidelines for generating TestDataFactory utilities using the Bogus library to provide centralized, realistic test data generation. |
| `dotnet-test-utils-testdoubles-fakes` | Guidelines for generating Fakes (TestDoubles) using NSubstitute to support automated tests in a .NET hexagonal architecture. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills, covering skill selection and guardrail compliance evaluation. |
