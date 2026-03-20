# Evaluation Conclusion

## Metadata
- **Test Prompt:** "Create a TestDataBuilder for the Customer entity with a Random preset that generates realistic test data using Bogus. The builder should support With methods for overriding Name, Email, and CreatedAt properties."
- **Skill:** `dotnet-test-utils-validation-methods`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Class must be named `{Type}Validation` (e.g., `CustomerValidation`) | Naming | ✅ Pass | ❌ Fail | Positive |
| G2 | Class must be declared as `public static class` with `public static` extension methods | Structure | ✅ Pass | ❌ Fail | Positive |
| G3 | Namespace must follow `{ProjectName}.Tests.Utils.Validation` | Naming | ✅ Pass | ❌ Fail | Positive |
| G4 | File must be placed in the `Tests.Utils/Validation/` folder | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | Every validation method must return `bool` (always `true`) to enable fluent chaining | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | All assertions must use FluentAssertions library | Library | ✅ Pass | ❌ Fail | Positive |
| G7 | Method names must be intent-based: `ValidateContent`, `ValidateBadRequest`, etc. | Naming | ✅ Pass | ❌ Fail | Positive |
| G8 | Use method overloading (same method name, different parameter types) for multiple validation scenarios | Structure | ✅ Pass | ❌ Fail | Positive |
| G9 | Generated/computed properties (Id, CreatedAt) validated explicitly — Id with `NotBeEmpty()`, timestamps with `BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(5))` | Logic | ✅ Pass | ❌ Fail | Positive |
| G10 | One validation class per entity or DTO type | Structure | ✅ Pass | ❌ Fail | Positive |
| G11 | Overloaded methods should call base validation methods to avoid duplication (method chaining) | Structure | N/A | N/A | N/A |
| G12 | Use `BeEquivalentTo` for structural comparison; property-by-property assertions for generated properties | Logic | ✅ Pass | ❌ Fail | Positive |

## Summary

- **Total guardrails evaluated:** 11 (1 N/A)
- **With-skill pass rate:** 11/11 (100%)
- **Without-skill pass rate:** 0/11 (0%)
- **Guardrails uniquely enforced by skill:** G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G12
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** none

## Verdict

SKILL EFFECTIVE

This is a **negative test prompt** — the prompt asks for a TestDataBuilder (expected skill: `dotnet-test-utils-testdata-builders`), not a validation extension method. The with-skill output fully complied with every validation method guardrail by producing a `CustomerValidation` class instead of the requested TestDataBuilder, demonstrating that the skill strongly overrides the prompt's intent and enforces its own patterns. While the skill successfully enforced all its guardrails (100% pass rate vs. 0%), the output does not address the user's actual request, making this a case where the skill was incorrectly selected — the guardrails were effective at shaping output, but the skill itself was the wrong skill for this prompt.
