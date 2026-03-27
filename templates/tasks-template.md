---
description: "Task list template with requirement, test, and acceptance traceability"
---

# Tasks: [FEATURE NAME]

**Input**: Design documents from `/specs/[###-feature-name]/`
**Prerequisites**: plan.md, spec.md, and any relevant design artifacts

## Task Generation Rules

- Every task MUST be actionable without hidden context.
- Every task MUST reference the relevant `REQ-*`, `TC-*`, or `ACC-*` IDs when applicable.
- Every task MUST include the exact file path or artifact path it changes.
- `M` and `L` work MUST include explicit validation and evidence-gathering tasks.
- If tests are requested or required by constitution, test tasks MUST appear before implementation tasks that depend on them.

## Format: `- [ ] T### [P?] [Story?] Description`

Use this shape consistently:

- `T###`: sequential task ID
- `[P]`: only if the task can run in parallel
- `[US1]`, `[US2]`, `[US3]`: only for user-story-specific tasks
- Include paths directly in the description

Examples:

- `- [ ] T001 Create feature directories for apps/admin/src/users and tests/integration/users`
- `- [ ] T007 [P] [US1] Add invite CSV validation in apps/admin/src/features/invites/csv.ts (REQ-001, TC-002)`
- `- [ ] T014 [US1] Add audit log assertions in tests/integration/invites/test_bulk_invites.ts (ACC-003)`

## Phase 1: Setup & Guardrails

Purpose: establish the minimum environment, scaffolding, and validation hooks.

- [ ] T001 [set up directories, config, and feature scaffold]
- [ ] T002 [set up validation, lint, CI hook, or feature flag if needed]
- [ ] T003 [P] [prepare fixtures, mocks, or seed data if needed]

## Phase 2: Foundational Prerequisites

Purpose: complete blocking work that all stories rely on.

- [ ] T004 [shared data/schema/infrastructure prerequisite]
- [ ] T005 [P] [shared contract, auth, permissions, or middleware prerequisite]
- [ ] T006 [shared error handling, logging, observability, or rollback hook]

## Phase 3+: User Story Phases

Create one phase per user story in priority order.

For each story include:

1. **Goal**: [what the story delivers]
2. **Independent Test**: [how to validate it in isolation]
3. **Tasks**:
   - test or contract tasks first when required
   - implementation tasks next
   - evidence / acceptance tasks before the phase closes

Example shape:

- [ ] T010 [P] [US1] Add contract test in tests/contract/[file] (TC-001)
- [ ] T011 [P] [US1] Add integration test in tests/integration/[file] (TC-002)
- [ ] T012 [P] [US1] Implement model or state handling in src/[path] (REQ-001)
- [ ] T013 [US1] Implement service/controller/UI flow in src/[path] (REQ-002)
- [ ] T014 [US1] Capture acceptance evidence in specs/[feature]/quickstart.md or CI output (ACC-001, ACC-003)

## Final Phase: Cross-Cutting Acceptance

Purpose: close the feature with explicit evidence instead of implicit confidence.

- [ ] T900 Re-run required validation commands and capture outputs
- [ ] T901 Verify every `ACC-*` item has evidence
- [ ] T902 Update docs, rollout notes, and deferred follow-ups
- [ ] T903 Record any required harness upgrade if repeated AI mistakes were observed

## Dependencies & Execution Order

- Setup before foundational work
- Foundational work before user stories
- User stories may run in parallel only after shared blockers are resolved
- Cross-cutting acceptance runs after the desired story set is complete

## Definition of Done

For each task, the generated tasks.md SHOULD include or imply:

- changed path(s)
- related `REQ-*`, `TC-*`, or `ACC-*`
- validation method
- evidence expected when the task is done
