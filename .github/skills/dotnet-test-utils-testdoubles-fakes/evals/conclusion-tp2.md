# Evaluation Conclusion

## Metadata
- **Test Prompt:** "How would I set up a fake for our INotificationService interface so I can use it in unit integration tests? The service has two methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateRecipientAsync(string email) which returns Task<bool>. We're using ports and adapters in our HealthCare.Api project and I need this to plug into our existing AppFactory that extends WebApplicationFactory."
- **Skill:** `dotnet-test-utils-testdoubles-fakes`
- **Test case type:** Positive

## Skill Selection Assessment

- **Skill selected in natural run:** `dotnet-test-utils-testdoubles-fakes`
- **Expected selection:** `dotnet-test-utils-testdoubles-fakes`
- **Selection result:** ✅ Correct
- **Selection reasoning:** The prompt contains multiple strong signal terms that directly match the skill description: "fake", "INotificationService interface", "unit integration tests", "ports and adapters", and "WebApplicationFactory". The natural runner correctly identified these as mapping to the test doubles/fakes skill rather than any other skill in the workspace.

## Guardrail Assessment

| # | Guardrail | Category | Natural | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|---------|------------|---------------|--------------|
| G1 | Class named `Fake[PortName]` | Naming | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G2 | Namespace `[Namespace].Tests.Utils.TestDoubles.Fakes` | Naming | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G3 | Expose `Substitute` property typed as port interface | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G4 | Repository fakes: in-memory `List<T>` collection | Structure | N/A | N/A | N/A | N/A |
| G5 | Service fakes: NO in-memory collections | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G6 | Constructor: init via `Substitute.For<T>()` and call `Initialise()` | Structure | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G7 | `using NSubstitute;` and `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G8 | `Initialise()` with `ClearSubstitute()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G9 | Default behaviors in `Initialise()` via `.Returns()` | Required elements | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G10 | Repository fakes: `Given()` helper | Required elements | N/A | N/A | N/A | N/A |
| G11 | Repository fakes: `Get(Guid)` helper | Required elements | N/A | N/A | N/A | N/A |
| G12 | Mutating methods update collection | Code style | N/A | N/A | N/A | N/A |
| G13 | `Arg.Any<T>()` for argument matching | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G14 | `x.Arg<T>()` for argument extraction | Code style | N/A | N/A | N/A | N/A |
| G15 | LINQ queries on in-memory collection | Code style | N/A | N/A | N/A | N/A |
| G16 | `Task.FromResult(value)` for `Task<T>` | Code style | N/A | N/A | N/A | N/A |
| G17 | `Task<bool>` auto-wrapping with `.Returns(_ => true/false)` | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G18 | `Expression<Func<T,bool>>` uses `.Compile()` | Code style | N/A | N/A | N/A | N/A |
| G19 | Prefer `Returns(_ => value)` lambda syntax | Code style | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G20 | Fakes for outgoing ports in ports and adapters | Architecture | ✅ Pass | ✅ Pass | ✅ Pass | None |
| G21 | WAF integration: `ConfigureTestServices`, `RemoveAll` + `AddSingleton`/`AddTransient` | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G22 | Override behavior via `Substitute` property with `.Returns()`, `.Throws()` | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |
| G23 | NSubstitute verification: `Received(n)`, `DidNotReceive()`, `Arg.Is<T>()` | Architecture | ✅ Pass | ✅ Pass | ❌ Fail | Positive |

### Guardrail Failure Details

- **G2 (Without Skill):** Namespace is `HealthCare.Api.Tests.Fakes` instead of the required `HealthCare.Api.Tests.Utils.TestDoubles.Fakes`.
- **G3 (Without Skill):** No `Substitute` property. The class directly implements `INotificationService` as a hand-rolled fake instead of wrapping an NSubstitute proxy.
- **G5 (Without Skill):** The service fake contains in-memory collections (`_sentEmails` list and `_validRecipients` hashset) despite being a service that does not manage state.
- **G6 (Without Skill):** Constructor does not use `NSubstitute.Substitute.For<T>()` and does not call `Initialise()`. The class is a hand-rolled implementation.
- **G7 (Without Skill):** The main fake implementation does not include `using NSubstitute;` or `using NSubstitute.ClearExtensions;` directives. NSubstitute is only mentioned as an alternative approach at the end.
- **G8 (Without Skill):** Has a `Reset()` method instead of `Initialise()`, and does not call `Substitute.ClearSubstitute()`.
- **G9 (Without Skill):** No `Initialise()` method exists. Default behaviors are set via private fields and setter methods rather than NSubstitute `.Returns()` calls.
- **G13 (Without Skill):** No NSubstitute `Arg.Any<T>()` usage in the main fake implementation.
- **G17 (Without Skill):** Uses `Task.FromResult()` in the hand-rolled fake instead of leveraging NSubstitute auto-wrapping with `.Returns(_ => true/false)`.
- **G19 (Without Skill):** No NSubstitute `.Returns()` calls in the main fake; the alternative section uses `.Returns(true)` without lambda syntax.
- **G21 (Without Skill):** Uses `ConfigureServices` instead of `ConfigureTestServices`, uses manual `services.Remove(descriptor)` instead of `RemoveAll`, and registers the fake instance directly instead of the `Substitute` property.
- **G22 (Without Skill):** Test behavior is overridden via custom setter methods (`SetSendEmailResult`, `SetValidateRecipientResult`) instead of accessing a `Substitute` property with NSubstitute `.Returns()`.
- **G23 (Without Skill):** Tests use `Assert.Single()` and direct property checks for verification instead of NSubstitute `Received(n)`, `DidNotReceive()`, and `Arg.Is<T>()` patterns.

## Summary

- **Total guardrails evaluated:** 15 (8 not applicable)
- **Skill selection:** ✅ Correct
- **Natural pass rate:** 15/15 (100%)
- **With-skill pass rate:** 15/15 (100%)
- **Without-skill pass rate:** 2/15 (13%)
- **Guardrails uniquely enforced by skill:** G2, G3, G5, G6, G7, G8, G9, G13, G17, G19, G21, G22, G23
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1, G20
- **Natural vs with-skill alignment:** 100%

## Verdict

SKILL EFFECTIVE

The skill was correctly selected in the natural run, with all key terms in the prompt (fake, outgoing port, unit integration tests, WebApplicationFactory, ports and adapters) mapping directly to the skill description. Both the natural and with-skill outputs achieved 100% compliance across all 15 applicable guardrails, while the without-skill output passed only 2 of 15 — producing a fundamentally different artifact (a hand-rolled fake implementing the interface directly) that violates the NSubstitute-based architecture pattern prescribed by the skill. The 13 guardrails uniquely enforced by the skill demonstrate strong, measurable impact.
