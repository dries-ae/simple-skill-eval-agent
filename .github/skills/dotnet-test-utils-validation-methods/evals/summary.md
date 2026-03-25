## Evaluation Results: `dotnet-test-utils-validation-methods`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts (three positive, one negative) resulted in a SKILL EFFECTIVE verdict. The skill was correctly selected for all positive prompts and correctly not selected for the negative prompt. With-skill outputs achieved near-perfect guardrail compliance, while without-skill outputs consistently failed naming, return-type, and structural conventions.

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `Invoice validation` | `dotnet-test-utils-validation-methods` | `dotnet-test-utils-validation-methods` | ✅ Correct |
| TP2 — `ProblemDetails validation` | `dotnet-test-utils-validation-methods` | `dotnet-test-utils-validation-methods` | ✅ Correct |
| TP3 — `AppointmentDetailsDto validation` | `dotnet-test-utils-validation-methods` | `dotnet-test-utils-validation-methods` | ✅ Correct |
| TP4 — `TestDataBuilder (negative)` | NOT `dotnet-test-utils-validation-methods` | `dotnet-test-utils-testdata-builders` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `Invoice validation` | 12/12 (100%) | **12/12 (100%)** | 7/12 (58.3%) | +41.7% |
| TP2 — `ProblemDetails validation` | 11/11 (100%) | **11/11 (100%)** | 5/11 (45.5%) | +54.5% |
| TP3 — `AppointmentDetailsDto validation` | 11/11 (100%) | **11/11 (100%)** | 5/11 (45.5%) | +54.5% |
| TP4 — `TestDataBuilder (negative)` | 0/0 (N/A) | **13/14 (93%)** | 0/0 (N/A) | N/A |

### Key Findings

- **Skill selection:** The skill was correctly triggered for all three positive prompts and correctly avoided for the negative prompt (builder request). The 100% selection accuracy demonstrates clear skill boundaries — validation method requests are reliably distinguished from related test utility patterns (builders, factories, fakes).

- **Natural vs with-skill alignment:** All three positive test prompts achieved 100% alignment between natural and with-skill outputs. This confirms that when the skill is naturally selected, the outputs fully adhere to all applicable guardrails with no degradation compared to forced application.

- **Strongest guardrail impact areas:**
  - **Naming conventions (G1, G2):** Without the skill, classes are named `*Extensions` or `*Assertions`, and methods use `ShouldMatch*` / `ShouldBe*` instead of `{Type}Validation` and `ValidateContent` / `Validate{ErrorType}`.
  - **Return type pattern (G6):** Without the skill, methods return `void` or `async Task` instead of `bool` (returning `true`) for fluent chaining.
  - **Method overloading (G8):** Without the skill, different validation scenarios use distinct method names rather than overloading a single method name with different parameter types.
  - **Overload delegation (G14):** Without the skill, overloads duplicate assertion logic instead of delegating to base overloads.

- **Without-skill divergence:** The without-skill outputs consistently diverged on the same guardrails across all positive prompts: class naming (G1), method naming (G2), bool return type (G6), and method overloading (G8). Additionally, namespace (G4) and file placement (G5) conventions were missed in TP2 and TP3, and overload chaining (G14) was violated in TP2 and TP3. The without-skill pass rates ranged from 45.5% to 58.3%, versus 100% with the skill.

Detailed per-test-prompt results including all generated outputs and full conclusions are available in the `summary-detail-tp{n}.md` files.
