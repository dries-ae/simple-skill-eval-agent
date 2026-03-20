## Evaluation Results: `dotnet-test-utils-testdata-factories`

**Overall verdict: SKILL EFFECTIVE**

All 4 test prompts received a **SKILL EFFECTIVE** rating with **100% guardrail compliance** when the skill was applied.

### Guardrail Compliance Summary

| Test Prompt | Type | With Skill | Without Skill | Delta |
|---|---|---|---|---|
| TP1 — `Order` factory (FK, enum, DateTime) | Positive | **20/20 (100%)** | 4/16 (25%) | +75% |
| TP2 — `Appointment` factory (named variant, collections) | Positive | **18/18 (100%)** | 8/18 (44%) | +56% |
| TP3 — `Product` factory (namespace/placement focus) | Positive | **28/28 (100%)** | 8/28 (29%) | +71% |
| TP4 — `Invoice` builder (negative — should trigger builders skill) | Negative | **22/22 (100%)** | 0/22 (0%) | +100% |

### Key Findings

- **Skill selection:** The 3 positive prompts correctly trigger this skill. The negative prompt (TP4) asked for a TestData*Builder* — the skill overrode the user's intent and produced a factory instead, achieving 100% factory guardrail compliance but ignoring that this should have been routed to `dotnet-test-utils-testdata-builders`.

- **Strongest guardrail impact areas:**
  - **Structure** — `Faker<T> Generator` field + `Default`/`Random` properties pattern was never produced without the skill
  - **DateTime UTC handling** — date component extraction with `DateTimeKind.Utc` reconstruction
  - **GUID formatting** — `new Guid("11111111-aaaa-aaaa-aaaa-...")` recognizable patterns
  - **Foreign key references** — `CustomerFactory.Default.Id` cross-factory linking
  - **Member ordering** — Generator -> Default -> named variants -> Random

- **Without-skill divergence:** Without the skill, outputs consistently used method-based patterns (`Create()`, `CreateMany()`) or inline Faker usage, non-standard naming, and missed conventions around UTC handling, deterministic defaults, and empty collection defaults.

All evaluation artifacts are in evals.

Made changes.