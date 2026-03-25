## Evaluation Results: `dotnet-test-utils-testdoubles-fakes`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts — three positive and one negative — produced a SKILL EFFECTIVE verdict. The skill was correctly selected for every positive prompt and correctly not selected for the negative prompt, achieving 100% skill selection accuracy. With-skill outputs consistently passed the vast majority of guardrails while without-skill outputs diverged fundamentally, producing hand-rolled fakes instead of the required NSubstitute-based pattern.

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `FakeOrderRepository (detailed CRUD)` | `dotnet-test-utils-testdoubles-fakes` | `dotnet-test-utils-testdoubles-fakes` | ✅ Correct |
| TP2 — `FakeNotificationService (service + WAF)` | `dotnet-test-utils-testdoubles-fakes` | `dotnet-test-utils-testdoubles-fakes` | ✅ Correct |
| TP3 — `FakeLeaveRequestRepository (vague CRUD)` | `dotnet-test-utils-testdoubles-fakes` | `dotnet-test-utils-testdoubles-fakes` | ✅ Correct |
| TP4 — `Order builder class (negative)` | NOT `dotnet-test-utils-testdoubles-fakes` | `dotnet-test-utils-testdata-builders` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `FakeOrderRepository (detailed CRUD)` | 18/20 (90%) | **18/20 (90%)** | 6/19 (32%) | +58% |
| TP2 — `FakeNotificationService (service + WAF)` | 15/15 (100%) | **15/15 (100%)** | 2/15 (13%) | +87% |
| TP3 — `FakeLeaveRequestRepository (vague CRUD)` | 21/21 (100%) | **21/21 (100%)** | 4/19 (21.1%) | +78.9% |
| TP4 — `Order builder class (negative)` | N/A | **20/21 (95.2%)** | N/A | N/A |

### Key Findings

- **Skill selection:** The skill was correctly triggered for all three positive prompts — including TP3 which was intentionally vague — and correctly rejected for the negative prompt (TP4), which was routed to `dotnet-test-utils-testdata-builders` instead. Selection accuracy is 100%.

- **Natural vs with-skill alignment:** For all three positive test prompts, the natural and with-skill outputs achieved identical guardrail compliance (100% alignment). This demonstrates that when the skill is correctly selected in the natural run, the output quality matches the forced-skill baseline perfectly.

- **Strongest guardrail impact areas:**
  - **NSubstitute architecture (G3, G6, G7, G8, G9):** Without-skill outputs consistently produced hand-rolled fakes implementing the interface directly, rather than wrapping an NSubstitute proxy. The skill enforced the Substitute property, `Initialise()` method, `ClearSubstitute()`, and `.Returns()` behavior setup in every positive case.
  - **Naming and namespace conventions (G2):** Without-skill outputs used simplified namespaces (e.g., `Tests.Fakes` or `Tests.TestDoubles`) instead of the required `Tests.Utils.TestDoubles.Fakes` path.
  - **Repository helpers (G10, G11):** `Given()` and `Get()` helper methods were consistently absent without the skill, replaced by `Seed()` or other non-standard methods.
  - **Verification patterns (G22, G23):** Without the NSubstitute proxy, override and verification patterns (`Received`, `DidNotReceive`, `Arg.Is`) were unavailable.

- **Without-skill divergence:** All three without-skill positive outputs took a fundamentally different architectural approach — implementing the port interface directly as a hand-rolled fake class instead of using NSubstitute to wrap a substitute proxy. This resulted in pass rates of 32%, 13%, and 21.1% respectively, demonstrating that the skill is essential for enforcing the project's NSubstitute-based fake pattern.

Detailed per-test-prompt results including all generated outputs and full conclusions are available in the `summary-detail-tp{n}.md` files.
