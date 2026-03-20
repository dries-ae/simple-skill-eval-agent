---
name: skill-evals
description: This agent skill provides guidelines for evaluating the quality of Copilot agent skills. It covers two evaluation dimensions - skill selection (is the correct skill invoked for a given prompt?) and guardrail compliance (does the generated output follow the skill's instructions and constraints?). Use this skill when creating, running, or reviewing skill evaluation test suites.
---

# Skill Instructions — Skill Evaluations

## 1. Purpose

Skill evaluations verify two properties of an agent skill:

| Dimension | Question answered |
|---|---|
| **Skill Selection** | Given a user prompt, does the agent pick the correct skill (and only that skill)? |
| **Guardrail Compliance** | Given a user prompt *and* the correct skill, does the generated output follow every guardrail defined in the skill? |

Both dimensions must be tested independently. A skill that is never selected is useless; a skill that is selected but ignored is dangerous.

## 2. Evaluation Artefact Structure

All evaluation artefacts for a single skill live next to its `SKILL.md`:

```
.agents/skills/<skill-name>/
    SKILL.md              # The skill under test
    evals/
        selection.md      # Skill-selection test cases
        compliance.md     # Guardrail-compliance test cases
```

## 3. Skill-Selection Evaluations (`selection.md`)

### 3.1 Goal

Prove that a representative set of user prompts **trigger the correct skill** — and that similar-but-out-of-scope prompts do **not** trigger it.

### 3.2 File Format

```markdown
# Skill-Selection Evaluations: <skill-name>

## Metadata
- **Skill under test:** `<skill-name>`
- **Skill description:** <copy of the `description` field from the skill's YAML frontmatter>
- **Other skills in scope:** <comma-separated list of all other skill names that exist in the workspace>

## Positive Cases — SHOULD select this skill

| # | User Prompt | Why this skill applies |
|---|---|---|
| P1 | "<exact user prompt>" | <1-line justification referencing the skill description> |
| P2 | … | … |

## Negative Cases — SHOULD NOT select this skill

| # | User Prompt | Expected skill (or none) | Why this skill does NOT apply |
|---|---|---|---|
| N1 | "<exact user prompt>" | `<other-skill-name>` or `none` | <1-line justification> |
| N2 | … | … | … |
```

### 3.3 Authoring Rules

1. **Minimum coverage:** At least 5 positive and 5 negative cases per skill.
2. **Boundary prompts required:** Include at least 2 prompts that are ambiguous or sit near the boundary between two skills. Document which skill should win and why.
3. **Prompt realism:** Every prompt must be a realistic, natural-language request a developer would actually type. Do not use synthetic or trivial prompts.
4. **Cross-skill awareness:** Negative cases must reference the specific alternative skill that *should* be selected (or `none` if no skill applies). Use the skill names exactly as they appear in the YAML `name` field.
5. **Description coupling:** The *"Why this skill applies"* column must reference a phrase or concept from the skill's `description` field. If you cannot justify selection from the description alone, the skill description may need improvement — flag this.

### 3.4 How to Run a Selection Evaluation

1. Open a **new Copilot chat session** (no prior context).
2. Paste the user prompt from the test case verbatim.
3. Observe which skill(s) the agent reads or references.
4. Record the result:

| # | Actual Skill Selected | Pass/Fail | Notes |
|---|---|---|---|
| P1 | `<skill-name>` | ✅ Pass | — |
| N1 | `<skill-name>` | ❌ Fail | Should not have selected this skill |

5. A **pass rate below 80 %** indicates the skill's `description` field needs revision.

## 4. Guardrail-Compliance Evaluations (`compliance.md`)

### 4.1 Goal

Prove that when the skill is active, the generated output **conforms to every guardrail** defined in the skill's `SKILL.md`.

### 4.2 Extracting Guardrails

Before writing test cases, extract every guardrail from the skill's SKILL.md. A guardrail is any instruction that constrains the output. Common categories:

| Category | Examples |
|---|---|
| **Naming conventions** | Class names, method names, interface names, namespaces, folder locations |
| **Structural patterns** | Required base classes, constructor injection, method signatures |
| **Ordering rules** | Validation before persistence, authorization before business logic |
| **Required elements** | Mandatory properties, required methods, mandatory imports |
| **Prohibited patterns** | Anti-patterns listed in "DON'T" lists, "Common Mistakes" sections |
| **Code style** | Primary constructors, async/await usage, fluent interfaces |
| **Architecture rules** | Separation of concerns, port/adapter boundaries, layer constraints |

List every extracted guardrail in the compliance file before writing test cases.

### 4.3 File Format

```markdown
# Guardrail-Compliance Evaluations: <skill-name>

## Metadata
- **Skill under test:** `<skill-name>`

## Guardrail Inventory

| # | Guardrail | SKILL.md Section | Category |
|---|---|---|---|
| G1 | <concise guardrail statement> | <section number or heading> | Naming / Structure / Ordering / … |
| G2 | … | … | … |

## Test Cases

### TC1: <short description>
- **User Prompt:** "<exact user prompt that exercises guardrails G1, G3, G5>"
- **Guardrails tested:** G1, G3, G5
- **Expected output characteristics:**
  - [ ] <checkable assertion derived from G1>
  - [ ] <checkable assertion derived from G3>
  - [ ] <checkable assertion derived from G5>

### TC2: <short description>
…
```

### 4.4 Authoring Rules

1. **Full guardrail coverage:** Every guardrail in the inventory must be tested by at least one test case. Track coverage with a matrix.
2. **Checkable assertions:** Each expected output characteristic must be a concrete, binary (pass/fail) check — not a subjective judgment. Good: *"Handler class uses primary constructor syntax."* Bad: *"Code looks clean."*
3. **Minimal prompts:** Each test case prompt should be simple enough to isolate the guardrails it tests. Avoid mega-prompts that exercise all guardrails at once.
4. **Negative compliance cases:** Include at least 2 test cases where the prompt *tempts* the agent to violate a guardrail (e.g., asking for a handler without async). The expected output must still comply.
5. **Coverage matrix:** After all test cases, include a matrix mapping guardrails to test cases:

```markdown
## Coverage Matrix

| Guardrail | TC1 | TC2 | TC3 | TC4 | … |
|---|---|---|---|---|---|
| G1 | ✅ | | ✅ | | |
| G2 | | ✅ | | | |
| G3 | ✅ | | | ✅ | |
| … | | | | | |
```

### 4.5 How to Run a Compliance Evaluation

1. Open a **new Copilot chat session** (no prior context).
2. Ensure the skill is loaded (verify the skill file is in the workspace and the description matches).
3. Paste the user prompt from the test case verbatim.
4. Check every assertion in the expected output characteristics.
5. Record the result:

| TC | Guardrails | All Assertions Pass? | Failing Assertions | Notes |
|---|---|---|---|---|
| TC1 | G1, G3, G5 | ✅ Yes | — | — |
| TC2 | G2, G4 | ❌ No | G4: method not async | Handler used sync method |

6. A guardrail with **repeated failures across runs** indicates the SKILL.md instruction is too weak or ambiguous — revise the skill.

## 5. Evaluation Workflow

```
┌──────────────────────────┐
│  1. Pick skill to eval   │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  2. Read its SKILL.md    │
└────────────┬─────────────┘
             │
     ┌───────┴────────┐
     ▼                ▼
┌──────────┐   ┌─────────────┐
│ 3a.Write │   │ 3b. Extract │
│ selection│   │  guardrails  │
│ cases    │   │ + write     │
│          │   │ compliance  │
│          │   │ cases       │
└────┬─────┘   └──────┬──────┘
     │                │
     ▼                ▼
┌──────────┐   ┌─────────────┐
│ 4a. Run  │   │ 4b. Run     │
│ selection│   │ compliance  │
│ evals    │   │ evals       │
└────┬─────┘   └──────┬──────┘
     │                │
     └───────┬────────┘
             ▼
┌──────────────────────────┐
│ 5. Analyse failures &    │
│    revise skill or evals │
└──────────────────────────┘
```

## 6. Best Practices

- ✅ **DO** re-run evaluations after every skill revision to prevent regressions.
- ✅ **DO** version the evaluation files alongside the skill file in source control.
- ✅ **DO** use exact skill names (from YAML `name` field) everywhere — never aliases or abbreviations.
- ✅ **DO** keep prompts realistic and domain-specific; copy real developer requests when possible.
- ✅ **DO** flag weak skill descriptions when positive selection cases cannot be justified from the description alone.
- ❌ **DON'T** write vague assertions like "output should be correct" or "code should follow best practices."
- ❌ **DON'T** combine selection and compliance testing in a single test case — they answer different questions.
- ❌ **DON'T** skip negative/boundary cases — they expose the most impactful skill description issues.
- ❌ **DON'T** test more than one skill per evaluation file — keep each file focused on a single skill.

## 7. Interpreting Results & Improving Skills

| Observation | Likely cause | Recommended action |
|---|---|---|
| Skill selected for out-of-scope prompts | `description` too broad | Narrow the description; add exclusion keywords |
| Skill NOT selected for in-scope prompts | `description` too narrow or missing key terms | Expand the description with relevant phrases |
| Two skills compete for the same prompt | Overlapping descriptions | Differentiate descriptions; add boundary clarification in both skills |
| Output violates a guardrail consistently | Instruction too weak, buried, or ambiguous | Promote the guardrail (move earlier, add emphasis, add explicit example) |
| Output violates a guardrail only sometimes | Instruction present but not prominent enough | Add a ✅ DO / ❌ DON'T block, or add a counter-example |
| All guardrails pass | Skill is well-authored for the tested scenarios | Consider adding edge-case prompts to probe further |