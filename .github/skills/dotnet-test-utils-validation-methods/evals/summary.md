## Evaluation Results: `dotnet-test-utils-validation-methods`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts (three positive, one negative) achieved a 100% with-skill guardrail pass rate, while without-skill pass rates ranged from 0% to 56%, confirming the skill consistently and significantly enforces its prescribed patterns.

### Guardrail Compliance Summary

| Test Prompt | Type | With Skill | Without Skill | Delta |
|---|---|---|---|---|
| TP1 — `Customer entity validation with multiple DTO overloads` | Positive | **12/12 (100%)** | 5/12 (42%) | +58% |
| TP2 — `ValidateConflict method for ProblemDetailsValidation` | Positive | **16/16 (100%)** | 9/16 (56%) | +44% |
| TP3 — `InvoiceDetailsDto validation with related entities` | Positive | **15/15 (100%)** | 8/15 (53%) | +47% |
| TP4 — `TestDataBuilder for Customer (negative case)` | Negative | **11/11 (100%)** | 0/11 (0%) | +100% |

### Key Findings

- **Skill selection:** The skill was correctly invoked for all three positive prompts and produced fully compliant output. For the negative prompt (TP4), the skill overrode the user's intent (TestDataBuilder) and generated a validation extension class instead, demonstrating strong guardrail enforcement but incorrect skill selection — the expected skill was `dotnet-test-utils-testdata-builders`.

- **Strongest guardrail impact areas:**
  - **Naming conventions:** Class naming (`{Type}Validation`), method naming (`ValidateContent`, `Validate{ErrorType}`), namespace pattern (`{ProjectName}.Tests.Utils.Validation`), and parameter naming (`actual`) were consistently enforced only with the skill.
  - **Return type pattern:** The `bool` return type with `return true` for fluent chaining was never produced without the skill (void or entity return types were used instead).
  - **Method chaining and overloading:** The skill consistently produced proper delegation from overloaded methods to base methods, which was absent or incomplete without the skill.
  - **Structural comparison:** Use of `BeEquivalentTo` for matching structures and property-by-property assertions for generated properties was reliably enforced only with the skill.

- **Without-skill divergence:** Common deviations included using `void` return types instead of `bool`, non-standard class names (e.g., `CustomerValidationExtensions`), generic method names (e.g., `Validate` instead of `ValidateContent`), missing namespace project prefix, absent `NotBeNull()` checks, and no method chaining delegation between overloads.

Detailed per-test-prompt results including the generated output and full conclusion are available in the `detail-tp{n}.md` files.
