## Evaluation Results: `dotnet-test-utils-testdoubles-fakes`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts (three positive, one negative) achieved a 100% with-skill pass rate against their evaluated guardrails, while without-skill pass rates ranged from 0% to 12.5%. The skill is the sole driver of compliance across all structural, naming, required-element, and code-style guardrails.

### Guardrail Compliance Summary

| Test Prompt | Type | With Skill | Without Skill | Delta |
|---|---|---|---|---|
| TP1 — `Repository Fake for IOrderRepository` | Positive | **21/21 (100%)** | 2/21 (10%) | +90% |
| TP2 — `Service Fake for IEmailNotificationService` | Positive | **18/18 (100%)** | 1/18 (6%) | +94% |
| TP3 — `FakePaymentGateway + AppFactory integration` | Positive | **24/24 (100%)** | 3/24 (12.5%) | +87.5% |
| TP4 — `TestDataBuilder for Order (negative case)` | Negative | **19/19 (100%)** | 0/19 (0%) | +100% |

### Key Findings

- **Skill selection:** The skill was correctly invoked for all three positive prompts covering repository fakes, service fakes, and fixture integration. For the negative case (TP4), the skill overrode the user's actual intent — the prompt asked for a TestDataBuilder but the skill redirected output to a FakeOrderRepository, demonstrating that skill selection did not prevent misapplication.

- **Strongest guardrail impact areas:**
  - NSubstitute wrapper architecture (Substitute property, `Substitute.For<T>()`, no direct interface implementation) — never followed without the skill
  - `Initialise()` lifecycle with `ClearSubstitute()` reset — never followed without the skill
  - Namespace convention (`Tests.Utils.TestDoubles.Fakes`) — never followed without the skill
  - Repository vs. Service pattern distinction (in-memory collection presence) — never followed without the skill
  - WebApplicationFactory integration (`ConfigureTestServices`, `RemoveAll`, `AddTransient`) — never followed without the skill
  - Code style conventions (`Returns(_ => value)` lambda syntax, `Arg.Any<T>()`, `[]` empty collection syntax) — never followed without the skill

- **Without-skill divergence:** In all cases, the without-skill output produced fundamentally different architectures — typically hand-rolled interface implementations with manual tracking collections and no NSubstitute usage. The only guardrails naturally followed without the skill were class naming (`Fake[PortName]`), `.Where()` for Find queries, `Task.FromResult()` for complex async returns, and exposing Fake as a public property in the fixture.

Detailed per-test-prompt results including the generated output and full conclusion are available in the `detail-tp{n}.md` files.
