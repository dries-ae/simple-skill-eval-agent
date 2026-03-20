# Test Prompts: dotnet-test-utils-testdata-factories

## Skill Under Test
- **Name:** `dotnet-test-utils-testdata-factories`
- **Description:** This agent skill enables the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects. TestDataFactories use the factory pattern to provide centralized, user-friendly logic for configuring and generating test data objects, primarily for use in unit, integration, and end-to-end tests. These factories leverage the [Bogus](https://github.com/bchavez/Bogus) library to generate random, realistic data for domain entities.
- **Path:** `.github/skills/dotnet-test-utils-testdata-factories/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Factory class must be named `[EntityName]Factory` (e.g., `UserFactory`, `OrderFactory`) | Naming |
| G2 | Factory class must be `public static` | Structure |
| G3 | Factory must be placed in the `TestData/Factories` directory within the test utilities project | Structure |
| G4 | Namespace must follow `[ProjectName].Tests.Utils.TestData.Factories` | Naming |
| G5 | Must include a `private static readonly Faker<T> Generator` field with `.RuleFor()` for EVERY property of the entity | Structure |
| G6 | Must include a `Default` static property returning a deterministic instance with hardcoded values | Structure |
| G7 | Must include a `Random` static property returning `Generator.Generate()` | Structure |
| G8 | Additional named static properties (e.g., `Admin`, `Guest`) are optional but follow the same pattern as `Default` | Structure |
| G9 | Default GUIDs must use hardcoded, recognizable patterns (e.g., `new Guid("11111111-aaaa-aaaa-aaaa-111111111111")`) with different patterns per entity | Code Style |
| G10 | DateTime values in Generator must always specify `DateTimeKind.Utc` by extracting date components and reconstructing | Code Style |
| G11 | Default string values must use descriptive, readable placeholders (e.g., `"Default Title"`, not `"test"` or `"foo"`) | Code Style |
| G12 | Foreign key properties in `Default` must reference other factory defaults (e.g., `ProfileId = ProfileFactory.Default.Id`) | Code Style |
| G13 | Foreign key properties in Generator must use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code Style |
| G14 | Must include `using Bogus;` and the namespace of the domain entity | Structure |
| G15 | One factory per domain entity | Architecture |
| G16 | Member ordering: Generator field first, then Default, then additional named properties, then Random last | Ordering |
| G17 | Collections in Default should use empty arrays `[]` unless specific data is needed | Code Style |
| G18 | Bogus RuleFor mappings must use contextually appropriate Bogus methods (e.g., `faker.Person.FirstName` for names, `faker.Lorem.Sentence(3)` for titles) | Code Style |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a TestDataFactory for the `Order` entity which has properties Id (Guid), CustomerId (Guid), OrderDate (DateTime), TotalAmount (decimal), Status (OrderStatus enum), and Description (string). The CustomerId references the Customer entity."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G9, G10, G11, G12, G13, G14, G16, G18
- **Justification:** This prompt explicitly asks for a TestDataFactory for a domain entity with a variety of property types (Guid, DateTime, decimal, enum, string, foreign key), which directly matches the skill's purpose. It exercises the core structural guardrails (naming, static class, Generator/Default/Random), DateTime UTC handling, foreign key referencing, descriptive defaults, and contextually appropriate Bogus mappings.

### TP2 (Positive)
- **Prompt:** "Generate a factory class for the `Appointment` entity in the test utils project. The entity has Id (Guid), PatientId (Guid), DoctorId (Guid), ScheduledAt (DateTime), Notes (string), IsCancelled (bool), and Tags (List<string>). I need a Default, an Admin variant for doctor appointments, and a Random property."
- **Guardrails exercised:** G1, G5, G6, G7, G8, G10, G12, G16, G17, G18
- **Justification:** This prompt requests a factory with an additional named property (`Admin`), collection properties, multiple foreign keys, and boolean/DateTime types. It exercises the optional named instance guardrail (G8), collection handling (G17), member ordering (G16), and the full Generator/Default/Random structure.

### TP3 (Positive)
- **Prompt:** "I need a Bogus-based factory for generating test data for my `Product` domain class. It has Id (Guid), Name (string), Price (decimal), Category (string), CreatedAt (DateTime), and IsActive (bool). Place it in the standard TestData/Factories folder with the correct namespace."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G9, G11, G14, G15, G16, G18
- **Justification:** This prompt explicitly mentions Bogus, the TestData/Factories folder, and correct namespace — directly targeting the factory placement and namespace guardrails (G3, G4). It also covers the core structure (Generator, Default, Random), naming convention, using statements, and one-factory-per-entity constraint.

### TP4 (Negative)
- **Prompt:** "Create a TestDataBuilder for the `Invoice` entity with properties Id (Guid), Amount (decimal), IssuedAt (DateTime), and CustomerId (Guid). I need a fluent builder with a `With` method for each property and a preset for a default invoice."
- **Expected skill:** `dotnet-test-utils-testdata-builders`
- **Justification:** This prompt asks for a TestData*Builder* (not a factory) using the builder pattern with fluent `With` methods and presets. While it operates in the same test data domain, the builder pattern with fluent configuration is the responsibility of the `dotnet-test-utils-testdata-builders` skill, not the factory skill. The factory skill generates static factory classes with Default/Random properties, not fluent builders.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .NET AspNetCore using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .NET AspNetCore using Microsoft.AspNetCore.Mvc following the ports and adapters architecture pattern. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters architecture with ApiFixture and WebApplicationFactory. |
| `dotnet-test-integration` | Guidelines for implementing Integration Tests for .NET APIs verifying adapter implementations against real infrastructure using Testcontainers and WireMock. |
| `dotnet-test-utils-testdata-builders` | Guidelines for implementing TestDataBuilder classes using the builder pattern to construct and customize test data objects in a centralized, reusable way. |
| `dotnet-test-utils-testdoubles-fakes` | Guidelines for generating Fakes (test doubles) using NSubstitute to replace outgoing ports in automated tests within a ports and adapters architecture. |
| `dotnet-test-utils-validation-methods` | Guidelines for generating validation extension methods providing reusable assertions for test result validation. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills covering skill selection and guardrail compliance dimensions. |
