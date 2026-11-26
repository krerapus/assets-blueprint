---
name: manage-knowledge
description: "Run the project knowledge lifecycle: optional onboarding assess → discover → work → documentation-impact check → update draft → review → selective memory pointers. Use when the user asks to manage knowledge, keep docs in sync with a change, onboard project knowledge, or run the full knowledge workflow end-to-end."
---

# Manage knowledge

Orchestrates knowledge skills under the Project Knowledge Management Policy (`knowledge-management` rule). Companion: [lifecycle.md](lifecycle.md).

## Procedure

### A. Onboarding (when needed)

If Agent Memory has no `knowledge_assessment:` pointer (or user requests reassessment):

1. **`discover-knowledge`**  
2. **`assess-knowledge`** — Keep Existing or Suggest Improvement; Accept / Reject / Defer for suggestions  
3. Continue normal work **without** waiting on reformat approval  
4. If Accept → migration via **`update-knowledge`** + **`review-knowledge`** before acceptance  

Skip onboarding when already assessed unless reassessment is justified.

### B. Lifecycle (every meaningful change batch)

1. **`discover-knowledge`** — targeted SoT summary for the task (skip if just done).  
2. Execute design/implementation (other skills as needed).  
3. **Documentation impact check** (balanced):
   - No impact → report none needed; skip to step 6 if useful.  
   - Impact → **`update-knowledge`** (draft + diff).  
4. **`review-knowledge`** — revise until review passes structurally.  
5. **Human acceptance** — only then treat important docs as accepted.  
6. **Memory** — update PLANNING/DECISIONS/HOTCACHE/LEARNING only with execution-useful pointers; never duplicate Project Knowledge bodies.

## Outcomes

| Outcome | Meaning |
|---|---|
| `docs: none needed` | Impact check negative |
| `docs: drafted` | Waiting review |
| `docs: awaiting review` | Review done or ready for human |
| `docs: accepted` | Human accepted |
| `onboard: keep\|rejected\|deferred\|accepted_pending_review` | Assessment outcome |
| `impl: …` | Separate from docs status |

## Constraints

- Not a new profile or install depth  
- No external KM platform  
- Does not replace project Proposal/ADR conventions  
- Do not re-present rejected/deferred suggestions without user request or material change  

<!-- managed-by: shared-agent-blueprints -->
