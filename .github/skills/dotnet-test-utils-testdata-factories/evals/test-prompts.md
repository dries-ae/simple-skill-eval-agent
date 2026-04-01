# Test Prompts: dotnet-test-utils-testdata-factories

## Skill Under Test
- **Name:** `dotnet-test-utils-testdata-factories`
- **Description:** This agent skill enables the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects. TestDataFactories use the factory pattern to provide centralized, user-friendly logic for configuring and generating test data objects, primarily for use in unit, integration, and end-to-end tests. These factories leverage the Bogus library to generate random, realistic data for domain entities.
- **Path:** `.github/skills/dotnet-test-utils-testdata-factories/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Class name must follow the pattern `[EntityName]Factory` (e.g., `UserFactory`, `OrderFactory`) | Naming |
| G2 | Namespace must be `[ProjectName].Tests.Utils.TestData.Factories` | Naming |
| G3 | String values in the Default property must use descriptive placeholders (e.g., "Default Title") — never "test", "foo", or generic strings | Naming |
| G4 | Factory class must be declared as `public static` | Structure |
| G5 | Generator field must be `private static readonly Faker<TEntity>` | Structure |
| G6 | `Default` property must be a static property returning a new deterministic instance with hardcoded values | Structure |
| G7 | `Random` property must be a static property returning `Generator.Generate()` | Structure |
| G8 | Additional named properties (e.g., `Admin`, `Guest`) are optional static properties following the same pattern as Default | Structure |
| G9 | One factory class per domain entity | Structure |
| G10 | Generator field must be placed at the top of the class | Ordering |
| G11 | Static properties must be ordered: Default first, then additional named properties, Random last | Ordering |
| G12 | `using Bogus;` must always be included | Required elements |
| G13 | Include the `using` statement for the namespace of the domain entity | Required elements |
| G14 | Configure `.RuleFor()` for EVERY property of the entity in the Generator | Required elements |
| G15 | For Default GUIDs: use hardcoded deterministic GUIDs with recognizable patterns (e.g., `new Guid("11111111-aaaa-aaaa-aaaa-111111111111")`) | Code style |
| G16 | For Generator GUIDs: use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style |
| G17 | DateTime values in the Generator must always specify `DateTimeKind.Utc` (extract components and reconstruct) | Code style |
| G18 | DateTime values in the Default property should use `new DateTime()` or specific dates | Code style |
| G19 | Related entity foreign keys in Default must reference other factory defaults (e.g., `ProfileFactory.Default.Id`) | Code style |
| G20 | Related entity foreign keys in Generator must generate new random GUIDs | Code style |
| G21 | Collections in Default should use empty arrays `[]` unless specific data is needed | Code style |
| G22 | Use contextually appropriate Bogus methods for property types (e.g., `faker.Person.FirstName` for names, `faker.Lorem.Sentence(3)` for titles) | Code style |
| G23 | All factories must be placed in the `TestData/Factories` directory within the test utilities project | Architecture |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "I'm working on a healthcare scheduling system with a .NET API. We already have a PatientFactory and an AppointmentFactory in our test utils. Now I need a test data factory for a new MedicalRecord entity that has these properties: Id (Guid), PatientId (Guid, FK to Patient), Diagnosis (string), Notes (string), IsConfirmed (bool), RecordDate (DateTime), and CreatedAt (DateTime). The MedicalRecord lives in HealthApi.Core.MedicalRecords namespace."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G20, G22, G23
- **Justification:** This prompt explicitly asks for a TestDataFactory for a domain entity with a variety of property types including foreign keys, DateTimes, strings, bools, and Guids. It provides enough context to exercise nearly all structural, naming, ordering, and code style guardrails — particularly the related entity reference pattern (G19/G20) and DateTime UTC handling (G17/G18).

### TP2 (Positive)
- **Prompt:** "Generate an OrderFactory for my e-commerce project. The Order entity (in ShopApi.Core.Orders) has: Id (Guid), CustomerId (Guid), TotalAmount (decimal), Status (OrderStatus enum), Items (List<OrderLine>), PlacedAt (DateTime). I also need an Admin preset that represents an internal/staff order and a Guest preset for anonymous checkout orders."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18, G21, G22, G23
- **Justification:** This prompt asks for a factory with additional named properties (Admin, Guest), exercising G8 and G11 ordering. It includes a decimal, an enum, and a collection property, which exercises the Bogus mapping guide (G22) and the collection handling rules (G21). The enum and collection types push coverage beyond TP1.

### TP3 (Positive)
- **Prompt:** "Set up a factory for Employee"
- **Guardrails exercised:** G1, G2, G4, G5, G6, G7, G9, G10, G11, G12, G14, G15, G16, G22, G23
- **Justification:** This intentionally brief and vague prompt tests whether the skill can be triggered and applied even when minimal detail is provided. The agent must infer reasonable properties for an Employee entity and still follow all structural conventions — class naming (G1), static class declaration (G4), Generator/Default/Random structure (G5–G7, G10–G11), and Bogus usage (G16, G22). This tests the skill's robustness with an underspecified request.

### TP4 (Negative)
- **Prompt:** "I need a TestDataBuilder for my Invoice entity so I can fluently configure test instances with .WithCustomerId() and .WithAmount() methods. The builder should extend a generic base class and include a static Default preset."
- **Expected skill:** `dotnet-test-utils-testdata-builders`
- **Justification:** This prompt is in the same test data domain but explicitly asks for a TestDataBuilder with fluent `.With*()` methods and a generic base class — patterns that belong to the `dotnet-test-utils-testdata-builders` skill, not the factory skill. The mention of "Default preset" may seem overlapping, but the request for a builder pattern with method chaining clearly distinguishes it from the static factory pattern.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .Net AspNetCore using Microsoft.AspNetCore.Mvc package. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. |
| `dotnet-test-utils-testdata-builders` | Guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions, using the builder pattern. |
| `dotnet-test-utils-testdoubles-fakes` | Generate TestDoubles (Fakes) using NSubstitute to support automated tests in .NET solutions. |
| `dotnet-test-utils-validation-methods` | Generate validation extension methods for automated tests in .NET projects. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills. |
| `agent-customization` | Create, update, review, fix, or debug VS Code agent customization files. |
