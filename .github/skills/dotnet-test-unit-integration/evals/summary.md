## Evaluation Results: `dotnet-test-unit-integration`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts (three positive, one negative) confirmed the skill is effective. The skill was correctly selected in every case, and guardrail compliance with the skill (91.7%–100%) vastly exceeded compliance without it (13.6%–16.7%), demonstrating the skill's critical role in enforcing the project's unit integration test conventions.

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `Patient POST create endpoint` | `dotnet-test-unit-integration` | `dotnet-test-unit-integration` | ✅ Correct |
| TP2 — `Appointment GET by ID and GET all` | `dotnet-test-unit-integration` | `dotnet-test-unit-integration` | ✅ Correct |
| TP3 — `Invoice PATCH endpoint (brief)` | `dotnet-test-unit-integration` | `dotnet-test-unit-integration` | ✅ Correct |
| TP4 — `FakeInvoiceRepository creation` | NOT `dotnet-test-unit-integration` | `dotnet-test-utils-testdoubles-fakes` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `Patient POST create endpoint` | 22/22 (100%) | **22/22 (100%)** | 3/22 (13.6%) | +86.4% |
| TP2 — `Appointment GET by ID and GET all` | 21/22 (95.5%) | **21/22 (95.5%)** | 3/22 (13.6%) | +81.9% |
| TP3 — `Invoice PATCH endpoint (brief)` | 23/24 (95.8%) | **22/24 (91.7%)** | 4/24 (16.7%) | +75.0% |
| TP4 — `FakeInvoiceRepository creation` | N/A | **N/A** | N/A | N/A |

### Key Findings

- **Skill selection:** Perfect accuracy across all cases. The skill was correctly triggered for all three positive prompts (explicit test class requests) and correctly NOT triggered for the negative prompt (Fake class generation), which was routed to `dotnet-test-utils-testdoubles-fakes` instead.

- **Natural vs with-skill alignment:** Very high — 100% for TP1 and TP2, 95.8% for TP3. The natural run (where the skill is selected automatically) produces output nearly identical in compliance to the forced with-skill run, confirming that skill selection reliably activates the full set of guardrails.

- **Strongest guardrail impact areas:**
  - **Naming conventions (G1–G3):** File paths, class names, and method names consistently follow the prescribed patterns only with the skill active.
  - **Test infrastructure (G4–G7, G9, G23):** ApiFixture, RequestHelper, Fake initialization, and auth control patterns are never followed without the skill.
  - **Test data patterns (G11, G13):** TestDataBuilders with `.Random`/`.With()` and `Fake.Given()` pre-population are exclusively skill-enforced.
  - **Assertion conventions (G12, G14):** Validation extension methods and NSubstitute interaction verification are almost never used without the skill.
  - **NSubstitute patterns (G21):** Proper `.Substitute` property access and argument matching conventions require the skill.

- **Without-skill divergence:** Without the skill, outputs consistently default to generic xUnit patterns — `IClassFixture<WebApplicationFactory>`, direct `HttpClient` usage, inline test data, raw FluentAssertions, no Fake infrastructure, and non-standard naming. Only basic patterns (AAA comments, auth scenarios, `[Fact]`/`async Task`) are sometimes followed without the skill.

Detailed per-test-prompt results including full guardrail assessments and skill selection details are available in the `summary-detail-tp{n}.md` files.
