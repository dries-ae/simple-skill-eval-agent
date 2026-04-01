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
| G3 | Builders must reside in the namespace `{ProjectName}.Tests.Utils.TestData.Builders` | Naming |
| G4 | All builder classes must be static classes with static properties and methods | Structure |
| G5 | Builders must use the generic `TestDataBuilder<T>` base class to wrap instances | Structure |
| G6 | Domain entity builders must provide static properties returning `TestDataBuilder<TEntity>` for common presets | Structure |
| G7 | Builders must delegate to TestDataFactory classes for creating base instances (e.g., `{Entity}Factory.Default`) | Structure |
| G8 | Domain entity builders must include a `From({EntityName} entity)` method that wraps an existing instance in a `TestDataBuilder<T>` | Required elements |
| G9 | DTO builders must include a `From({EntityName} entity)` method that accepts a domain entity and maps it to the DTO | Required elements |
| G10 | DTO builders must manually construct the DTO with property mappings from the domain entity inside the `From` method | Required elements |
| G11 | Builders must provide at minimum `Default` and `Random` static presets | Required elements |
| G12 | The generic `TestDataBuilder<T>` must create a deep copy via JSON serialization (Newtonsoft.Json) in its constructor to prevent side effects | Required elements |
| G13 | The generic `TestDataBuilder<T>` must have a `With(Action<T> update)` method that modifies the data and returns `this` for fluent chaining | Required elements |
| G14 | The generic `TestDataBuilder<T>` must have a `Build()` method that returns the configured instance | Required elements |
| G15 | Builders must be located in the `TestData/Builders` folder within the Test Utils project | Architecture |
| G16 | When the required TestDataFactory class or method does not exist, generate it using the `dotnet-test-testutils-testdata-factories` skill | Architecture |
| G17 | Use expression-bodied properties (=>) for preset definitions (e.g., `public static TestDataBuilder<T> Default => new(...)`) | Code style |
| G18 | Builder classes must not be instantiable — only static members are allowed | Prohibited patterns |
| G19 | Complex DTO builders may accept multiple parameters in `From` (e.g., `From(GroupActivity groupActivity, params TodoItem[] todoItems)`) to aggregate data from multiple sources | Structure |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "I need a TestDataBuilder for a domain entity called `Appointment` in my healthcare .NET project `ClinicApi`. The entity has properties Id (Guid), PatientName (string), DoctorName (string), ScheduledAt (DateTime), and Status (AppointmentStatus enum). The AppointmentFactory already exists with Default and Random presets. Also create an AppointmentCreateDtoBuilder for the AppointmentCreateDto which maps PatientName, DoctorName, and ScheduledAt from the domain entity."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G15, G17, G18
- **Justification:** This prompt explicitly asks for both a domain entity builder and a DTO builder with specific property details, directly matching the skill's core purpose of generating TestDataBuilder classes with proper naming, presets, factory delegation, and DTO mapping.

### TP2 (Positive)
- **Prompt:** "How would I set up a builder for the `Invoice` entity and an `InvoiceDetailsDtoBuilder` that aggregates data from an Invoice and its related LineItem objects? We're working in a billing module for our ERP system `FinanceApi`. The InvoiceFactory doesn't exist yet."
- **Guardrails exercised:** G1, G2, G3, G5, G7, G8, G9, G11, G16, G19
- **Justification:** This prompt asks about a complex DTO builder that aggregates from multiple sources (matching the complex DTO builder pattern) and explicitly mentions a missing factory, which should trigger the cross-skill delegation guardrail (G16). The question format and medium level of detail tests whether the skill is activated by an exploratory question rather than a direct command.

### TP3 (Positive)
- **Prompt:** "Add a TestDataBuilder for Employee."
- **Guardrails exercised:** G1, G3, G4, G5, G6, G7, G8, G11, G12, G13, G14, G15, G17, G18
- **Justification:** This intentionally brief prompt provides only the entity name, testing whether the skill correctly infers all structural requirements — static class, Default/Random presets, From method, factory delegation, correct namespace, and proper TestDataBuilder<T> generic base class including its deep-copy constructor, With method, and Build method. The vagueness forces the skill to apply all default guardrails without explicit instruction.

### TP4 (Negative)
- **Prompt:** "Create a TestDataFactory for the Product entity in my e-commerce .NET project. It should use Bogus to generate realistic product names, prices, and SKU codes for test data."
- **Expected skill:** `dotnet-test-utils-testdata-factories`
- **Justification:** This prompt is in the same test data domain but specifically asks for a TestDataFactory (not a TestDataBuilder). It mentions Bogus for random data generation, which is a TestDataFactory concern. The `dotnet-test-utils-testdata-factories` skill should handle this request since factories and builders are distinct patterns with separate skills.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .NET AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .NET AspNetCore using Microsoft.AspNetCore.Mvc, following the ports and adapters architecture pattern. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture with ApiFixture and WebApplicationFactory. |
| `dotnet-test-integration` | Guidelines for implementing Integration Tests for .NET APIs using ports and adapters architecture, verifying adapter implementations against real infrastructure via Testcontainers and WireMock. |
| `dotnet-test-utils-testdata-factories` | Guidelines for generating TestDataFactory utilities using the factory pattern and Bogus library to provide centralized test data generation for .NET projects. |
| `dotnet-test-utils-testdoubles-fakes` | Guidelines for generating TestDoubles (Fakes) using NSubstitute to support automated tests in .NET solutions with ports and adapters architecture. |
| `dotnet-test-utils-validation-methods` | Guidelines for generating validation extension methods providing reusable assertions for automated tests in .NET projects. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills, covering skill selection and guardrail compliance evaluation dimensions. |
