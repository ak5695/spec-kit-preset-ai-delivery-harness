---
description: Generate a dependency-ordered tasks.md that preserves AI delivery traceability and acceptance evidence.
handoffs:
  - label: Analyze For Consistency
    agent: speckit.analyze
    prompt: Analyze the specification, plan, and tasks for consistency and missing validation.
    send: true
  - label: Implement Project
    agent: speckit.implement
    prompt: Implement the tasks in dependency order while preserving validation and acceptance evidence.
    send: true
scripts:
  sh: scripts/bash/check-prerequisites.sh --json
  ps: scripts/powershell/check-prerequisites.ps1 -Json
---

## User Input

```text
$ARGUMENTS
```

Generate `tasks.md` so an implementation agent can execute it without relying on hidden context.

## Workflow

1. Run the prerequisite script and locate the feature directory.
2. Read available artifacts:
   - required: `spec.md`, `plan.md`
   - optional: `research.md`, `data-model.md`, `contracts/`, `quickstart.md`
3. Load the active `tasks-template`.
4. Produce tasks with these rules:
   - group by user story after shared setup/foundational work
   - include exact file paths
   - keep IDs sequential
   - mark parallel work only when dependencies truly allow it
   - reference `REQ-*`, `TC-*`, and `ACC-*` where relevant
   - include validation or evidence-gathering tasks for each story and at final acceptance
5. Ensure the final task set answers these questions:
   - what gets changed
   - how it is validated
   - what evidence closes acceptance
   - what can safely run in parallel
6. Write the final file to `tasks.md`.

## Hard Rules

- Do not produce generic tasks like "implement feature".
- Do not omit file paths.
- Do not let acceptance live only in prose outside the task list.
- If the plan requires tests or acceptance evidence, those tasks must exist explicitly.

## Completion Report

Return:

- tasks path
- total task count
- tasks per story
- parallel opportunities
- which tasks collect final acceptance evidence
