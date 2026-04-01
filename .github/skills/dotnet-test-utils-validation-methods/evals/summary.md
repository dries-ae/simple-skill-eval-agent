## Evaluation Results: `dotnet-test-utils-validation-methods`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts returned a SKILL EFFECTIVE verdict. The skill was correctly selected in every case — including the negative prompt — and consistently enforced critical naming, structural, and code-style guardrails that the model does not follow on its own.

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `Order entity validation class` | `dotnet-test-utils-validation-methods` | `dotnet-test-utils-validation-methods` | ✅ Correct |
| TP2 — `ProblemDetails error response validation` | `dotnet-test-utils-validation-methods` | `dotnet-test-utils-validation-methods` | ✅ Correct |
| TP3 — `Employee and DepartmentDetailsDto validation` | `dotnet-test-utils-validation-methods` | `dotnet-test-utils-validation-methods` | ✅ Correct |
| TP4 — `TestDataBuilder for Order (negative)` | NOT `dotnet-test-utils-validation-methods` | `dotnet-test-utils-testdata-builders` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `Order entity validation class` | 12/12 (100%) | **12/12 (100%)** | 9/12 (75%) | +25% |
| TP2 — `ProblemDetails error response validation` | 9/10 (90%) | **10/10 (100%)** | 3/10 (30%) | +70% |
| TP3 — `Employee and DepartmentDetailsDto validation` | 13/13 (100%) | **12/13 (92%)** | 5/13 (38%) | +54% |
| TP4 — `TestDataBuilder for Order (negative)` | 0/0 (N/A) | **11/11 (100%)** | 0/0 (N/A) | N/A |

### Key Findings

- **Skill selection:** The skill achieved perfect selection accuracy (4/4). All three positive prompts correctly triggered `dotnet-test-utils-validation-methods`, and the negative prompt correctly triggered `dotnet-test-utils-testdata-builders` instead, demonstrating clear boundary separation between neighboring skills in the same .NET test utilities domain.

- **Natural vs with-skill alignment:** Natural runs aligned closely with with-skill outputs — 100% for TP1, 90% for TP2, and 92% for TP3. The skill was naturally selected in all positive cases, and the natural output largely followed skill conventions even before explicit skill application.

- **Strongest guardrail impact areas:**
  - G1 (class naming `{Type}Validation` pattern) — violated without skill in all three positive prompts; the model defaults to appending `Extensions` suffix
  - G4 (return `bool` / `return true`) — violated without skill in all three positive prompts; the model defaults to `void` or entity return types
  - G9 (intent-based method names like `ValidateContent`, `Validate{ErrorType}`) — violated without skill in TP2 and TP3; the model defaults to `ShouldHave*` or `ShouldBe*` naming
  - G5/G6 (namespace and folder conventions) — violated without skill in TP2 and TP3; the model omits the `.Utils` segment
  - G12 (method chaining between overloads) — violated without skill in TP2; the model uses optional parameters with `if` branching instead

- **Without-skill divergence:** Without the skill, the model consistently deviates on naming conventions (appending `Extensions`, using `ShouldHave*` names), structural patterns (returning `void` instead of `bool`), namespace placement (missing `.Utils` segment), and code-style patterns (property-by-property assertions instead of `BeEquivalentTo`, optional parameters instead of method overloading). The only guardrail violated despite the skill was G14 (partial vs exact collection matching) in TP3.

Detailed per-test-prompt results including full guardrail assessments and generated outputs are available in the `conclusion-tp{n}.md` files.
