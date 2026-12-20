Prepare the current project before other work: architecture summary, then a credential assessment.

1. Read and follow the **`init-project`** skill under the active runtime:
   - `.cursor/skills/init-project/SKILL.md`
   - `.claude/skills/init-project/SKILL.md`
   - `.agents/skills/init-project/SKILL.md`

2. Write or refresh only `ARCHITECTURE.md` and `CREDENTIALS.md` at the project root.

Rules:
- Assessment only. Do not print secret values or change IAM, secrets, source, or deploy config.
- Do not call cloud or cluster APIs.
- `/start` does not run this command and must not reset those two files.

<!-- managed-by: shared-agent-blueprints -->
