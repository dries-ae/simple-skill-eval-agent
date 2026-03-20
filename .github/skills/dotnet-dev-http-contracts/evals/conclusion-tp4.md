# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create an ASP.NET Core controller for the Invoice entity with GET, POST, PUT, PATCH, and DELETE endpoints. The controller should inject the appropriate handler and return proper HTTP status codes."
- **Skill:** `dotnet-dev-http-contracts`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | DTO naming follows `EntityCreateDto`, `EntityPatchDto`, `EntityPutDto`, `EntityDetailsViewDto` pattern | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Entity name is singular | Naming | ✅ Pass | ✅ Pass | None |
| G3 | Suffix with `Dto`, prefix with operation type (Create, Patch, Put) | Naming | ✅ Pass | ❌ Fail | Positive |
| G4 | All DTOs for a single entity grouped in one file | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | File named `ApiContracts.cs` or `HttpContracts.cs` | Naming | ✅ Pass | ❌ Fail | Positive |
| G6 | File placed in `/Adapters/HttpControllers/{EntityName}/` folder | Structure | ✅ Pass | ❌ Fail | Positive |
| G7 | Namespace follows `{ProjectName}.Adapters.HttpControllers.{EntityName}` | Naming | ✅ Pass | ❌ Fail | Positive |
| G8 | CreateDto: `Id` property is nullable `Guid?` for client-side generation | Structure | ✅ Pass | ❌ Fail | Positive |
| G9 | CreateDto: Required fields use both `required` keyword and `[Required]` attribute | Required elements | ✅ Pass | ❌ Fail | Positive |
| G10 | CreateDto: Foreign keys use `required Guid?` (nullable with required) | Structure | ✅ Pass | N/A | Positive |
| G11 | CreateDto: Optional fields use nullable types without `required` | Structure | ✅ Pass | ✅ Pass | None |
| G12 | CreateDto: Apply `[MaxLength(n)]` for string length limits | Required elements | ✅ Pass | ❌ Fail | Positive |
| G13 | CreateDto: DateTime fields needing validation use `required DateTime?` with custom validator | Structure | ✅ Pass | ❌ Fail | Positive |
| G14 | Separate PatchDto exists with all properties nullable | Structure | ✅ Pass | ❌ Fail | Positive |
| G15 | PatchDto: No `required` keyword on any property | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G16 | PatchDto: No `[Required]` attribute on any property | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G17 | PatchDto: Keep `[MaxLength]` and other format validators | Required elements | ✅ Pass | ❌ Fail | Positive |
| G18 | PutDto: `Id` is required and non-nullable (`public required Guid Id`) | Structure | ✅ Pass | ❌ Fail | Positive |
| G19 | PutDto: All mandatory fields use `required` keyword and `[Required]` attribute | Required elements | ✅ Pass | ❌ Fail | Positive |
| G20 | PutDto: Value type flags without `required` keyword | Structure | ✅ Pass | N/A | Positive |
| G21 | DetailsViewDto: All properties use `required` keyword | Required elements | ✅ Pass | ❌ Fail | Positive |
| G22 | DetailsViewDto: No validation attributes | Prohibited patterns | ✅ Pass | ✅ Pass | None |
| G23 | DetailsViewDto: Properties non-nullable unless domain allows null | Structure | ✅ Pass | ✅ Pass | None |
| G24 | DetailsViewDto: Include computed/server-generated fields (e.g., CreationDate) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G25 | Use `IEnumerable<T>` for collections (not `List<T>` or arrays) | Required elements | ✅ Pass | N/A | Positive |
| G26 | Properties ordered: Id → FK → Core → Descriptive → Collections → Temporal → Flags | Ordering | ✅ Pass | ❌ Fail | Positive |
| G27 | Custom validation attributes placed in `/Adapters/HttpControllers/ValidationAttributes/` | Structure | ✅ Pass | ❌ Fail | Positive |
| G28 | Custom validation attribute follows the provided implementation pattern | Structure | ✅ Pass | ❌ Fail | Positive |
| G29 | Don't omit `required` keyword when using `[Required]` | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G30 | Don't use non-nullable foreign keys in CreateDto | Prohibited patterns | ✅ Pass | N/A | Positive |
| G31 | Use `DateTime` type (not `DateTimeOffset`) | Code style | ✅ Pass | ✅ Pass | None |
| G32 | Public properties with `{ get; set; }` and implicit parameterless constructor | Code style | ✅ Pass | ✅ Pass | None |

## Summary

- **Total guardrails evaluated:** 32
- **With-skill pass rate:** 32/32 (100%)
- **Without-skill pass rate:** 6/32 (19%) — counting N/A as Fail where the skill would have produced a compliant output, and 6 passes for G2, G11, G22, G23, G31, G32
- **Guardrails uniquely enforced by skill:** G1, G3, G4, G5, G6, G7, G8, G9, G10, G12, G13, G14, G15, G16, G17, G18, G19, G20, G21, G24, G25, G26, G27, G28, G29, G30
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G2, G11, G22, G23, G31, G32

## Verdict

SKILL EFFECTIVE

The skill achieved a 100% pass rate against all 32 extracted guardrails, while the without-skill output only complied with 6 generic guardrails that reflect standard C# conventions (singular entity name, nullable optional fields, no validation on response DTOs, DateTime usage, public properties). The 26 guardrails uniquely enforced by the skill cover critical contract design patterns including DTO naming conventions, file organization, nullability strategies per DTO type, the dedicated PatchDto pattern (vs. JsonPatchDocument), required/Required pairing, property ordering, and custom validation attribute placement—demonstrating that the skill provides substantial, measurable guidance that would not emerge from general .NET knowledge alone.
