## Evaluation Results: `dotnet-test-utils-testdata-builders`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts — three positive and one negative — resulted in a SKILL EFFECTIVE verdict. The skill was correctly selected for all builder-related prompts and correctly not selected for the factory-oriented negative prompt. Guardrail compliance with the skill active ranged from 80% to 100%, while without the skill it dropped to 7–12.5%, demonstrating decisive value.

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `Invoice domain + DTO builder` | `dotnet-test-utils-testdata-builders` | `dotnet-test-utils-testdata-builders` | ✅ Correct |
| TP2 — `Appointment builder + complex DTO with params` | `dotnet-test-utils-testdata-builders` | `dotnet-test-utils-testdata-builders` | ✅ Correct |
| TP3 — `Employee builder, missing factory` | `dotnet-test-utils-testdata-builders` | `dotnet-test-utils-testdata-builders` | ✅ Correct |
| TP4 — `Product TestDataFactory with Bogus` | NOT `dotnet-test-utils-testdata-builders` | `dotnet-test-utils-testdata-factories` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `Invoice domain + DTO builder` | 13/13 (100%) | **16/16 (100%)** | 2/16 (12.5%) | +87.5% |
| TP2 — `Appointment builder + complex DTO with params` | 17/17 (100%) | **17/17 (100%)** | 2/17 (11.8%) | +88.2% |
| TP3 — `Employee builder, missing factory` | 12/15 (80%) | **12/15 (80%)** | 1/15 (7%) | +73% |
| TP4 — `Product TestDataFactory with Bogus` | 0/0 (N/A) | **15/15 (100%)** | 0/0 (N/A) | N/A |

### Key Findings

- **Skill selection:** The skill was correctly triggered for all three positive prompts (explicit "builder" terminology) and correctly not triggered for the negative prompt (factory request with Bogus). Selection accuracy was 100%, indicating well-calibrated skill descriptions and clear domain boundaries between the builders and factories skills.

- **Natural vs with-skill alignment:** TP2 and TP3 show 100% alignment between natural and with-skill outputs, while TP1 shows 83% alignment (G13–G15 were N/A in natural but Pass in with-skill because the natural run did not scaffold the `TestDataBuilder<T>` base class). TP4 shows 0% alignment as expected for a negative test case. When the skill is naturally triggered, it produces outputs very close to the forced with-skill baseline.

- **Strongest guardrail impact areas:**
  - **Static class architecture (G5, G6):** Without the skill, the model produces instance-based builders instead of the required static classes with `TestDataBuilder<T>` return types.
  - **Factory delegation (G7):** Without the skill, builders use hardcoded default values instead of delegating to TestDataFactory classes.
  - **`TestDataBuilder<T>` base class (G12–G15):** The generic base class with JSON deep copy, `With(Action<T>)`, and `Build()` is never produced without the skill.
  - **Namespace and folder conventions (G1, G2):** Without the skill, builders are placed in flat `Tests.Builders` namespaces instead of the required `Tests.Utils.TestData.Builders` structure.
  - **`From()` method and presets (G8, G9):** Without the skill, `From()` methods are missing or incorrectly named, and `Random` presets are absent.

- **Without-skill divergence:** Without the skill, the model consistently produces a conventional instance-based builder pattern — non-static classes with per-property `WithX()` methods, hardcoded defaults, no factory delegation, no `TestDataBuilder<T>` base class, and flat namespace structures. Only basic naming conventions (G3, G4) are followed reliably without the skill.

Detailed per-test-prompt results including all generated outputs and full conclusions are available in the `summary-detail-tp{n}.md` files.
