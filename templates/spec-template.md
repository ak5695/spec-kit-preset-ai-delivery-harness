# Feature Specification: [FEATURE NAME]

**Feature Branch**: `[###-feature-name]`  
**Created**: [DATE]  
**Status**: Draft  
**Input**: User description: "$ARGUMENTS"

## Size / Risk *(mandatory)*

- **Classification**: [S | M | L]
- **Why this size/risk**: [blast radius, affected systems, rollout risk, or complexity]
- **Human review required**: [Yes/No and why]

## Request *(mandatory)*

- **Goal**: [what outcome the feature must produce]
- **Background**: [business or operational context]
- **In Scope**: [explicitly included items]
- **Out of Scope**: [explicitly excluded items]
- **Constraints**: [time, compliance, performance, compatibility, or domain constraints]
- **Success Metrics**: [measurable outcomes]

## Alignment *(mandatory)*

- **Restated Objective**: [what the team believes the user is asking for]
- **ASSUMP-001**: [first assumption or delete if not needed]
- **ASSUMP-002**: [second assumption or delete if not needed]
- **Blocking Questions**: [only if clarification is required before planning]
- **Primary Risks**: [where ambiguity or failure would cause costly rework]

## User Scenarios & Testing *(mandatory)*

### User Story 1 - [Brief Title] (Priority: P1)

[Describe the most valuable independently testable slice]

**Why this priority**: [why this is the MVP slice]

**Independent Test**: [how to prove this story delivers value on its own]

**Acceptance Scenarios**:

1. **Given** [state], **When** [action], **Then** [result]
2. **Given** [state], **When** [action], **Then** [result]

---

### User Story 2 - [Brief Title] (Priority: P2)

[Describe the next independent slice]

**Why this priority**: [why it comes after P1]

**Independent Test**: [how to test independently]

**Acceptance Scenarios**:

1. **Given** [state], **When** [action], **Then** [result]

---

### User Story 3 - [Brief Title] (Priority: P3)

[Describe the next independent slice]

**Why this priority**: [why it comes after P2]

**Independent Test**: [how to test independently]

**Acceptance Scenarios**:

1. **Given** [state], **When** [action], **Then** [result]

## Requirements *(mandatory)*

### Functional Requirements

- **REQ-001**: [specific functional requirement]
- **REQ-002**: [specific functional requirement]
- **REQ-003**: [specific functional requirement]

### Key Entities *(include if data is involved)*

- **[Entity 1]**: [what it represents and why it matters]
- **[Entity 2]**: [what it represents and how it relates]

## Test Contract *(mandatory)*

### Requirement Coverage

- **REQ-001** -> **TC-001**, **ACC-001**
- **REQ-002** -> **TC-002**, **ACC-002**

### Positive Cases

- **TC-001**: [what success looks like]

### Negative / Edge Cases

- **TC-002**: [how failure or boundary behavior is verified]

### Regression / Non-Functional Checks

- **TC-003**: [performance, security, reliability, compatibility, auditability, or observability check]

## Acceptance Checklist *(mandatory)*

- **ACC-001**: [final acceptance condition]
- **ACC-002**: [final acceptance condition]
- **ACC-003**: [evidence required for sign-off]

## Success Criteria *(mandatory)*

- **SC-001**: [measurable user or business outcome]
- **SC-002**: [measurable quality or efficiency outcome]

## Assumptions

- [assumption that enables planning]
- [assumption about reused systems, data, or environment]

## Edge Cases

- [boundary condition]
- [failure scenario]

## Notes For Planning

- [items the planner must preserve as constraints]
- [risks that require explicit rollout or rollback treatment]
