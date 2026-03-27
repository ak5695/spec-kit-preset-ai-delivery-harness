# AI Delivery Harness Preset

This preset embeds the `AI Delivery Harness` workflow into Spec Kit.

It changes Spec Kit from a generic spec-driven workflow into one that emphasizes:

- narrow interfaces between humans and AI
- explicit `Request`, `Alignment`, `Test Contract`, and `Acceptance Checklist` artifacts
- stable IDs such as `REQ-*`, `TC-*`, `TASK-*`, and `ACC-*`
- human review on architecture and risk-bearing decisions
- harness upgrades when repeated AI failures are discovered

## Install

```bash
specify preset add --dev /Users/mac/code/ai-delivery-harness-preset
```

## What It Overrides

- `constitution-template`
- `spec-template`
- `plan-template`
- `tasks-template`
- `speckit.constitution`
- `speckit.specify`
- `speckit.plan`
- `speckit.tasks`
- `speckit.implement`

## Workflow Mapping

- `speckit.constitution`: encode AI delivery principles and gates
- `speckit.specify`: turn vague intent into `Request`, `Alignment`, `REQ`, `TC`, and `ACC`
- `speckit.plan`: create option analysis, design, test plan, and execution context
- `speckit.tasks`: produce dependency-aware tasks with DoD and validation
- `speckit.implement`: execute from approved tasks and context packs instead of raw chat context

## Intended Use

Use this preset when you want Spec Kit to behave more like a delivery harness than a generic spec generator.
It fits teams that want to reduce vibe-coding drift and make AI-generated work auditable and testable.

## Publish Notes

Before publishing to a catalog, update the `repository` field in `preset.yml` to your real repository URL
and cut a tagged release. The current manifest is valid for local `--dev` installs and testing.
