---
name: improve-my-prompt
description: Makes a prompt deeper rather than bigger. Works out what a top professional would do, which raw material and tools they would use, and what outside judge would prove the result right, then rewrites the prompt to ask for exactly that. Only the user runs it, via /improve-my-prompt.
disable-model-invocation: true
---

# Improve my prompt

Make the user's prompt **deeper, not bigger**. No extra scope, deliverables or role-play. Aim the task at the material, tools and standards the best people in the field use.

The core prompt and the idea of depth as a form of ambition come from Felix Rieseberg's essay [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (13 October 2026). Read it for the full argument, which also covers altitude and range.

## The core prompt

> I want a deeper version of this task, not a bigger one. Before rewriting it:
> (1) say what a top professional in this field would do here that I'm not asking for;
> (2) name the rawest material they would start from instead of what has already been digested for me;
> (3) name the specific methods and tools they would use;
> (4) say what, other than you or me, would show the result is right.
> Then rewrite my prompt to ask for exactly that.

## Input

Take the prompt from the skill arguments or the user's last message. If neither has one, ask for it in one short question.

## Process

1. **Name the field.** Pick the discipline the task really belongs to. A churn question is data science and survival analysis, not report writing. If several fit, pick the one where depth matters most.

2. **Answer the four questions.** "An expert would be thorough" is worthless. Be specific.
   1. **What the professional would do.** Name the step an expert would never skip and the user did. Describe actions, not a persona. Asked to sound like an expert, models "switch vocabulary without actually switching methods".
   2. **The rawest material.** Name the source upstream of the summaries, dashboards and reports: logs, raw exports, primary documents, the database, the codebase, recordings, original measurements. Say where it likely lives and how the model can reach it.
   3. **Methods and tools.** Name the instruments, such as a statistical model instead of a markdown table, a profiler instead of guessing, a simulation, a reproducible notebook, a test harness, or a specific library or standard. Say what the environment needs first, such as access, a connector, installed software or a machine to reproduce on.
   4. **The outside judge.** Name something other than the model or the user that confirms the result, such as a held-out dataset, benchmark, test suite, backtest, compiler, measurement, domain standard or reproduction from scratch. Prefer one the model can run itself. Never let the model grade its own work.

3. **Add the essay's deeper moves where they fit.**
   - **Unreasonable goal, stated as reasonable.** If the user needs 10s down to 5s, ask for 200ms.
   - **Challenge the user's beliefs.** Turn an assumption ("churn is an onboarding problem") into a hypothesis the raw data can confirm or refute.
   - **New knowledge.** Once deep in the material, ask what the user doesn't know yet, such as blind spots and signals nobody has noticed.

4. **Rewrite the prompt** as one ready-to-paste prompt that:
   - names the raw material to start from
   - names the methods and tools
   - sets an ambitious, concrete target
   - makes the outside judge the definition of done, including the data it checks against
   - keeps the user's goal, constraints, language and voice

   Deeper means better instruments and harder evidence, not more deliverables.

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

Optionally add one line naming an assumption to check, such as data access you assumed. Nothing else.

## Example

**Original:** "Make a summary of why customers cancelled last quarter."

**Improved:** "We believe churn is mainly an onboarding problem. Test that against the raw data: event logs, billing records and support tickets, not the churn dashboard. Build a survival model of time-to-cancel and find the earliest behavioural signal that predicts churn, including any we don't track yet. Validate it on a held-out set of customers from a later period and report its precision and recall. If our onboarding hypothesis is wrong, say so and show what the data points to instead."
