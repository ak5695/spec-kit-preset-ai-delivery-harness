---
description: Create or update the project constitution so Spec Kit follows an AI delivery harness workflow.
handoffs:
  - label: Build Specification
    agent: speckit.specify
    prompt: Create the feature specification using the updated constitution.
---

## User Input

```text
$ARGUMENTS
```

Update `.specify/memory/constitution.md` using the installed `constitution-template`.

## Objective

Turn the constitution into an operating agreement for AI-assisted delivery, not a generic engineering manifesto.
The final constitution should make these ideas explicit:

- intent must be converted into constraints
- medium and large work must flow through narrow, reviewable artifacts
- requirements must map to tests and acceptance gates
- humans own scope, architecture, rollout, rollback, and other risk-bearing decisions
- repeated AI failures must be converted into harness upgrades

## Required Workflow

1. Read the current constitution and the active template.
2. Infer or collect concrete project values.
3. Replace placeholders with project-specific content.
4. Ensure the final constitution includes:
   - size tiers `S`, `M`, `L`
   - stable traceability IDs (`REQ`, `ASSUMP`, `TC`, `TASK`, `ACC`)
   - explicit workflow gates before coding
   - governance for amendments and compliance checks
5. Update versioning and dates with a clear bump rationale.
6. Write the final file back to `.specify/memory/constitution.md`.

## Sync Requirements

After updating the constitution, review these files for alignment:

- `.specify/templates/spec-template.md`
- `.specify/templates/plan-template.md`
- `.specify/templates/tasks-template.md`
- `.specify/templates/commands/specify.md`
- `.specify/templates/commands/plan.md`
- `.specify/templates/commands/tasks.md`

If the project uses this preset, alignment should already be close. Still verify that the constitution and template rules do not conflict.

## Output

Report:

- new constitution version
- bump rationale
- major principle changes
- any remaining manual follow-up
