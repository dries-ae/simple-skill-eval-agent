## Evaluation Results: `dotnet-dev-handler`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts (three positive and one negative) received a SKILL EFFECTIVE verdict. The skill consistently enforced handler-specific guardrails that were not followed without it, achieving near-perfect compliance across all cases.

### Guardrail Compliance Summary

| Test Prompt | Type | With Skill | Without Skill | Delta |
|---|---|---|---|---|
| TP1 — `Create handler for Order entity` | Positive | **15/15 (100%)** | 5/15 (33%) | +67% |
| TP2 — `PUT handler for Appointment entity` | Positive | **21/21 (100%)** | 5/21 (24%) | +76% |
| TP3 — `Delete handler for Invoice entity` | Positive | **18/18 (100%)** | 0/18 (0%) | +100% |
| TP4 — `HTTP controller for Order entity` | Negative | **25/26 (96%)** | 6/26 (23%) | +73% |

### Key Findings

- **Skill selection:** The skill was correctly invoked for all three positive cases (create, PUT, delete handlers) and produced handler-compliant output even for the negative case (controller prompt), where it generated handler implementations alongside the controller rather than deferring entirely to the `dotnet-dev-http-controller` skill.

- **Strongest guardrail impact areas:**
  - Naming conventions (`I<Entity><Action>Handler` / `<Entity><Action>Handler`) — consistently enforced only with the skill
  - Primary constructor syntax — never used without the skill
  - `UserException` domain-specific exceptions — replaced generic .NET exceptions or result-object patterns
  - `User currentUser` as a method parameter with `IUserAuthorizationService` — without skill, outputs used ambient `ICurrentUserService` or omitted authorization entirely
  - DTO-to-domain mapping via extension methods (`dto.ToEntity()`) — without skill, inline construction was used
  - Handler-specific patterns: idempotent delete semantics, PUT create-or-update branching, private helper methods for external validations

- **Without-skill divergence:** Without the skill, outputs consistently used alternative architectural patterns (CQRS/MediatR command pattern, result-object wrappers, traditional constructors, DbContext instead of repository ports, generic .NET exceptions) that diverge from every convention defined in the skill. The most extreme case was TP3 (delete handler) where the without-skill output failed all 18 guardrails.

Detailed per-test-prompt results including the generated output and full conclusion are available in the `detail-tp{n}.md` files.
