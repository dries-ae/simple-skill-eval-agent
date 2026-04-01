# Skill Evaluator

Evaluate the quality of (GitHub Copilot) agent skills

*Last updated: April 1, 2026*

> **Note:** This skill eval agent relies entirely on non-deterministic, LLM-driven steps. There are no scripts or automated checks to add any layer of determinism — every part of the evaluation (prompt generation, code output, assessment) depends on the quality and behaviour of the model used to run the evaluation. Results may vary between runs.

## Prerequisites

The skill evaluation approach can potentially work with any agentic framework that supports skills and agent files. This guide covers usage with **Visual Studio Code** and **GitHub Copilot**.

- [Visual Studio Code](https://code.visualstudio.com/)
- [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) extension installed and enabled

## Usage

1. Clone this repository and open it in Visual Studio Code.
2. Add the skill you want to evaluate to the `.github/skills/` folder:
   - Create a subfolder named after the skill using the Copilot skill naming convention: **lowercase, kebab-case**, scoped by domain and purpose (e.g. `dotnet-dev-handler`, `dotnet-test-unit-integration`, `react-component-form`).
   - Place the skill instructions file inside the subfolder and name it **`SKILL.md`**.

   The resulting structure should look like:

   ```
   .github/skills/<skill-name>/SKILL.md
   ```

3. Open **Copilot Chat** (`Ctrl+Shift+I`).
4. Select the **skill-eval** agent mode from the chat mode picker.
5. Prompt the agent to evaluate a skill by name, for example:

   ```
   Evaluate the skill dotnet-dev-handler
   ```

The agent will automatically:

- Analyze the skill and extract guardrails
- Generate test prompts (positive and negative cases)
- Execute each prompt in three modes (natural, with skill, without skill)
- Assess outputs against the guardrails
- Produce a summary report at `.github/skills/<skill-name>/evals/summary.md`

## Results

After the evaluation completes, the results can be found in the `evals/` folder of the evaluated skill:

```
.github/skills/<skill-name>/evals/
```

This folder contains the generated test prompts, outputs for each execution mode, individual assessments, and the final summary report (`summary.md`).

## Repository Structure

Skills are located under `.github/skills/<skill-name>/`. Each skill contains a `SKILL.md` file with its instructions. Evaluation artefacts are written to an `evals/` subdirectory within the skill folder.