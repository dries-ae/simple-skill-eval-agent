# Test Prompts: dotnet-test-utils-testdata-builders

## Skill Under Test
- **Name:** `dotnet-test-utils-testdata-builders`
- **Description:** This agent skill provides comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. It defines clear instructions and code patterns for creating builder classes that use the builder pattern to construct, configure, and customize test data objects in a centralized, reusable, and user-friendly way. The skill covers naming conventions, static presets, the generic TestDataBuilder<T> base class, DTO builder patterns, and best practices for consistency and discoverability, supporting efficient and maintainable automated test development.
- **Path:** `.github/skills/dotnet-test-utils-testdata-builders/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Builder classes must be placed in the `TestData/Builders` folder within the Test Utils project | Structure |
| G2 | Namespace must follow the convention `{ProjectName}.Tests.Utils.TestData.Builders` | Naming |
| G3 | Domain entity builders must be named `<DomainObject>Builder` (e.g., `ProfileBuilder`) | Naming |
| G4 | DTO builders must be named `<DomainObject><DtoType>Builder` (e.g., `ProfileCreateDtoBuilder`) | Naming |
| G5 | All builder classes must be static classes with static properties and methods | Structure |
| G6 | Static preset properties must return `TestDataBuilder<TEntity>` | Structure |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances | Required elements |
| G8 | Every builder must include a `From()` method for creating builders from existing instances | Required elements |
| G9 | Every builder must provide at minimum `Default` and `Random` static presets | Required elements |
| G10 | DTO builder `From()` methods must accept a domain entity (not the DTO) and map properties manually | Structure |
| G11 | Complex DTO builders may accept multiple parameters using `params` for related entities | Structure |
| G12 | All builders must use the generic `TestDataBuilder<T>` base class for fluent configuration | Required elements |
| G13 | `TestDataBuilder<T>` must use JSON serialization (Newtonsoft.Json) for deep copy in the constructor | Code style |
| G14 | `TestDataBuilder<T>` must have a `With(Action<T>)` method that returns `this` for fluent chaining | Code style |
| G15 | `TestDataBuilder<T>` must have a `Build()` method that returns the configured instance | Code style |
| G16 | When a required TestDataFactory class or method does not exist, it must be generated using the `dotnet-test-testutils-testdata-factories` skill | Ordering |
| G17 | Builders must follow consistent APIs — same structure and naming patterns across all builders | Architecture |
| G18 | Builders must use proper using statements referencing Core domain and Factories namespaces | Required elements |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a TestDataBuilder for the `Invoice` domain entity in our billing module. The Invoice has properties Id (Guid), InvoiceNumber (string), Amount (decimal), IssuedDate (DateTime), and Status (InvoiceStatus enum). The project namespace is BillingApi. Also create the corresponding InvoiceCreateDtoBuilder that maps from the Invoice entity to InvoiceCreateDto."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G12, G17, G18
- **Justification:** This prompt explicitly requests both a domain entity builder and a DTO builder, exercising naming conventions for both types, the static class structure, preset requirements, factory delegation, the From() method, and DTO-to-entity mapping. The specificity of the properties and namespace forces the skill to apply its full template.

### TP2 (Positive)
- **Prompt:** "I'm working on a healthcare scheduling system (namespace HealthScheduler) and I already have an AppointmentFactory with Default and Random presets. How would I set up a builder for the Appointment entity along with an AppointmentDetailsDtoBuilder that aggregates data from an Appointment and multiple Patient objects?"
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G11, G12, G17, G18
- **Justification:** This prompt exercises the complex DTO builder pattern with multiple related entities via params, alongside the standard domain entity builder. The mention of an existing factory validates the factory dependency guardrail, and the aggregation scenario tests the complex DTO builder structure.

### TP3 (Positive)
- **Prompt:** "Add a builder for Employee. We don't have an EmployeeFactory yet."
- **Guardrails exercised:** G1, G2, G3, G5, G6, G7, G8, G9, G12, G13, G14, G15, G16, G17, G18
- **Justification:** This intentionally brief prompt forces the skill to infer defaults and apply all structural guardrails. The absence of an existing factory exercises G16 — the requirement to generate missing factory classes via the testdata-factories skill. The lack of detail also validates whether the generic TestDataBuilder<T> base class is scaffolded with deep copy, With(), and Build() when not already present.

### TP4 (Negative)
- **Prompt:** "Generate a TestDataFactory for the Product entity using the Bogus library. It should produce realistic fake data with properties like Name, Price, SKU, and Category. Include Default and Random static properties."
- **Expected skill:** `dotnet-test-utils-testdata-factories`
- **Justification:** This prompt targets TestDataFactory generation with Bogus — a responsibility belonging to the `dotnet-test-utils-testdata-factories` skill, not the builders skill. Although both skills operate in the same test data domain and builders depend on factories, this request is about generating fake data with Bogus, not about builder pattern classes with fluent APIs, presets, and From() methods.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .Net AspNetCore using Microsoft.AspNetCore.Mvc. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using ports and adapters architecture. |
| `dotnet-test-utils-testdata-factories` | Automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects using the Bogus library. |
| `dotnet-test-utils-testdoubles-fakes` | Generate TestDoubles (Fakes) to support automated tests in .NET using NSubstitute. |
| `dotnet-test-utils-validation-methods` | Generate validation extension methods for automated tests in .NET projects. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills. |
| `agent-customization` | Create, update, review, fix, or debug VS Code agent customization files. |
