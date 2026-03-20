# Test Prompts: dotnet-dev-http-contracts

## Skill Under Test
- **Name:** `dotnet-dev-http-contracts`
- **Description:** This agent skill provides guidelines on HTTP contract development in .Net AspNetCore using the System.ComponentModel.DataAnnotations package. Guidelines in this skill follow the REST pattern.
- **Path:** `.github/skills/dotnet-dev-http-contracts/SKILLS.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | DTO naming must use suffix `Dto` with operation prefix (`Create`, `Patch`, `Put`) and pattern `EntityDetailsViewDto` for responses; entity name must be singular | Naming |
| G2 | Apply `[Required]` for mandatory fields, `[MaxLength(n)]` for string limits, `[EmailAddress]` for emails, nullable types for optional fields, and custom validation attributes for domain-specific rules | DataAnnotations |
| G3 | CreateDto: use `required` keyword + `[Required]` attribute for mandatory fields; `Id` is nullable `Guid?`; foreign keys are nullable Guid with required keyword (`required Guid?`); optional fields use nullable without `required` | Nullability |
| G4 | PatchDto: ALL properties must be nullable; NO `[Required]` attribute; NO `required` keyword; keep format validators like `[MaxLength]` | Nullability |
| G5 | PutDto: use `required` + `[Required]` for all mandatory fields; `Id` must be required and non-nullable (`required Guid Id`); non-nullable value types can omit `required` if they have a default value | Nullability |
| G6 | DetailsViewDto: all properties use `required` keyword; properties are non-nullable unless domain allows null; NO validation attributes | Nullability |
| G7 | Property ordering: Id first, then foreign key Ids, then core/required, then descriptive, then collections, then temporal, then status/flags | Ordering |
| G8 | Collections must use `IEnumerable<T>` (not `List<T>` or arrays) | Structure |
| G9 | Use `DateTime` type (not `DateTimeOffset`); apply custom validation attributes for date business rules (e.g., `[NotPastDate]`) | Structure |
| G10 | Place DTOs in `/Adapters/HttpControllers/{EntityName}/ApiContracts.cs` or `HttpContracts.cs`; group all DTOs for a single entity in one file; use namespace `{ProjectName}.Adapters.HttpControllers.{EntityName}` | FileOrganization |
| G11 | Custom validation attributes go in `/Adapters/HttpControllers/ValidationAttributes/` | FileOrganization |
| G12 | Both `required` keyword and `[Required]` attribute must be used together on mandatory CreateDto/PutDto fields; using only one is an incorrect pattern | Structure |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create the HTTP contract DTOs (Create, Patch, Put, and DetailsView) for a BookReview entity. A BookReview has a required BookId (foreign key), a required Title (max 100 chars), an optional Body (max 2000 chars), a required Rating (int), and an optional PublishedAt date. Place them in the appropriate contracts file."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G10, G12
- **Justification:** This prompt requests full CRUD DTO generation for an entity with foreign keys, optional fields, and string length constraints — directly matching the skill's domain of HTTP contract development with DataAnnotations and REST patterns.

### TP2 (Positive)
- **Prompt:** "I need a PatchDto and a DetailsViewDto for a TeamMember entity. TeamMember has an Id, a Name (max 50), an Email, a list of ProjectIds, a JoinDate, and an IsActive flag. Make sure collections and nullability follow our conventions."
- **Guardrails exercised:** G1, G4, G6, G7, G8, G9, G12
- **Justification:** This prompt focuses on PatchDto (all-nullable, no Required) and DetailsViewDto (required keyword, no validation attributes) while also exercising collection typing (IEnumerable) and property ordering rules — all core concerns of this skill.

### TP3 (Positive)
- **Prompt:** "Add a CreateDto for an Appointment entity that has a required PatientId (foreign key), a required ScheduledDate that must not be in the past, a required Location (max 200), and an optional Notes field (max 1000). Also create the custom validation attribute needed for the date check."
- **Guardrails exercised:** G1, G2, G3, G7, G9, G10, G11, G12
- **Justification:** This prompt explicitly asks for a CreateDto with a custom date validation attribute, exercising the skill's guidance on custom validation attribute creation, file placement in ValidationAttributes folder, DateTime handling, and CreateDto nullability patterns.

### TP4 (Negative)
- **Prompt:** "Create an ASP.NET Core controller for the Invoice entity with GET, POST, PUT, PATCH, and DELETE endpoints. The controller should inject the appropriate handler and return proper HTTP status codes."
- **Expected skill:** `dotnet-dev-http-controller`
- **Justification:** This prompt is about building the HTTP controller class (routing, action methods, status codes, dependency injection) rather than defining the DTO contracts. Although it's in the same HTTP/REST domain, it targets controller implementation which is handled by the `dotnet-dev-http-controller` skill.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-dev-handler` | This agent skill provides guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | This agent skill provides guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package. Guidelines in this skill follow the ports and adapters architecture pattern. |
| `dotnet-test-unit-integration` | This agent skill provides guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports. |
| `dotnet-test-integration` | This agent skill provides guidelines for implementing Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Integration tests verify that adapter implementations work correctly against real infrastructure such as databases (via Testcontainers) and external APIs (via WireMock). |
| `dotnet-test-utils-testdata-builders` | This agent skill provides comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. |
| `dotnet-test-utils-testdata-factories` | This agent skill enables the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects using the Bogus library. |
| `dotnet-test-utils-testdoubles-fakes` | This skill enables the AI agent to generate TestDoubles, specifically Fakes, to support automated tests in a .NET solution using the ports and adapters (hexagonal) architecture. |
| `dotnet-test-utils-validation-methods` | This skill enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects. |
| `skill-evals` | This agent skill provides guidelines for evaluating the quality of Copilot agent skills. It covers skill selection and guardrail compliance evaluation dimensions. |
