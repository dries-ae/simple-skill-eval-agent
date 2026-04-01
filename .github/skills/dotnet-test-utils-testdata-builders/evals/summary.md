## Evaluation Results: `dotnet-test-utils-testdata-builders`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts — three positive and one negative — produced a SKILL EFFECTIVE verdict. The skill consistently enforces the project's TestDataBuilder conventions (static classes, `TestDataBuilder<T>` base class, factory delegation, presets, correct namespace/folder) that are entirely absent without the skill, while also correctly declining activation for factory-domain prompts.

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `Appointment entity + DTO builder` | `dotnet-test-utils-testdata-builders` | `dotnet-test-utils-testdata-builders` | ✅ Correct |
| TP2 — `Invoice entity + complex DTO builder` | `dotnet-test-utils-testdata-builders` | `dotnet-test-utils-testdata-builders` | ✅ Correct |
| TP3 — `Employee builder (minimal prompt)` | `dotnet-test-utils-testdata-builders` | `dotnet-test-utils-testdata-builders` | ✅ Correct |
| TP4 — `Product TestDataFactory (negative)` | NOT `dotnet-test-utils-testdata-builders` | `dotnet-test-utils-testdata-factories` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `Appointment entity + DTO builder` | 14/14 (100%) | **14/14 (100%)** | 2/14 (14%) | +86% |
| TP2 — `Invoice entity + complex DTO builder` | 19/19 (100%) | **19/19 (100%)** | 2/19 (10.5%) | +89.5% |
| TP3 — `Employee builder (minimal prompt)` | 13/14 (92.9%) | **13/14 (92.9%)** | 1/14 (7.1%) | +85.8% |
| TP4 — `Product TestDataFactory (negative)` | 0/0 (N/A) | **15/15 (100%)** | 0/0 (N/A) | N/A |

### Key Findings

- **Skill selection:** The skill achieved 100% selection accuracy across all four test prompts. It was correctly triggered for all three positive prompts — including a minimal prompt ("Add a TestDataBuilder for Employee") — and correctly not triggered for the negative prompt that asked for a TestDataFactory, which was correctly routed to the `dotnet-test-utils-testdata-factories` skill instead.

- **Natural vs with-skill alignment:** For the three positive prompts, the natural run produced output identical in guardrail compliance to the with-skill run (100% alignment on TP1, TP2, and TP3). This indicates the skill is reliably activated through natural selection and produces the same quality as explicit skill invocation. The negative prompt (TP4) showed 21% alignment, which is expected since the natural run correctly produced factory code rather than builder code.

- **Strongest guardrail impact areas:**
  - **Structure (G4, G5, G6):** Static class design, `TestDataBuilder<T>` base class usage, and static preset properties were never followed without the skill.
  - **Factory delegation (G7):** Without-skill outputs consistently built test data inline with hardcoded values instead of delegating to TestDataFactory classes.
  - **Required elements (G8, G9, G10, G11):** `From` methods, DTO property mapping, and `Default`/`Random` presets were consistently missing or incorrectly implemented without the skill.
  - **Architecture (G3, G15):** Correct namespace and folder placement were never achieved without the skill.
  - **Code style (G17, G18):** Expression-bodied properties and non-instantiable static classes were only produced with the skill active.

- **Without-skill divergence:** Without the skill, outputs consistently defaulted to a traditional mutable-field builder pattern — non-static classes with instance constructors, individual `With*` methods, hardcoded inline values, and no `TestDataBuilder<T>` base class. Only naming guardrails (G1, G2) were occasionally followed, as these reflect general .NET naming conventions rather than project-specific patterns. The without-skill pass rate ranged from 7.1% to 14% across positive prompts, confirming the skill's critical role in enforcing the project's builder architecture.

Detailed per-test-prompt results including full guardrail assessments and generated outputs are available in the `conclusion-tp{n}.md` files.
