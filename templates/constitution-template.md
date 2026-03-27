# [PROJECT_NAME] AI Delivery Constitution

## Core Principles

### I. Intent Must Become Constraint
Every feature MUST translate user intent into explicit constraints before implementation begins.
At minimum, work items MUST identify scope, non-goals, assumptions, measurable success criteria,
and validation requirements. Unstructured intent alone is not a sufficient implementation input.

### II. Narrow Interface First
Humans and AI MUST collaborate through narrow, reviewable artifacts instead of open-ended context dumps.
For medium and large work, implementation MUST consume approved artifacts rather than raw chat history.
Any unresolved ambiguity MUST be surfaced as a blocking question or labeled assumption.

### III. Test Contract Before Build
Each requirement MUST map to at least one validation method before implementation starts.
Acceptance criteria, negative cases, regressions, and non-functional checks MUST be explicit enough
to verify without relying on informal judgement.

### IV. Humans Own Risk, AI Expands Throughput
AI may draft specifications, plans, designs, tasks, and code, but humans retain final approval over
scope, architecture, rollout, rollback, and other risk-bearing decisions.
Speed is valuable only when it preserves auditability and correctness.

### V. Repeated Failures Become Harness
If the same class of AI mistake can recur, the team MUST add a guardrail rather than only fix the
single occurrence. Valid guardrails include template fields, checklist items, tests, automation
gates, and stronger context packs.

## Delivery Standards

All features MUST be classified as `S`, `M`, or `L` before planning:

- `S`: small, low blast radius; minimum outputs are `Request`, `Test Contract`, `Tasks`, and `Acceptance Checklist`
- `M`: medium, one module or several days of effort; full artifact workflow required
- `L`: large, cross-module, migration, security-sensitive, or high operational risk; full artifact workflow plus formal design and rollout review required

Stable IDs MUST be used for traceability:

- `REQ-*` for requirements
- `ASSUMP-*` for assumptions
- `TC-*` for tests and checks
- `TASK-*` for implementation tasks
- `ACC-*` for final acceptance items

## Workflow Gates

Before coding starts, the following gates MUST pass:

1. Scope and non-goals are explicit.
2. Blocking questions are resolved or converted into labeled assumptions.
3. Each requirement is testable.
4. Architecture and rollout risk are reviewed by a human for `M` and `L` work.
5. The active implementer receives a compact context pack rather than uncontrolled prior conversation.

## Governance

This constitution overrides ad hoc workflow habits when they conflict.
Changes to these rules require a documented rationale, version bump, and review of impacted templates.
Every significant feature review SHOULD check:

- artifact completeness
- requirement-to-test traceability
- acceptance evidence
- whether a new harness upgrade is warranted

**Version**: [CONSTITUTION_VERSION] | **Ratified**: [RATIFICATION_DATE] | **Last Amended**: [LAST_AMENDED_DATE]
