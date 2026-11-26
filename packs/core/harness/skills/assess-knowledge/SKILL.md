---
name: assess-knowledge
description: "Evaluate existing project documentation conventions for structure, naming, templates, status clarity, consistency, traceability, and maintainability. Use on first meaningful project work when knowledge has not been assessed, when the user asks to reassess docs, or after discover-knowledge when deciding Keep Existing vs Suggest Improvement — never block routine work on formatting alone."
---

# Assess knowledge

## Purpose

Evaluate **semantic compatibility** of existing Project Knowledge with the Project Knowledge Management Policy. Output a concise assessment and optional suggestions. Do not migrate docs in this skill.

## When not to use

- Assessment already recorded in Agent Memory (`knowledge_assessment: …`) and user did not ask to reassess  
- Pure code fix with no onboarding / doc-convention question  

## Inputs

- Optional: prior `discover-knowledge` summary  
- Task context (why assessment is needed)  

## Assessment dimensions

1. **Structure** — organization and discoverability  
2. **Naming** — document naming and identification  
3. **Template** — presence of decision/design information when needed  
4. **Status** — clarity of lifecycle state (draft / approved / accepted / …)  
5. **Consistency** — conflicts or duplicates  
6. **Traceability** — links between proposals, decisions, and implementation  
7. **Maintainability** — ease of future updates  

Judge semantic fit, not Blueprint filename conformity.

## Steps

1. If `discover-knowledge` was not just run, do a targeted discovery pass first.  
2. Score/note each dimension briefly with evidence (paths).  
3. Recommend **Keep Existing** or **Suggest Improvement**.  
4. If suggesting: list concrete improvements, optional migration plan outline, and ask Accept / Reject / Defer — then **continue normal work** regardless of answer.  
5. Record a one-line assessment pointer in Agent Memory (prefer `HOTCACHE.md`):  
   `knowledge_assessment: keep|accepted_pending_review|rejected|deferred` · YYYY-MM-DD · one-line note.  
6. Accept → hand off migration drafts to `update-knowledge` + `review-knowledge` (review before treating as accepted). Reject/Defer → keep conventions; do not re-suggest without reason.

## Output

```markdown
## Knowledge assessment
- Recommendation: Keep Existing | Suggest Improvement
- Existing convention: …
- Issues / evidence:
  - …
- Suggested improvements (if any):
  - …
- Optional migration outline: … | n/a
- User decision needed: Accept | Reject | Defer | none (keep)
- Blocks work?: no
```

## Constraints

- Different formatting alone ≠ mandatory migration.  
- Suggestions are not approved changes.  
- Do not block implementation waiting on reformat approval.  

## Completion

- Assessment delivered with recommendation  
- Memory pointer recorded when onboarding/reassessment ran  
- Work may continue without migration  

<!-- managed-by: shared-agent-blueprints -->
