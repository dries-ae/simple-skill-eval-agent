# Test Prompts: dotnet-test-integration

## Skill Under Test
- **Name:** `dotnet-test-integration`
- **Description:** This agent skill provides guidelines for implementing Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Integration tests verify that adapter implementations (e.g. repositories, external service clients) work correctly against real infrastructure such as databases (via Testcontainers) and external APIs (via WireMock). The AppFixture bootstraps a WebApplicationFactory with real infrastructure, resolves adapter classes from the DI container, and provides helper methods (Given) to seed prerequisite data. All examples are generic and adaptable to any domain.
- **Path:** `.github/skills/dotnet-test-integration/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Test files placed in `{ProjectName}.Tests.Integration/Database/` for repository tests and `Services/` for service client tests | Structure |
| G2 | Class naming pattern: `{Entity}Repository` for database tests, `{ServiceName}` for external service tests | Naming |
| G3 | Test class must implement `IClassFixture<AppFixture>` to share infrastructure across tests | Structure |
| G4 | Database repository test classes use C# 12 primary constructor with `AppFixture fixture` and `ITestOutputHelper output` parameters | Structure |
| G5 | `_subject` field initialized via `fixture.Initialize{Entity}Repository()` for repositories or `_fixture.App.Services.GetService<T>()!` for services | Structure |
| G6 | Test method naming pattern: `{RepositoryMethod}` or `{RepositoryMethod}_{Scenario}_{ExpectedOutcome}` | Naming |
| G7 | Test methods ordered in CRUD order: Create → Get/GetById → Find → GetAll → Update → Delete | Ordering |
| G8 | Use `EntityBuilder.Random.Build()` for creating new entities; use `fixture.Given{Entity}()` for seeding prerequisite data | Test Data |
| G9 | Foreign key dependencies seeded via `fixture.Given{ParentEntity}()`, then FK set with `.With(x => x.ParentId = parent.Id)` | Test Data |
| G10 | Always call `_subject.SaveChanges()` after Create, Update, or Delete, then call `Get()` to verify persistence | Pattern |
| G11 | Use FluentAssertions for all assertions: `.Should().BeEquivalentTo()`, `.Should().BeNull()`, `.Should().ContainEquivalentOf()` | Assertions |
| G12 | `GetAll` tests must use `ContainEquivalentOf` (not `BeEquivalentTo`) because other test data may persist across tests | Assertions |
| G13 | Non-unique filter results: iterate with `foreach` and assert individual property values instead of full equivalence | Assertions |
| G14 | Always log test data using `output.Write("Label", data)` for diagnostics | Diagnostics |
| G15 | Tests verify the adapter layer against real infrastructure (Testcontainers, WireMock), NOT business logic or HTTP controllers | Scope |
| G16 | All test methods use the `[Fact]` attribute | Structure |
| G17 | Unique constraint violations tested with `Assert.Throws<Microsoft.EntityFrameworkCore.DbUpdateException>(() => _subject.SaveChanges())` | Assertions |
| G18 | External service success: configure WireMock with expected response; failure: do not configure WireMock (unmatched returns non-success) | Pattern |
| G19 | Required using statements: FluentAssertions, adapter namespace, Tests.Utils, TestData.Builders, Xunit, Xunit.Abstractions; services also need Microsoft.Extensions.DependencyInjection | Structure |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Write integration tests for the ProductRepository that tests all CRUD operations against the real database using Testcontainers. The Product entity has Id (Guid), Name (string), Price (decimal), and a unique Email field."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G10, G11, G12, G14, G15, G16, G17, G19
- **Justification:** This is a direct request for integration tests on a database repository adapter with a unique constraint. It should produce a test class in the `Database/` folder with full CRUD test methods, primary constructor pattern, `IClassFixture<AppFixture>`, `SaveChanges` + `Get` verification, `ContainEquivalentOf` for GetAll, and a unique constraint violation test using `Assert.Throws<DbUpdateException>`.

### TP2 (Positive)
- **Prompt:** "Create integration tests for the OrderItemRepository. OrderItem has a foreign key OrderId referencing the Order entity. I need tests for Create, GetById, Find by OrderId, GetAll, Update, and Delete against the Testcontainer database."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G16, G19
- **Justification:** This request involves a child entity with a foreign key dependency, exercising the `fixture.Given{ParentEntity}()` seeding pattern and `.With(x => x.OrderId = parent.Id)`. The Find by OrderId (a non-unique property) should trigger the `foreach` iteration assertion pattern. The full CRUD ordering and all structural conventions apply.

### TP3 (Positive)
- **Prompt:** "Write integration tests for the GitHubUserService that calls the external GitHub API. Test the IsValidUser method for both a valid user (API returns 200) and an invalid user (API returns 404) using WireMock."
- **Guardrails exercised:** G1, G2, G3, G5, G6, G11, G15, G16, G18, G19
- **Justification:** This targets the external service client test pattern with WireMock. The test class should be placed in `Services/`, resolve the service from DI via `GetService<T>()`, configure WireMock for the success case, and leave WireMock unconfigured for the failure case. It exercises the distinct constructor pattern for service tests (not primary constructor) and the WireMock setup/no-setup convention.

### TP4 (Negative)
- **Prompt:** "Write tests for the POST /api/products endpoint. The test should send an HTTP request to create a product, verify the response returns 201 Created with the correct body, and check that a subsequent GET /api/products/{id} returns the created product."
- **Expected skill:** `dotnet-test-unit-integration`
- **Justification:** This prompt requests testing the full HTTP pipeline (controller → handler → port) via HTTP requests and response status codes, which is the domain of unit integration tests, not integration tests. Integration tests in this architecture test individual adapters (repositories, service clients) in isolation against real infrastructure — they do not send HTTP requests through controllers.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| `dotnet-test-unit-integration` | This agent skill provides guidelines for implementing Unit Integration Tests for .NET APIs using the ports and adapters (hexagonal) architecture. Tests leverage an ApiFixture with WebApplicationFactory for in-memory testing and Fake implementations of outgoing ports. All examples are generic and adaptable to any domain. |
| `dotnet-dev-handler` | This agent skill provides guidelines on Handler class development that encapsulate business logic in .Net AspNetCore solution using the ports and adapters architecture pattern. |
| `dotnet-dev-http-controller` | This agent skill provides guidelines on HTTP controller development in .Net AspNetCore using the Microsoft.AspNetCore.Mvc package. Guidelines in this skill follow the ports and adapters architecture pattern. |
| `dotnet-test-utils-testdata-builders` | This agent skill provides comprehensive guidelines for implementing TestDataBuilder classes in automated tests for .NET solutions. It defines clear instructions and code patterns for creating builder classes that use the builder pattern to construct, configure, and customize test data objects in a centralized, reusable, and user-friendly way. The skill covers naming conventions, static presets, the generic TestDataBuilder<T> base class, DTO builder patterns, and best practices for consistency and discoverability, supporting efficient and maintainable automated test development. |
| `dotnet-test-utils-testdata-factories` | This agent skill enables the automated generation of TestDataFactory utilities to support TestDataBuilders in .NET projects. TestDataFactories use the factory pattern to provide centralized, user-friendly logic for configuring and generating test data objects, primarily for use in unit, integration, and end-to-end tests. These factories leverage the Bogus library to generate random, realistic data for domain entities. |
| `dotnet-test-utils-testdoubles-fakes` | This skill enables the AI agent to generate TestDoubles, specifically Fakes, to support automated tests (e.g. unit integration tests) in a .NET solution using the ports and adapters (hexagonal) architecture. Fakes are managed in the test fixture and are used in combination with the WebApplicationFactory to replace outgoing ports (interfaces) and provide a reusable, controllable test harness. They are implemented using NSubstitute to mock method behaviors and allow tests to alter or validate interactions. |
| `dotnet-test-utils-validation-methods` | This skill enables AI agents to generate, use, and maintain validation extension methods for automated tests in .NET projects. These methods provide user-friendly, reusable assertions for validating test results, improving test readability, maintainability, and consistency. The skill covers the concept, implementation guidance, and examples for various validation extension types, supporting best practices in test automation. |
| `skill-evals` | This agent skill provides guidelines for evaluating the quality of Copilot agent skills. It covers two evaluation dimensions - skill selection (is the correct skill invoked for a given prompt?) and guardrail compliance (does the generated output follow the skill's instructions and constraints?). Use this skill when creating, running, or reviewing skill evaluation test suites. |
