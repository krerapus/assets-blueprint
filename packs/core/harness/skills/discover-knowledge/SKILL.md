---
name: discover-knowledge
description: "Find and summarize existing project knowledge (architecture, ADRs, proposals, contracts, docs) before implementation or when exploring unfamiliar areas. Use whenever starting meaningful coding, investigating a subsystem, or checking whether documentation already covers a decision — even if the user does not say 'discover knowledge'. On first project use, follow with assess-knowledge when assessment is missing."
---

# Discover knowledge

## Purpose

Locate **Project Knowledge** (consumer repo SoT) relevant to the task. Return a concise summary with source paths. Do not dump full documents into Agent Memory.

## When not to use

- Pure Q&A with no repo work and no design risk  
- User already pointed at the exact docs to follow  

## Inputs

- Task / question / area of interest  
- Optional hints (paths, ticket IDs)  

## Steps

1. Orient: read project instruction entrypoints if present (`AGENTS.md` / `HARNESS.md` / local overrides) for doc conventions only.  
2. Search targeted SoT candidates (prefer what exists; do not invent a required tree):
   - `ARCHITECTURE.md`, `docs/**`, `adr/**`, `docs/adr/**`, `proposals/**`, `docs/ideation/**`, OpenAPI/contracts, README links  
3. Read only the files that match the task (targeted discovery).  
4. Note gaps, conflicts, or likely staleness.  
5. Output a short summary:

```markdown
## Knowledge summary
- Task focus: …
- Relevant sources:
  - path — one-line why
- Key constraints / decisions:
  - …
- Gaps / conflicts:
  - … | none
- Suggested next: implement | assess-knowledge | update-knowledge | none
```

6. If this is the first meaningful interaction and Agent Memory has **no** `knowledge_assessment:` pointer, suggest or run **`assess-knowledge`** next (Suggest First) — do not block work.

## Constraints

- Project Knowledge stays in the repo; memory only gets pointers if needed for the active task.  
- Do not create or edit docs in this skill (use `update-knowledge`).  
- Do not treat discovery as a full compatibility assessment (use `assess-knowledge`).  

## Completion

- Summary delivered with concrete paths  
- No silent assumption that undocumented areas are unconstrained  

<!-- managed-by: shared-agent-blueprints -->
