## Evaluation Results: `example-skill`

**Overall verdict: SKILL EFFECTIVE**

All four test prompts (three positive, one negative) returned a SKILL EFFECTIVE verdict. The skill was correctly selected for all positive prompts and correctly rejected for the negative prompt. With-skill compliance ranged from 93.75% to 100%, while without-skill compliance ranged from 17.2% to 25.93% on positive cases, demonstrating a consistent and substantial skill delta.

### Skill Selection Summary

| Test Prompt | Expected Selection | Actual Selection | Result |
|---|---|---|---|
| TP1 — `Create Order` | `example-skill` | `example-skill` | ✅ Correct |
| TP2 — `GetAll Appointments` | `example-skill` | `example-skill` | ✅ Correct |
| TP3 — `Delete Employee` | `example-skill` | `example-skill` | ✅ Correct |
| TP4 — `Implement ProductsApiController` | NOT `example-skill` | `none` | ✅ Correct |

**Skill selection accuracy: 4/4 (100%)**

### Guardrail Compliance Summary

| Test Prompt | Natural | With Skill | Without Skill | Skill Delta |
|---|---|---|---|---|
| TP1 — `Create Order` | 32/32 (100%) | **32/32 (100%)** | 5/27 (18.5%) | +81.5% |
| TP2 — `GetAll Appointments` | 32/32 (100%) | **30/32 (93.75%)** | 7/27 (25.93%) | +67.82% |
| TP3 — `Delete Employee` | 33/34 (97.1%) | **33/34 (97.1%)** | 5/29 (17.2%) | +79.9% |
| TP4 — `Implement ProductsApiController` | 0/0 (N/A) | **35/35 (100%)** | 0/0 (N/A) | N/A |

### Key Findings

- **Skill selection:** The skill was correctly triggered for all three positive prompts (requirement document requests for Create, GetAll, and Delete operations) and correctly NOT triggered for the negative prompt (a C# code implementation request). Despite the negative prompt sharing heavy domain overlap with the skill's vocabulary (API controllers, repositories, entities, status codes, CRUD), the runner correctly distinguished implementation intent from documentation intent. Selection accuracy: 4/4 (100%).

- **Natural vs with-skill alignment:** Natural runs achieved near-perfect alignment with the with-skill output — 100% for TP1, 93.75% for TP2, and 100% for TP3. This indicates that when the skill is correctly selected in the natural flow, the output quality closely matches explicit skill application.

- **Strongest guardrail impact areas:**
  - **Document structure (G6):** The exact 7-section ordering was never produced without the skill.
  - **Sequence diagrams (G22–G28):** No without-skill output included Mermaid sequence diagrams at all, while all skill-guided outputs produced correctly formatted diagrams with proper participant naming, arrow syntax, and authorization-before-logic ordering.
  - **Acceptance criteria (G29–G32):** Without the skill, no output followed the prescribed test method naming convention, AC formatting, sequential numbering, or operation-specific AC tables.
  - **Naming conventions (G5, G14, G18):** Title format, route patterns (without `/api/` prefix), and DTO naming were consistently enforced only by the skill.
  - **Footer (G36):** The generated-by footer was never produced without the skill.

- **Without-skill divergence:** Without the skill, outputs consistently used non-standard section names and ordering, omitted sequence diagrams entirely, used tables instead of numbered lists for business rules, included `/api/` route prefixes, omitted the Constraints column from property tables, used plain-text acceptance criteria without structured test method names, and never included the required footer. Without-skill compliance on positive cases ranged from 17.2% to 25.93%.

Detailed per-test-prompt results including full guardrail assessments and generated outputs are available in the `conclusion-tp{n}.md` files.
