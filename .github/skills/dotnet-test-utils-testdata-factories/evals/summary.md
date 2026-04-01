## Evaluation Results: `dotnet-test-utils-testdata-factories`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts — including three positive cases and one negative case — returned a verdict of SKILL EFFECTIVE. The skill was correctly selected in every case, and with-skill compliance consistently exceeded without-skill compliance by significant margins.

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `MedicalRecord factory` | `dotnet-test-utils-testdata-factories` | `dotnet-test-utils-testdata-factories` | ✅ Correct |
| TP2 — `OrderFactory with Admin/Guest presets` | `dotnet-test-utils-testdata-factories` | `dotnet-test-utils-testdata-factories` | ✅ Correct |
| TP3 — `Employee factory (vague prompt)` | `dotnet-test-utils-testdata-factories` | `dotnet-test-utils-testdata-factories` | ✅ Correct |
| TP4 — `TestDataBuilder for Invoice` | NOT `dotnet-test-utils-testdata-factories` | `dotnet-test-utils-testdata-builders` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `MedicalRecord factory` | 21/21 (100%) | **21/21 (100%)** | 8/16 (50%) | +50% |
| TP2 — `OrderFactory with Admin/Guest presets` | 20/20 (100%) | **20/20 (100%)** | 5/20 (25%) | +75% |
| TP3 — `Employee factory (vague prompt)` | 18/19 (94.7%) | **18/19 (94.7%)** | 7/16 (43.8%) | +50.9% |
| TP4 — `TestDataBuilder for Invoice` | 11/16 (68.8%) | **20/20 (100.0%)** | 0/0 (N/A) | N/A |

### Key Findings

- **Skill selection:** The skill was correctly triggered for all three positive prompts — including a deliberately vague one ("Set up a factory for Employee") — and correctly not triggered for the negative prompt requesting a TestDataBuilder. The keyword "factory" in the skill description proved a reliable discriminator.

- **Natural vs with-skill alignment:** TP1, TP2, and TP3 all showed 100% alignment between the natural and with-skill outputs, indicating that when the skill is naturally selected, it produces output fully consistent with explicit skill application. TP4 showed 60.9% alignment, which is expected since the natural run correctly produced builder-pattern code rather than factory-pattern code.

- **Strongest guardrail impact areas:**
  - **Structural pattern (G5, G6, G7):** Without the skill, outputs consistently used `Create()` methods and `_faker` field naming instead of the required `Generator` field, `Default` static property, and `Random` static property pattern.
  - **Namespace convention (G2) and directory placement (G23):** Without the skill, outputs used ad-hoc namespaces (e.g., `Tests.TestUtils.Factories`, `Tests.TestData`) instead of the required `Tests.Utils.TestData.Factories` pattern.
  - **DateTime UTC handling (G17):** Without the skill, DateTime values were generated directly via `faker.Date.Past()` without extracting components and reconstructing with `DateTimeKind.Utc`.
  - **GUID generation method (G16):** Without the skill, outputs used `f.Random.Guid()` instead of the required `faker.Database.Random.Uuid()` or `Guid.NewGuid()`.

- **Without-skill divergence:** All three positive without-skill outputs adopted a parameterized `Create()` method pattern with optional overrides, which fundamentally diverges from the skill's static property-based factory pattern. This resulted in without-skill pass rates of 25%–50%, compared to 94.7%–100% with the skill applied.

Detailed per-test-prompt results including full guardrail assessments and generated outputs are available in the `conclusion-tp{n}.md` files.
