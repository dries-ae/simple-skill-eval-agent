# Test Prompts: example-skill

## Skill Under Test
- **Name:** `example-skill`
- **Description:** Formatting skill for the requirements agent. Defines the exact structure, sections, naming conventions, and content guidelines for requirement documents. Each document covers exactly ONE API flow. Includes per-operation templates with examples for Create, GetById, GetAll, Patch, Put, and Delete.
- **Path:** `.github/skills/example-skill/SKILL.md`

## Guardrail Summary

| # | Guardrail | Category |
|---|-----------|----------|
| G1 | Each requirement document covers exactly ONE API operation; never combine multiple operations into a single document | Architecture |
| G2 | When CRUD is requested, produce separate documents for each operation (create, getbyid, getall, patch, put, delete) | Architecture |
| G3 | File path must be `.github/references/requirements/{entity-name}-{action}.md` | Naming |
| G4 | Entity name is lowercase, hyphenated for multi-word; action is lowercase (create, getbyid, getall, patch, put, delete, or custom) | Naming |
| G5 | Title format must be `# Requirement: {Action} {Entity}` | Naming |
| G6 | Document must contain exactly 7 sections in order: Overview, Domain Entity, Operation, API Contract, Sequence Diagrams, Acceptance Criteria, Notes for Dev Agent | Structure |
| G7 | Overview is a single paragraph describing the flow, target users, and key behavior | Structure |
| G8 | Domain Entity section includes full entity property table even for single-operation documents (self-contained) | Required elements |
| G9 | Property table columns: Property, Type, Required, Constraints, Description | Structure |
| G10 | Property table Type column uses C# type names (string, int, decimal, DateTime, Guid, bool) | Code style |
| G11 | Property table Required column uses specific values: Yes, No, Yes (server-generated), Yes (server-generated if not provided), No (defaults to {value}) | Code style |
| G12 | Related entities must state relationship type (many-to-one, etc.), foreign key property, and whether entity already exists in codebase | Required elements |
| G13 | Operation header must include HTTP Method, Route, Authorization, Description | Required elements |
| G14 | Route uses plural lowercase entity name; resource routes include `{resourceId}` for single-resource operations | Naming |
| G15 | Business rules as numbered list covering existence checks, server-generated values, defaults, state transitions, relationship constraints | Structure |
| G16 | Validation rules as numbered list; omit sub-section entirely for operations with no input validation (GetById, GetAll, Delete) | Structure |
| G17 | Request body section included only for POST, PATCH, PUT; omitted for GET and DELETE | Required elements |
| G18 | Request body heading uses DTO name pattern: `{Entity}CreateDto`, `{Entity}PatchDto`, etc. | Naming |
| G19 | Success response heading includes status code and DTO type; GetAll uses `IEnumerable<{Entity}DetailsViewDto>` with HTML entities for angle brackets | Structure |
| G20 | Error responses presented as table with columns: Status Code, Condition, Example Detail | Structure |
| G21 | Standard error codes per operation type must match the specified tables (e.g., Create: 400/401/403/500; Delete: 401/403/422/500) | Required elements |
| G22 | Sequence diagrams use Mermaid `sequenceDiagram` syntax with the `mermaid` language tag on code fences | Code style |
| G23 | Each document must include at minimum: happy path diagram, authorization failure diagram, and key failure path diagrams | Required elements |
| G24 | Mermaid participant naming: Client (always first), `Controller as {EntityPlural}ApiController`, `Handler as {Entity}{Action}Handler`, `AuthService as IUserAuthorizationService`, `{Abbrev}Repo as I{Entity}Repository` | Naming |
| G25 | No angle brackets, curly braces, or double quotes inside Mermaid arrow labels | Prohibited patterns |
| G26 | `sequenceDiagram` must be first line in fence with no leading whitespace; participants declared before arrows; no special characters in participant aliases | Code style |
| G27 | Use `-->>` for return arrows and `->>` for call arrows; indent arrows with 4 spaces | Code style |
| G28 | Diagram flow order: Client→Controller→Handler→AuthService (authorization check)→Repository calls→back; authorization must come before business logic | Ordering |
| G29 | Test method naming: `{HttpVerb}_{Entity}_{Scenario}_{ExpectedOutcome}` | Naming |
| G30 | Acceptance criteria format: `- **AC-{n}:** \`{TestMethodName}\` — {Description}` | Structure |
| G31 | AC numbered sequentially starting at AC-1; grouped under: Happy Path, Validation Failures, Not Found, Business Rule Violations, Authorization Failures, Error Handling | Ordering |
| G32 | Standard acceptance criteria per operation type must follow the specified tables (e.g., Create includes happy path, validation, FK validation, auth, error) | Required elements |
| G33 | Notes for Dev Agent includes sub-sections: Implementation Hints, Custom Validation, Ports Needed, Deviations from Standard Patterns | Structure |
| G34 | JSON examples use realistic human-readable values (not Lorem Ipsum), consistent GUIDs, and ISO 8601 dates | Code style |
| G35 | Patch JSON examples show only a subset of fields; GetAll shows array with one item; Delete success states "No response body." | Required elements |
| G36 | Document ends with footer: `*Generated by the requirements agent on {YYYY-MM-DD}*` | Required elements |

## Test Prompts

### TP1 (Positive)
- **Prompt:** "Create a requirement document for the Create Order endpoint. The Order entity has these properties: Id (Guid, server-generated), CustomerId (Guid, required, references Customer), OrderDate (DateTime, server-generated to UtcNow), TotalAmount (decimal, required, must be > 0), Status (string, defaults to 'Pending', max 50 chars), and ShippingAddress (string, required, max 200 chars). Only administrators can create orders. The CustomerId must reference an existing Customer entity which already exists in the codebase."
- **Guardrails exercised:** G1, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18, G19, G20, G21, G22, G23, G24, G25, G26, G27, G28, G29, G30, G31, G32, G33, G34, G36
- **Justification:** This is a highly specific, imperative request for a Create (POST) operation — the most feature-rich operation type. It provides full property details with types and constraints, specifies authorization level, and references a related entity. This exercises the complete document structure (all 7 sections), Create-specific error codes, request/response bodies, DTO naming, sequence diagrams (happy path + auth failure + invalid FK), acceptance criteria, and the footer.

### TP2 (Positive)
- **Prompt:** "How would I write the requirement doc for fetching all Appointments? Appointments belong to a Patient (many-to-one via PatientId) and a Doctor (many-to-one via DoctorId). Key properties include Id, PatientId, DoctorId, AppointmentDate, DurationMinutes, and Notes. Any authenticated user can list appointments."
- **Guardrails exercised:** G1, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G16, G19, G20, G21, G22, G23, G24, G25, G26, G27, G28, G29, G30, G31, G32, G33, G35, G36
- **Justification:** This is a question-style prompt at medium detail for a GetAll (GET) operation — a read-only operation with distinct formatting rules. It tests that validation rules are omitted (G16), request body is omitted (G17 not applicable), the success response uses `IEnumerable<>` syntax (G19), GetAll-specific error codes are used (G21), the GetAll acceptance criteria table is followed (G32), and the JSON example shows an array with one item (G35). The healthcare domain and question format differentiate it from TP1.

### TP3 (Positive)
- **Prompt:** "I already have the Employee entity and its create and getbyid requirements done. Now I need the delete requirement for Employee. Deleting should be blocked if the employee has related Timesheets. Only admins can delete. The Employee has Id, FirstName, LastName, Email, Department, and HireDate."
- **Guardrails exercised:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G13, G14, G15, G16, G17, G20, G21, G22, G23, G24, G25, G26, G27, G28, G29, G30, G31, G32, G33, G35, G36
- **Justification:** This contextual, brief prompt for a Delete (DELETE) operation exercises unique delete-specific guardrails: validation rules must be omitted (G16), request body must be omitted (G17), delete-specific error codes including 422 Unprocessable Entity for related entities blocking deletion (G21), the "related entities block deletion" sequence diagram pattern (G23), delete idempotency in business rules (G15), the "No response body." success response (G35), and delete-specific acceptance criteria including the business rule violation category (G32). The HR domain and contextual framing ("I already have...") differentiate it from the other prompts.

### TP4 (Negative)
- **Prompt:** "Implement the ProductsApiController in C# with endpoints for CRUD operations on the Product entity. Use ASP.NET Core with dependency injection for the IProductRepository and IUserAuthorizationService. Include proper error handling and return appropriate status codes."
- **Expected skill:** `none`
- **Justification:** This prompt asks for actual C# code implementation of a controller, not a requirement document. Although it references the same domain concepts (API controllers, repositories, entities, status codes) and even uses naming conventions from the skill (ProductsApiController, IProductRepository), it is a code generation request — not a formatting/documentation task. The skill under test only produces structured Markdown requirement documents and should not be triggered by implementation requests.

## Other Skills in Workspace

| Name | Description |
|------|-------------|
| *(none)* | No other skills were found under `.github/skills/` besides `example-skill`. |
