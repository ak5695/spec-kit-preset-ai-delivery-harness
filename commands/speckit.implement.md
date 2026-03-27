---
description: Execute the implementation from approved tasks, context packs, and acceptance gates instead of broad conversational context.
scripts:
  sh: scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks
  ps: scripts/powershell/check-prerequisites.ps1 -Json -RequireTasks -IncludeTasks
---

## User Input

```text
$ARGUMENTS
```

You MUST implement from the approved artifacts, not by improvising from vague memory of earlier discussion.

## Objective

Use `tasks.md`, `plan.md`, and `spec.md` as the execution contract.
The purpose of implementation is not only to write code, but to close the loop on `REQ-*`, `TC-*`, and `ACC-*` with evidence.

## Workflow

1. Run the prerequisite script and locate the active feature directory.
2. Read:
   - `tasks.md`
   - `plan.md`
   - `spec.md`
   - optional supporting artifacts (`research.md`, `data-model.md`, `contracts/`, `quickstart.md`)
3. Before editing, identify:
   - the active phase
   - the active story, if any
   - the exact tasks to execute now
   - the related `REQ-*`, `TC-*`, and `ACC-*`
4. Build a compact execution context from those active tasks only:
   - files in scope
   - design constraints
   - validation commands
   - definition of done
5. Execute tasks in dependency order:
   - setup before foundation
   - foundation before story work
   - tests and validation tasks before or alongside implementation where required
   - parallel tasks only when file and dependency boundaries truly permit it
6. As each task completes:
   - verify the required validation
   - collect evidence where needed
   - mark the task `[X]` in `tasks.md`
7. At each story checkpoint:
   - verify the story's independent test
   - confirm linked `TC-*` items are satisfied
   - confirm linked `ACC-*` items have evidence or a clear path to evidence
8. At final completion:
   - rerun required validations
   - verify every `ACC-*` item is closed
   - record deferred follow-ups separately from completed scope
   - if repeated AI mistakes were encountered, update the harness upgrade log or note what guardrail should be added

## Hard Rules

- Do not implement from raw chat alone when the artifacts disagree.
- Do not mark tasks complete without the associated validation.
- Do not leave acceptance evidence implicit for `M` or `L` work.
- Do not silently widen scope during implementation.
- If the tasks are too vague to execute reliably, stop and push the workflow back to `/speckit.tasks` or `/speckit.plan`.

## Completion Report

Return:

- completed tasks
- validations run
- acceptance items closed
- remaining follow-ups
- suggested harness upgrades, if any
