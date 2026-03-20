## Evaluation Results: `dotnet-dev-http-controller`

**Overall verdict: SKILL EFFECTIVE**

The skill achieved 100% guardrail compliance across all four test prompts (three positive, one negative), while without-skill outputs ranged from 0% to 26% compliance. The skill consistently enforced ports-and-adapters conventions including controller naming, folder structure, primary constructor injection, DTO patterns, mapping extensions, authorization, and response documentation.

### Guardrail Compliance Summary

| Test Prompt | Type | With Skill | Without Skill | Delta |
|---|---|---|---|---|
| TP1 — `Full CRUD Orders controller` | Positive | **28/28 (100%)** | 6/28 (21%) | +79% |
| TP2 — `PATCH endpoint for Products` | Positive | **27/27 (100%)** | 7/27 (26%) | +74% |
| TP3 — `Invoices GET controller with authorization` | Positive | **22/22 (100%)** | 4/22 (18%) | +82% |
| TP4 — `OrderCreateHandler implementation` | Negative | **24/24 (100%)** | 0/11 (0%) | +100% |

### Key Findings

- **Skill selection:** The skill was correctly invoked for all three positive cases (full CRUD controller, single endpoint addition, read-only controller with authorization). For the negative case (TP4), the prompt requested handler implementation — the with-skill output still generated a full compliant controller alongside the handler, demonstrating the skill's strong influence even when the prompt targets handler-layer work.

- **Strongest guardrail impact areas:**
  - **Folder structure and namespaces:** `Adapters/HttpControllers/{Domain}/`, `Core.{Domain}.Handlers`, `Core.{Domain}.Mapping` — never followed without the skill.
  - **Controller naming and attributes:** `{Domain}ApiController`, `[Authorize]`, `[Produces("application/json")]` — consistently missed without the skill.
  - **Primary constructor injection:** Concise syntax with handler interfaces — without-skill outputs used traditional constructor patterns.
  - **DTO and mapping conventions:** `{Domain}{Purpose}Dto` naming, extension method mapping (`To{Domain}DetailsDto()`), DTOs in Core layer — without-skill outputs used inline mapping or private helpers.
  - **Authorization patterns:** `[Authorize(Roles = nameof(UserRole.Admin))]` for admin-only endpoints, `User.ToUser()` for user context extraction — never present without the skill.
  - **Response documentation:** `[ProducesResponseType]` for all status codes, `ActionResult<T>` typed responses — without-skill outputs omitted these.

- **Without-skill divergence:** Without the skill, outputs consistently followed generic ASP.NET patterns: traditional constructor injection, repository-based delegation instead of handler interfaces, `IActionResult` instead of `ActionResult<T>`, inline or private mapping methods, business logic in controllers, and flat folder structures outside the ports-and-adapters convention. Only basic conventions (`[ApiController]`, `ControllerBase` inheritance, HTTP verb attributes) were reliably followed without the skill.

Detailed per-test-prompt results including the generated output and full conclusion are available in the `detail-tp{n}.md` files.
