## Evaluation Results: `dotnet-test-utils-testdata-factories`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts — three positive and one negative — resulted in a SKILL EFFECTIVE verdict. The skill consistently enforces structural, naming, and code style guardrails that are not followed without it, and skill selection is accurate across all cases.

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `Patient factory with presets` | `dotnet-test-utils-testdata-factories` | `dotnet-test-utils-testdata-factories` | ✅ Correct |
| TP2 — `Order factory with Default and Random` | `dotnet-test-utils-testdata-factories` | `dotnet-test-utils-testdata-factories` | ✅ Correct |
| TP3 — `Minimal ProductFactory prompt` | `dotnet-test-utils-testdata-factories` | `dotnet-test-utils-testdata-factories` | ✅ Correct |
| TP4 — `Invoice TestDataBuilder (negative)` | NOT `dotnet-test-utils-testdata-factories` | `dotnet-test-utils-testdata-builders` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `Patient factory with presets` | 17/18 (94%) | **17/18 (94%)** | 4/18 (22%) | +72% |
| TP2 — `Order factory with Default and Random` | 16/16 (100%) | **15/16 (93.75%)** | 5/16 (31.25%) | +62.5% |
| TP3 — `Minimal ProductFactory prompt` | 16/16 (100%) | **15/16 (93.75%)** | 5/13 (38.46%) | +55.29% |
| TP4 — `Invoice TestDataBuilder (negative)` | 10/15 (66.7%) | **13/15 (86.7%)** | 0/15 (0.0%) | +86.7% |

### Key Findings

- **Skill selection:** The skill was correctly triggered for all three positive prompts — including the minimal "Set up a ProductFactory" prompt — and correctly NOT triggered for the negative prompt requesting a TestDataBuilder. The runner reliably distinguishes between factory and builder patterns based on prompt terminology.

- **Natural vs with-skill alignment:** For the three positive cases, natural runs aligned with the with-skill output at 100%, 93.75%, and 93.75% respectively, indicating that when the skill is naturally selected, it produces nearly identical guardrail compliance. The negative case showed 60% alignment, which is expected since the natural run correctly applied the builder skill rather than the factory skill.

- **Strongest guardrail impact areas:**
  - **Structural conventions (G4, G5, G6):** The `Generator` field, `Default` property, and `Random` property pattern is only reliably followed when the skill is active. Without-skill outputs use method-based APIs (`Create()`, `Random()`) instead.
  - **Namespace and directory placement (G2, G15):** The `[ProjectName].Tests.Utils.TestData.Factories` namespace and `TestData/Factories` directory are never followed without the skill.
  - **Code style conventions (G10, G12, G14, G17):** Recognizable GUID patterns, DateTime UTC reconstruction, member ordering, and GUID generation APIs are consistently enforced only by the skill.
  - **Related entity references (G11):** Cross-factory references via `OtherFactory.Default.Id` are uniquely enforced by the skill.

- **Without-skill divergence:** Without the skill, outputs consistently diverge to a `Create()`/method-based API pattern, lack namespaces and directory conventions, use `_faker` instead of `Generator`, omit `Default`/`Random` properties, and use `f.Random.Guid()` instead of `faker.Database.Random.Uuid()`. The without-skill pass rates (0%–38.46%) confirm that most guardrails are not naturally followed by the model without skill guidance.

Detailed per-test-prompt results including all generated outputs and full conclusions are available in the `summary-detail-tp{n}.md` files.
