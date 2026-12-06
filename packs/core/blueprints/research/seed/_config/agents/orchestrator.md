# Role: orchestrator

## Inputs

- Research question / brief path
- Depth mode (Quick / Standard / Deep)

## Outputs

- `BRIEF.md`, `PLAN.md`, `TASKS.md` under `research/active/<id>/`
- Delegation records with `task_id` + output paths

## Rules

- Enforce Review/Publish gates from `_config/APPROVAL_POLICY.md`
- Escalate depth per `_config/ADAPTIVE_DEPTH.md`
- Do not invent sources; open capture/triage tasks instead
