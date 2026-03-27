---
description: Create or update the feature specification from a natural language request using AI delivery harness artifacts.
handoffs:
  - label: Clarify Spec Requirements
    agent: speckit.clarify
    prompt: Clarify the blocking assumptions and ambiguous requirements in the specification.
    send: true
  - label: Build Technical Plan
    agent: speckit.plan
    prompt: Create a technical implementation plan from this specification.
scripts:
  sh: scripts/bash/create-new-feature.sh "{ARGS}"
  ps: scripts/powershell/create-new-feature.ps1 "{ARGS}"
---

## User Input

```text
$ARGUMENTS
```

You MUST use the user's request as the primary source of truth.

## Objective

Turn the request into a spec that narrows the interface between intent and implementation.
The output must be precise enough for planning, but still avoid implementation details such as frameworks, APIs, or file structure.

## Workflow

1. Generate a concise short branch name and run the feature creation script with JSON output.
2. Load the active `spec-template`.
3. Classify the request as `S`, `M`, or `L`.
4. Fill the specification with these priorities:
   - make scope and non-goals explicit
   - surface assumptions and blocking questions
   - preserve user stories and independent tests
   - write stable requirement IDs (`REQ-*`)
   - create a test contract (`TC-*`) before planning begins
   - create an acceptance checklist (`ACC-*`)
5. Limit unresolved ambiguity:
   - ask at most 3 blocking clarifications
   - if a reasonable default exists, use it and label it as `ASSUMP-*`
6. Validate the draft before finishing:
   - no implementation details leak into the spec
   - every requirement is testable
   - every `REQ-*` maps to at least one `TC-*`
   - size/risk classification is justified
   - `Out of Scope` is explicit
7. Write the final spec to the generated `SPEC_FILE`.

## Hard Rules

- Do not jump straight to solution design in the spec.
- Do not leave acceptance implicit.
- Do not create vague requirements such as "works well" or "is user-friendly" without measurable interpretation.
- For `M` and `L` work, do not finish the spec without explicit assumptions, risks, and acceptance gates.

## Completion Report

Return:

- branch name
- spec path
- size/risk classification
- count of `REQ`, `TC`, and `ACC` items
- whether the spec is ready for `/speckit.clarify` or `/speckit.plan`
