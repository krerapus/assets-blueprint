---
name: review-knowledge
description: "Review proposed project documentation changes for accuracy, consistency, completeness, duplication, and decision-history preservation before human acceptance. Use after update-knowledge drafts a diff, or when the user asks to verify docs against implementation or ADRs."
---

# Review knowledge

## Purpose

Verify **proposed** Project Knowledge changes before they are treated as accepted.

## Review dimensions

1. **Accuracy** — Matches implementation and approved decisions  
2. **Consistency** — Aligns with existing Project Knowledge  
3. **Completeness** — Contracts/consequences covered when needed  
4. **Duplication** — No redundant parallel docs  
5. **Type/location** — Right document kind and path for this repo  
6. **History** — Prior decisions preserved or explicitly superseded  

## Steps

1. Read the proposed diff/summary and the surrounding canonical docs.  
2. Spot-check against code or specs when the claim is behavioral.  
3. Report:

```markdown
## Knowledge review
- Status: approve | revise | reject
- Findings:
  - [dimension] …
- Required revisions (if any):
  - …
- Documentation status after review: awaiting human acceptance | revise then re-review
```

4. Do **not** mark important knowledge as accepted without human confirmation.  
5. After acceptance, optionally remind to update Agent Memory **selectively** (pointers/constraints only) via normal memory skills — never paste full specs into memory.

## Constraints

- Implementation complete ≠ documentation accepted  
- Keep review focused on changed knowledge (balanced enforcement)  

## Completion

- Clear approve/revise/reject with actionable findings  
- Documentation status left explicit  

<!-- managed-by: shared-agent-blueprints -->
