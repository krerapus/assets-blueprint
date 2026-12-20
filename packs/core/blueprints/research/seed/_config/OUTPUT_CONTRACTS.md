# Output contracts

Every delegated task writes dedicated paths (no shared overwrite):

| Field | Required |
|---|---|
| `task_id` | Stable ID |
| `research_id` | Parent workspace |
| `role` | Logical role |
| `inputs` | Paths + question |
| `outputs` | Declared file paths |
| `status` | pending \| running \| done \| failed |
| `claims` | list with evidence refs + confidence |
| `limitations` | explicit |

Templates under `templates/` mirror these shapes for human-authored notes.
