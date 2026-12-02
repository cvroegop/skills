---
name: improve-my-prompt
description: Makes a prompt deeper rather than bigger. Before rewriting a task, works out what a top professional in the field would do, which raw material they would start from, which methods and tools they would use, and what outside judge would show the result is right, then rewrites the prompt to ask for exactly that. Use ONLY when the human user explicitly asks for it, either by typing /improve-my-prompt or by directly asking in plain words to improve, deepen or sharpen their prompt (e.g. "improve my prompt", "maak deze prompt dieper"). Never invoke it on your own initiative, never because a prompt looks improvable, and never from a subagent or on another agent's request.
---

# Improve my prompt

Make the user's prompt **deeper, not bigger**. Don't add scope, extra deliverables or role-play. Aim the task at the tools, raw material and standards the best people in the field actually use.

Based on Felix Rieseberg's essay [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (13 October 2026), from its section on **Depth**. The core prompt is his. Credit goes to him.

## The core prompt

> I want a deeper version of this task, not a bigger one. Before rewriting it:
> (1) say what a top professional in this field would do here that I'm not asking for;
> (2) name the rawest material they would start from instead of what has already been digested for me;
> (3) name the specific methods and tools they would use;
> (4) say what, other than you or me, would show the result is right.
> Then rewrite my prompt to ask for exactly that.

## Input

The prompt or task to improve is in the skill arguments, or in the user's most recent message. If neither has one, ask for it in a single short question.

## Process

1. **Identify the field.** Name the discipline or disciplines the task really belongs to. A churn question belongs to data science and survival analysis, not to "writing a report". If the task touches several fields, name the one where depth matters most.

2. **Answer the four questions.** Be concrete and specific. Generic answers like "an expert would be thorough" are worthless.

   1. **What a top professional would do that the user isn't asking for.** Describe actions, not job titles: what the person *does*. Don't ask the model to *sound like* an expert. Models tend to "switch vocabulary without actually switching methods". Name the step an expert would never skip and the user did.
   2. **The rawest material.** Name the source that sits upstream of the summaries, dashboards and reports the user would normally start from: logs, raw exports, primary documents, the database, the codebase, recordings, the original measurements. Say where it probably lives and how the model could get to it.
   3. **Methods and tools.** Name the actual instruments: a statistical model instead of a markdown table, a profiler instead of guessing, a simulation, a reproducible notebook, a test harness, a specific library or standard. If the environment needs something first (access, a connector, software installed, a machine to reproduce on), say so.
   4. **The outside judge.** Name something other than the model or the user that can confirm the result: a held-out dataset, a benchmark, a test suite, a backtest against history, a compiler or linter, a measurement, a domain standard, or a reproduction from scratch. Prefer a judge the model can run itself for immediate feedback. **Never** let the model grade its own work.

3. **Look for the deeper moves** from the essay that fit this task, and use only the ones that do:
   - **Pick an unreasonable goal and present it as reasonable.** If the user needs 10s down to 5s, ask for 200ms.
   - **Challenge what the user already believes.** Turn a stated assumption ("churn is an onboarding problem") into a hypothesis to reproduce, or refute, from the raw data.
   - **Produce new knowledge.** Once the model is deep in the material, ask what the user doesn't know yet: blind spots and signals nobody has noticed.

4. **Rewrite the prompt.** Produce one ready-to-paste prompt that asks for exactly what came out of steps 2 and 3:
   - Start from the raw material and name it.
   - Name the methods and tools to use.
   - Set the ambitious but concrete target.
   - Build in the outside judge as the definition of done, saying how the result will be checked and on what data.
   - Keep the user's original goal and constraints. Don't make the task broader: deeper means better instruments and harder evidence, not more deliverables.
   - Write it in the user's language and voice.

## Output format

```
**Field:** <discipline(s)>

**1. What a top professional would do that you're not asking for**
<concrete answer>

**2. The rawest material**
<concrete answer, including where it probably lives>

**3. Methods and tools**
<concrete answer, including any setup the environment needs>

**4. The outside judge**
<concrete answer: what would prove it, independent of model and user>

**Improved prompt**
<a single fenced block with the rewritten prompt, ready to paste>
```

Optionally, end with **one** line naming an assumption the user should check, such as data access you assumed exists. Nothing more.

## Example

**Original:** "Make a summary of why customers cancelled last quarter."

**Improved:** "We believe churn is mainly an onboarding problem. Test that against the raw data: event logs, billing records and support tickets, not the churn dashboard. Build a survival model of time-to-cancel and find the earliest behavioural signal that predicts churn, including any we don't track yet. Validate it on a held-out set of customers from a later period and report its precision and recall. If our onboarding hypothesis is wrong, say so and show what the data points to instead."

## Credits

The core prompt and the idea of "depth" as a form of ambition come from **Felix Rieseberg**, [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/). This skill packages his prompt for reuse. Read the original essay for the full argument, which also covers *Altitude* and *Range*.
