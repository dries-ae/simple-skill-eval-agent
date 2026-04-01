## Evaluation Results: `dotnet-test-utils-testdoubles-fakes`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts (three positive, one negative) returned a SKILL EFFECTIVE verdict. The skill was correctly selected in every positive case and correctly not selected for the negative case, achieving 100% selection accuracy. With-skill guardrail compliance ranged from 94–100% on positive prompts, dramatically outperforming without-skill outputs (12.5–40%).

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `Create FakeOrderRepository for IOrderRepository` | `dotnet-test-utils-testdoubles-fakes` | `dotnet-test-utils-testdoubles-fakes` | ✅ Correct |
| TP2 — `Set up Fake for INotificationService` | `dotnet-test-utils-testdoubles-fakes` | `dotnet-test-utils-testdoubles-fakes` | ✅ Correct |
| TP3 — `Add fake for employee repository` | `dotnet-test-utils-testdoubles-fakes` | `dotnet-test-utils-testdoubles-fakes` | ✅ Correct |
| TP4 — `Write TestDataBuilder for Order entity` | NOT `dotnet-test-utils-testdoubles-fakes` | `dotnet-test-utils-testdata-builders` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `Create FakeOrderRepository for IOrderRepository` | 16/17 (94%) | **16/17 (94%)** | 6/15 (40%) | +54% |
| TP2 — `Set up Fake for INotificationService` | 14/14 (100%) | **14/14 (100%)** | 4/14 (29%) | +71% |
| TP3 — `Add fake for employee repository` | 17/17 (100%) | **17/17 (100%)** | 2/16 (12.5%) | +87.5% |
| TP4 — `Write TestDataBuilder for Order entity` | 0/0 (N/A) | **17/18 (94.4%)** | 0/0 (N/A) | N/A |

### Key Findings

- **Skill selection:** The skill achieved perfect selection accuracy (4/4). All three positive prompts — spanning explicit repository fakes, service fakes, and contextual fixture-integration requests — were correctly routed to the fakes skill. The negative prompt (TestDataBuilder request) was correctly routed to `dotnet-test-utils-testdata-builders`, demonstrating clear boundary separation between neighboring skills.

- **Natural vs with-skill alignment:** Natural and with-skill outputs were 100% aligned on all three positive prompts, indicating that when the skill is correctly selected, the natural pipeline produces outputs fully consistent with the skill's guardrails.

- **Strongest guardrail impact areas:**
  - **NSubstitute `Substitute` property pattern (G2):** Without-skill outputs consistently used direct interface implementation or named the property `Instance` instead of the required `Substitute`.
  - **`Initialise()` method with `ClearSubstitute()` (G5, G7, G8):** Without-skill outputs either lacked an `Initialise()` method entirely or used ad-hoc reset mechanisms like `ClearReceivedCalls()`.
  - **Default behavior setup via `.Returns()` in `Initialise()` (G9):** Without-skill outputs set up behaviors inline in constructors or relied on per-test setup methods.
  - **Namespace convention (G19):** Without-skill outputs consistently used shortened namespace paths (e.g., `Tests.Fakes`) instead of the required `Tests.Utils.TestDoubles.Fakes` structure.
  - **`Given()` and `Get()` helper methods (G14):** Without-skill outputs provided alternative helper names (`Seed`, `Contains`) or per-method setup/verify methods instead of the standardized helpers.

- **Without-skill divergence:** Without-skill outputs diverged fundamentally from the expected pattern across all positive prompts. Common deviations included direct interface implementation instead of NSubstitute wrapping, missing `Initialise()` lifecycle methods, incorrect namespace structures, verbose per-method setup/verify helpers instead of the lean `Given`/`Get` pattern, and use of `Returns(value)` instead of the preferred `Returns(_ => value)` lambda syntax. Compliance ranged from 12.5% to 40%.

Detailed per-test-prompt results including full guardrail assessments and generated outputs are available in the `conclusion-tp{n}.md` files.
