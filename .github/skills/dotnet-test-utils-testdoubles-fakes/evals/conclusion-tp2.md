# Evaluation Conclusion

## Metadata
- **Test Prompt:** "I need a Fake for my IEmailNotificationService port. It has two async methods: SendEmailAsync(string recipient, string subject, string body) which returns Task<bool>, and ValidateEmailAsync(string email) which returns Task<bool>. Generate the Fake class for use in my unit integration tests."
- **Skill:** `dotnet-test-utils-testdoubles-fakes`

## Guardrail Assessment

| # | Guardrail | Category | With Skill | Without Skill | Skill Impact |
|---|-----------|----------|------------|---------------|--------------|
| G1 | Class named `Fake[PortName]` (e.g., `FakeEmailNotificationService`) | Naming | ✅ Pass | ✅ Pass | None |
| G2 | Namespace follows `[Namespace].Tests.Utils.TestDoubles.Fakes` pattern | Naming | ✅ Pass | ❌ Fail | Positive |
| G3 | Exposes a `Substitute` property of the port interface type | Structure | ✅ Pass | ❌ Fail | Positive |
| G4 | Service Fakes do NOT maintain in-memory collections (service has no managed state) | Structure | ✅ Pass | ❌ Fail | Positive |
| G5 | Constructor initializes substitute via `NSubstitute.Substitute.For<T>()` and calls `Initialise()` | Structure | ✅ Pass | ❌ Fail | Positive |
| G6 | Uses NSubstitute library to create substitutes for interfaces | Structure | ✅ Pass | ❌ Fail | Positive |
| G7 | Required using directive: `using NSubstitute;` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G8 | Required using directive: `using NSubstitute.ClearExtensions;` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G9 | `Initialise()` method exists (named exactly `Initialise`) | Required elements | ✅ Pass | ❌ Fail | Positive |
| G10 | `Initialise()` calls `Substitute.ClearSubstitute()` to reset NSubstitute state | Required elements | ✅ Pass | ❌ Fail | Positive |
| G11 | Default method behaviors set up using NSubstitute `.Returns()` or `.ReturnsForAnyArgs()` | Required elements | ✅ Pass | ❌ Fail | Positive |
| G12 | For async `Task<bool>` methods: use `.Returns(_ => true/false)` with NSubstitute auto-wrap | Code style | ✅ Pass | ❌ Fail | Positive |
| G13 | Use `Arg.Any<T>()` to match any argument in `Initialise()` default setups | Required elements | ✅ Pass | ❌ Fail | Positive |
| G14 | Service Fakes should NOT have in-memory collections unless the service manages state | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G15 | Fake should NOT directly implement the interface; it wraps an NSubstitute substitute | Prohibited patterns | ✅ Pass | ❌ Fail | Positive |
| G16 | Prefer `Returns(_ => value)` lambda syntax over `Returns(value)` | Code style | ✅ Pass | ❌ Fail | Positive |
| G17 | For async methods returning simple types, rely on NSubstitute auto-wrap | Code style | ✅ Pass | ❌ Fail | Positive |
| G18 | Designed for fixture integration via exposed `Substitute` property (WebApplicationFactory pattern) | Structure | ✅ Pass | ❌ Fail | Positive |

## Summary

- **Total guardrails evaluated:** 18
- **With-skill pass rate:** 18/18 (100%)
- **Without-skill pass rate:** 1/18 (6%)
- **Guardrails uniquely enforced by skill:** G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12, G13, G14, G15, G16, G17, G18
- **Guardrails violated despite skill:** none
- **Guardrails followed without skill:** G1

## Verdict

SKILL EFFECTIVE

The skill produced a fully compliant service Fake using NSubstitute with the correct wrapper pattern, `Substitute` property, `Initialise()` method, `ClearSubstitute()` reset, and lambda-based `.Returns()` setups — all matching the skill's prescribed architecture. Without the skill, the output defaulted to a hand-rolled interface implementation with in-memory tracking collections and no NSubstitute usage, violating 17 out of 18 guardrails. The only naturally followed guardrail (class naming) is a common convention and does not demonstrate skill influence.
