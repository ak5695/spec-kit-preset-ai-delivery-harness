# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

## Summary

[One paragraph summarizing the chosen direction, primary value, and overall implementation posture]

## Delivery Posture

- **Classification carried from spec**: [S | M | L]
- **Active risks**: [what could fail expensively]
- **Required approvals**: [architecture, data, security, rollout, UX, or none]
- **Implementation interface**: [what compact context pack the coding agent should receive]

## Technical Context

**Language/Version**: [e.g., TypeScript 5.x or NEEDS CLARIFICATION]  
**Primary Dependencies**: [libraries or frameworks]  
**Storage**: [database, files, cache, or N/A]  
**Testing**: [unit/integration/e2e stack]  
**Target Platform**: [browser, service, mobile, CLI, etc.]  
**Project Type**: [web app, service, library, monolith, etc.]  
**Performance Goals**: [p95, throughput, latency, etc.]  
**Constraints**: [compatibility, privacy, compliance, deploy windows, etc.]  
**Scale/Scope**: [expected usage volume or impacted modules]

## Constitution Check

Document how the plan satisfies the constitution before implementation:

- Scope and non-goals are explicit
- Requirement-to-test traceability exists
- Human approval points are explicit
- Rollout / rollback is present for risky work
- Active implementers can work from a narrow context pack

## Option Analysis

| Option | Summary | Complexity | Risk | Reversible | Decision |
| --- | --- | --- | --- | --- | --- |
| OPT-001 | [candidate approach] | [low/med/high] | [low/med/high] | [yes/no] | [recommended/rejected] |
| OPT-002 | [candidate approach] | [low/med/high] | [low/med/high] | [yes/no] | [recommended/rejected] |

Record why the chosen option wins and what was deliberately rejected.

## Design

### Architecture & Boundaries

- [module or service boundaries]
- [key dependencies]
- [cross-cutting constraints]

### Interfaces / Contracts

- [public API, UI contract, event schema, command interface, or internal boundary]

### Data Model & State

- [data entities, state transitions, migrations, invariants]

### Failure Handling

- [how retries, validation failures, partial failures, or degraded behavior are handled]

### Rollout / Backout

- **Rollout**: [feature flags, staged release, migration sequencing, monitoring]
- **Backout**: [rollback trigger and reversal path]

## Test Plan

- **Unit**: [what logic is verified here]
- **Integration**: [what boundaries are exercised]
- **End-to-End**: [what user or system flow is verified]
- **Manual / Exploratory**: [what still needs human eyes]
- **Fixtures / Mocks / Seed Data**: [what setup is required]
- **Observability / Evidence**: [logs, metrics, traces, screenshots, CI outputs]

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
└── tasks.md
```

### Source Code (repository root)

```text
[Replace with the real repository layout the feature will touch]
```

**Structure Decision**: [why this shape fits the selected option]

## Acceptance & Evidence Plan

- **Evidence required before merge**: [tests, screenshots, benchmark, logs, trace links, review notes]
- **Acceptance owner**: [who signs off]
- **Open follow-ups intentionally deferred**: [what is not part of this feature]

## Implementation Context Pack

The implementer should receive a compact pack with:

- active task
- relevant `REQ-*`, `TC-*`, and `ACC-*`
- approved option and design constraints
- exact file/module scope
- validation commands
- definition of done

## Harness Upgrade Log

- **Symptom**: [repeated or likely AI failure]
- **Guardrail Type**: [template field | checklist item | test | automation gate]
- **Concrete Change**: [what should be added to the harness]
