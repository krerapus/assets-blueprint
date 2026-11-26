---
name: update-knowledge
description: "Draft project documentation creates/updates after requirements, implementations, or technical decisions. Use after meaningful changes that may affect architecture, contracts, ADRs, proposals, or operational docs — or when the user asks to document a decision. Prefer updating existing files; always present a reviewable diff and do not treat important updates as accepted until review."
---

# Update knowledge

## Purpose

Assess **documentation impact** and draft Project Knowledge changes. Prefer updating existing documents over creating duplicates. Output stays **proposed** until `review-knowledge` / human acceptance.

## When not to use

- Routine changes with no documented-behavior impact (report “no update needed” instead)  
- User only wants Agent Memory / PLANNING updates (`task-execution`)  

## Inputs

- What changed (diff, decision, requirement)  
- Optional: prior `discover-knowledge` summary  

## Steps

1. **Impact check** — Does this affect documented behavior, architecture, contracts, decisions, or ops procedures?  
   - No → state “no documentation update needed” + one-sentence why; stop.  
   - Yes → continue.  
2. **Select target** — Prefer an existing file matching project conventions (ADR, proposal, ARCHITECTURE, docs topic). Create a new file only if nothing fits. New technical proposals use pack template `templates/prop.md` (`PROP-XXX`); architectural decisions use `templates/adr.md`.  
3. **Draft** — Edit or add content; preserve history (do not delete ADR rationale; append supersession notes when replacing a decision).  
4. **Present for review**:
   - Paths touched  
   - Short change summary  
   - Diff or equivalent before/after  
   - Status: **drafted / awaiting review** (not accepted)  
5. Hand off to `review-knowledge` when the change is non-trivial or architectural.

## Constraints

- Do not silently rewrite approved architectural decisions.  
- Do not copy the new doc into HOTCACHE/LEARNING as a substitute for the file.  
- Respect existing Proposal → Review → ADR lifecycle when the project uses it.  
- Accepted ADR ≠ implementation complete; keep statuses separate.  

## Completion

- Impact decided (update or explicitly none)  
- If update: draft + reviewable diff + awaiting-review status  

<!-- managed-by: shared-agent-blueprints -->
