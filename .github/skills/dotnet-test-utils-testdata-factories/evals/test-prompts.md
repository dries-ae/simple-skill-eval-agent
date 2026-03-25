# Test Prompts: dotnet-test-utils-testdata-factories

## Skill Under Test
- **Name:** `dotnet-test-utils-testdata-factories`
- **Description:** This agent skill enables the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects. TestDataFactories use the factory pattern to provide centralized, user-friendly logic for configuring and generating test data objects, primarily for use in unit, integration, and end-to-end tests. These factories leverage the [Bogus](https://github.com/bchavez/Bogus) library to generate random, realistic data for domain entities.
- **Path:** `.github/skills/dotnet-test-utils-testdata-factories/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Class must be named `[EntityName]Factory` (e.g., `UserFactory`, `OrderFactory`) | Naming |
| G2 | Namespace must follow `[ProjectName].Tests.Utils.TestData.Factories` | Naming |
| G3 | Class must be declared as `public static` | Structure |
| G4 | Must contain a `private static readonly Faker<T> Generator` field | Structure |
| G5 | Must have a `public static [EntityName] Default` property returning a deterministic instance with hardcoded values | Structure |
| G6 | Must have a `public static [EntityName] Random` property that returns `Generator.Generate()` | Structure |
| G7 | May include additional named static properties for common test scenarios (e.g., `Admin`, `Guest`, `Expired`) | Structure |
| G8 | Must include `using Bogus;` and the domain entity namespace as using statements | Required elements |
| G9 | Generator must configure `.RuleFor()` for EVERY property of the entity | Required elements |
| G10 | Default GUIDs must use hardcoded, recognizable patterns like `new Guid("11111111-aaaa-aaaa-aaaa-111111111111")` | Code style |
| G11 | Default properties referencing related entities must use other factory defaults (e.g., `ProfileFactory.Default.Id`) | Code style |
| G12 | DateTime values in Generator must always set `DateTimeKind.Utc` by extracting components and reconstructing | Code style |
| G13 | Default string values must use descriptive placeholders (e.g., "Default Title", "Default User FirstName"); non-descriptive values like "test", "foo", "string1" are prohibited | Prohibited patterns |
| G14 | Generator field must appear first, followed by Default, then additional named properties, then Random last | Ordering |
| G15 | All factories must be placed in the `TestData/Factories` directory within the test utilities project | Structure |
| G16 | One factory class per domain entity | Architecture |
| G17 | Generator RuleFor GUIDs must use `faker.Database.Random.Uuid()` or `Guid.NewGuid()` | Code style |
| G18 | Default collections should use empty arrays `[]` unless specific data is needed | Code style |
| G19 | Bogus methods must be contextually appropriate for the property type (names → `faker.Person.FirstName`, titles → `faker.Lorem.Sentence`, emails → `faker.Person.Email`, etc.) | Code style |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a TestDataFactory for our `Patient` entity in the healthcare module. The Patient has these properties: `Guid Id`, `string FirstName`, `string LastName`, `string Email`, `DateTime DateOfBirth`, `string PhoneNumber`, `Guid DoctorId` (references the Doctor entity), and `bool IsActive`. We already have a `DoctorFactory` in place. I also need an `Inactive` preset for testing disabled patient scenarios."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G17, G19
- **Justification:** This prompt explicitly requests a TestDataFactory for a domain entity with typed properties, a foreign key reference to another factory, and an additional named preset. It exercises the full factory structure template including naming, ordering, DateTime UTC handling, related entity references, and contextually appropriate Bogus methods for person-related fields.

### TP2 (Positive)
- **Prompt:** "I need a Bogus-based factory for generating test data for an `Order` domain object. Properties are Id (Guid), CustomerId (Guid), OrderDate (DateTime), TotalAmount (decimal), Status (OrderStatus enum), and Items (List<string>). Keep it simple — just Default and Random."
- **Guardrails exercised:** G1, G3, G4, G5, G6, G8, G9, G10, G12, G13, G14, G16, G17, G18, G19
- **Justification:** This medium-detail prompt asks for a factory with a mix of property types including enum, decimal, DateTime, and a collection. It exercises collection handling (empty arrays in Default), enum picking via Bogus, DateTime UTC requirement, and the standard two-property structure without additional named presets.

### TP3 (Positive)
- **Prompt:** "Set up a ProductFactory."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G8, G9, G14, G15, G16
- **Justification:** This intentionally brief prompt provides only the entity name and expects the skill to infer the full factory structure. It tests whether the skill applies all structural guardrails — naming convention, static class declaration, Generator/Default/Random structure, ordering, placement in the correct directory, and namespace — even when the user provides minimal detail. The agent must infer reasonable properties for a Product entity.

### TP4 (Negative)
- **Prompt:** "Generate a TestDataBuilder for the `Invoice` entity with properties Id (Guid), Amount (decimal), IssuedDate (DateTime), and CustomerId (Guid). It should support fluent `With` methods and a `Build()` method."
- **Expected skill:** `dotnet-test-utils-testdata-builders`
- **Justification:** This prompt is in the same test data utility domain but explicitly requests a TestDataBuilder (builder pattern with fluent `With` methods and `Build()`), not a TestDataFactory. The builder pattern is covered by the `dotnet-test-utils-testdata-builders` skill, which uses a different class structure, base class, and API surface than the factory pattern.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | Guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | Guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package. |
| `dotnet-test-unit-integration` | Guidelines for implementing Unit Integration Tests for .NET APIs using ports and adapters architecture. |
| `dotnet-test-utils-testdata-builders` | Guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. |
| `dotnet-test-utils-testdoubles-fakes` | Guidelines to generate TestDoubles (Fakes) for automated tests in .NET using NSubstitute. |
| `dotnet-test-utils-validation-methods` | Guidelines to generate validation extension methods for automated tests in .NET projects. |
| `skill-evals` | Guidelines for evaluating the quality of Copilot agent skills. |
| `agent-customization` | Create, update, review, fix, or debug VS Code agent customization files. |
