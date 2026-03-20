## Evaluation Results: `dotnet-dev-http-contracts`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts (three positive, one negative) resulted in a SKILL EFFECTIVE verdict. The skill consistently enforced project-specific conventions around DTO naming, nullability patterns, file organization, and validation attribute usage that the model did not follow without the skill.

### Guardrail Compliance Summary

| Test Prompt | Type | With Skill | Without Skill | Delta |
|---|---|---|---|---|
| TP1 — `BookReview full CRUD DTOs` | Positive | **21/22 (95.5%)** | 12/22 (54.5%) | +41% |
| TP2 — `TeamMember PatchDto & DetailsViewDto` | Positive | **19/19 (100%)** | 14/19 (73%) | +27% |
| TP3 — `Appointment CreateDto & custom validation attribute` | Positive | **19/19 (100%)** | 3/19 (15.8%) | +84.2% |
| TP4 — `Invoice controller (negative — expected dotnet-dev-http-controller)` | Negative | **32/32 (100%)** | 6/32 (19%) | +81% |

### Key Findings

- **Skill selection:** The skill was correctly invoked for all three positive prompts targeting DTO contract generation. For the negative prompt (TP4), which requested a controller implementation, the skill still produced fully compliant contract DTOs alongside the controller, achieving 100% guardrail compliance on the contracts it generated.

- **Strongest guardrail impact areas:**
  - `required` keyword + `[Required]` attribute pairing on CreateDto and PutDto mandatory fields (enforced across all test prompts; never followed without the skill)
  - Nullable `Guid?` for CreateDto `Id` and foreign key patterns (`required Guid?`) — consistently missed without the skill
  - File placement (`/Adapters/HttpControllers/{Entity}/ApiContracts.cs`) and namespace conventions — never followed without the skill
  - `IEnumerable<T>` for collections instead of `List<T>` — only followed with the skill
  - DetailsViewDto `required` keyword on all properties with no validation attributes — only followed with the skill
  - Custom validation attribute structure and placement in `/ValidationAttributes/` folder

- **Without-skill divergence:** Without the skill, the model defaulted to generic C# and ASP.NET conventions — using `[Required]` without the `required` keyword, non-nullable foreign keys in CreateDto, `List<T>` for collections, flat file structures without the prescribed folder/namespace hierarchy, and omitting the `required` keyword on DetailsViewDto properties. The only guardrails consistently followed without the skill were basic C# patterns: public property accessors, singular entity names, nullable optional fields, `DateTime` type usage, and no validation attributes on response DTOs.

Detailed per-test-prompt results including the generated output and full conclusion are available in the `detail-tp{n}.md` files.
