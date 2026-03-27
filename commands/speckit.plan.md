---
description: Execute the implementation planning workflow using AI delivery harness artifacts and gates.
handoffs:
  - label: Create Tasks
    agent: speckit.tasks
    prompt: Break the approved plan into dependency-aware tasks with traceability.
    send: true
scripts:
  sh: scripts/bash/setup-plan.sh --json
  ps: scripts/powershell/setup-plan.ps1 -Json
agent_scripts:
  sh: scripts/bash/update-agent-context.sh __AGENT__
  ps: scripts/powershell/update-agent-context.ps1 -AgentType __AGENT__
---

## User Input

```text
$ARGUMENTS
```

Use the specification and constitution as constraints. The plan exists to remove ambiguity before implementation, not to produce ornamental architecture prose.

## Objective

Convert the approved feature spec into a technical plan with explicit option analysis, design constraints, test strategy, acceptance evidence, and a compact context pack for implementers.

## Workflow

1. Run the planning setup script and parse the generated paths.
2. Read:
   - feature spec
   - constitution
   - active plan template
3. Fill `Technical Context` with concrete technical constraints.
4. Run the `Constitution Check` as a real gate, not a placeholder.
5. Generate design artifacts:
   - `research.md` for unresolved technical decisions
   - `data-model.md` for entities and state transitions when relevant
   - `contracts/` for interfaces when relevant
   - `quickstart.md` for validation and demo flow
6. In `plan.md`, make these items explicit:
   - delivery posture and active risks
   - option analysis with at least two options for non-trivial work
   - architecture boundaries, interfaces, and data changes
   - failure handling
   - rollout and backout strategy for risky work
   - test plan and required evidence
   - implementation context pack
   - harness upgrade log seed if the feature is prone to repeated AI mistakes
7. Re-run constitution checks after design choices are made.
8. Update agent context with the provided agent script.

## Hard Rules

- Never treat rollout or rollback as optional for `L` work.
- Never leave requirement-to-test traceability implicit.
- Never select an option without explaining why the rejected option lost.
- Never hand implementers the entire planning conversation when a compact context pack will do.

## Completion Report

Return:

- plan path
- generated artifact paths
- chosen option
- unresolved risks
- readiness for `/speckit.tasks`
