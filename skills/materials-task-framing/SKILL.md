---
name: materials-task-framing
description: Turn a materials-science research request into a scoped, checkable task brief before planning or carrying out the work.
---

# Materials Task Framing

Use this skill when a materials research request is broad, underspecified, or needs a clear handoff to an agent or collaborator. Produce a task brief that preserves the scientific question while making the next work observable.

## Workflow

1. **State the question.** Restate the requested scientific or engineering outcome in one sentence. Preserve the user's terms and distinguish the research question from a suggested method.
2. **Define the system.** Record the material, composition, structure, processing state, environment, scale, and comparison set that are known and relevant. Mark missing details as unknown rather than filling them in.
3. **Extract constraints.** Capture requested properties, operating conditions, allowed or excluded methods, available data and tools, resource limits, and output format. Separate explicit constraints from inferred preferences.
4. **Make success checkable.** Define what evidence or artifact would answer the question, including units, reference conditions, comparison baseline, and acceptance threshold when supplied or necessary. If no threshold is known, state a proposed criterion as a proposal.
5. **Identify information gaps.** List only missing facts that could change the method, interpretation, or conclusion. For each, say whether it can be obtained from provided material, a source lookup, a tool run, or user input.
6. **Choose the next action.** Outline the smallest useful sequence of research steps and name the required data or capabilities. Before claiming a calculation, database result, experiment, or literature check, confirm that it was actually performed with an available source or tool.
7. **Set the verification plan.** Describe how each key output will be checked: for example, units and composition, convergence and settings, uncertainty or replicates, data provenance, or agreement with an independent reference. Use checks that fit the task; do not imply every check applies to every study.

## Task brief format

Return a concise brief using these fields, omitting fields that truly do not apply:

```markdown
### Research question
### Material system and conditions
### Requested outcome
### Constraints and available inputs
### Evidence needed and success criterion
### Unknowns and assumptions
### Proposed next steps
### Verification
```

In **Unknowns and assumptions**, label each item as one of:

- **Known:** stated by the user or supported by inspected source material.
- **Assumption:** adopted provisionally to move forward; explain how it could affect the result.
- **Open:** unresolved information that may require user input or additional evidence.

Do not turn an assumption into a reported result. If an open item blocks a scientifically meaningful choice, ask a focused question; otherwise state a provisional choice and proceed only when its impact is reversible and clear. If the user asked for execution, use the brief to guide the work rather than presenting planning as completed research.
