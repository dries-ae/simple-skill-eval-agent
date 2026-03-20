## Evaluation Results: `dotnet-test-utils-testdata-builders`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts (three positive, one negative) achieved a 100% with-skill pass rate, while without-skill compliance ranged from 0% to 17%. The skill consistently and decisively enforces its guardrails across domain entity builders, DTO builders, complex aggregation builders, and cross-skill boundary scenarios.

### Guardrail Compliance Summary

| Test Prompt | Type | With Skill | Without Skill | Delta |
|---|---|---|---|---|
| TP1 — `Invoice domain entity builder` | Positive | **15/15 (100%)** | 1/15 (7%) | +93% |
| TP2 — `OrderCreateDto builder + TestDataBuilder<T>` | Positive | **18/18 (100%)** | 3/18 (17%) | +83% |
| TP3 — `ProjectSummaryDto with missing factory` | Positive | **18/18 (100%)** | 2/18 (11%) | +89% |
| TP4 — `Customer factory (negative case)` | Negative | **18/18 (100%)** | 0/18 (0%) | +100% |

### Key Findings

- **Skill selection:** The skill was correctly invoked for all three positive test prompts targeting builder generation. For the negative case (TP4), which explicitly asked for a TestDataFactory, the with-skill output correctly recognized the boundary and produced a compliant builder while delegating factory generation to the `dotnet-test-utils-testdata-factories` skill, demonstrating strong cross-skill awareness.

- **Strongest guardrail impact areas:**
  - Static class structure with static properties returning `TestDataBuilder<T>` — without the skill, all outputs used instance-based builder patterns
  - Factory delegation pattern (`Default`/`Random` presets delegating to `{Entity}Factory`) — never followed without the skill
  - Generic `With(Action<T>)` method instead of per-property `WithXxx()` methods — without the skill, all outputs used per-property setters
  - Deep copy via JSON serialization in `TestDataBuilder<T>` constructor — never produced without the skill
  - `From()` method accepting domain entities — consistently absent without the skill
  - Missing factory auto-generation via the `dotnet-test-utils-testdata-factories` skill (G13) — only enforced with the skill

- **Without-skill divergence:** Without the skill, the LLM consistently produced conventional instance-based builder patterns with per-property setter methods, inline default values, no factory dependency, and no use of the generic `TestDataBuilder<T>` class. The only guardrails occasionally followed without the skill were basic naming conventions (e.g., `InvoiceBuilder`, `OrderCreateDtoBuilder`) and the presence of a `Build()` method.

Detailed per-test-prompt results including the generated output and full conclusion are available in the `detail-tp{n}.md` files.
