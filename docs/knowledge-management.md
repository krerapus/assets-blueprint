# Project knowledge management

Runtime-neutral **policy + skills** for keeping **Project Knowledge** (consumer repo) separate from **Agent Memory** (harness files). Applies across Blueprint profiles — no dedicated profile or install depth.

| Artifact | Path |
|---|---|
| Policy rule | `packs/core/harness/rules/knowledge-management.mdc` (`alwaysApply`) |
| Discovery | `discover-knowledge` |
| Assessment / onboarding | `assess-knowledge` |
| Update | `update-knowledge` |
| Review | `review-knowledge` |
| Lifecycle | `manage-knowledge` + `lifecycle.md` |
| Templates | `templates/prop.md`, `templates/adr.md` |

## Categories

| Category | Owns | Examples |
|---|---|---|
| **Project Knowledge** | Consumer repo (SoT) | `ARCHITECTURE.md`, ADRs, proposals, contracts, specs, project `docs/` |
| **Agent Memory** | Harness memory | `PLANNING.md`, `DECISIONS.md`, `RUN_LOG.md`, `HOTCACHE.md`, `LEARNING.md`, `ANTI-PATTERNS.md` |
| **Temporary Context** | Current session | Unverified notes, intermediate reasoning |

Do **not** copy architecture, ADRs, API specs, or business rules into memory. **Reference** canonical project docs instead.

## Policy responsibilities

1. **Discovery** — Inspect relevant Project Knowledge before meaningful implementation.
2. **Assessment** — On first meaningful use (or when asked), evaluate documentation conventions and semantic compatibility.
3. **Classification** — Lasting facts → Project Knowledge; task progress → Agent Memory; unverified notes → temporary.
4. **Creation** — New docs only when justified; prefer updating an existing document; respect project layout (no mandatory global tree).
5. **Update (balanced)** — After meaningful technical changes, run a documentation-impact check. Update when documented behavior, architecture, contracts, decisions, or ops procedures changed. Routine edits need no doc update — say so briefly.
6. **Review** — Draft with summary + diff; important updates stay **proposed** until human acceptance. Preserve decision history.
7. **Consistency** — Flag conflicts/outdated knowledge; do not silently “fix” without review.

## Existing convention first

Blueprint defines principles, not a mandatory project doc layout.

- Respect usable existing conventions; judge **semantic** compatibility, not exact filenames.
- Different formatting alone is not incorrect and does not force migration.
- Suggest migration only with meaningful benefit and evidence.

## Suggest First onboarding

When Agent Memory has no `knowledge_assessment:` pointer (or the user asks to reassess):

1. `discover-knowledge` — find existing docs and conventions.
2. `assess-knowledge` — dimensions: structure, naming, template, status, consistency, traceability, maintainability.
3. Present a short assessment; **Suggest Improvement** or **Keep Existing**.
4. For suggestions: **Accept** / **Reject** / **Defer** — never block normal work on formatting alone.
5. Accept → draft migration via `update-knowledge` + `review-knowledge` before treating as accepted.
6. Record a one-line pointer in memory (prefer `HOTCACHE.md`):  
   `knowledge_assessment: keep|accepted_pending_review|rejected|deferred` · date · note.  
   Do not re-pitch the same rejected/deferred suggestion without user request or material change.

## Lifecycle after technical work

```text
discover → implement/design → documentation impact check
    → no impact: report none needed
    → impact: update-knowledge (draft + diff) → review-knowledge → human accept
    → selective memory pointers only
```

Report **implementation status** and **documentation status** separately:

- `none needed` | `drafted` | `awaiting review` | `accepted`
- Implementation complete ≠ documentation accepted

## Proposal and ADR

When the project uses them (templates projected with engineering/product):

```text
Requirement → PROP → technical review → Approved
  → ADR only if an architectural decision is required
  → Implementation → documentation impact check → update / review
```

Accepted ADR means the **decision** is approved, not that implementation is done.

PROP statuses: `draft` \| `proposed` \| `approved` \| `rejected` \| `superseded`  
ADR statuses: `proposed` \| `accepted` \| `superseded`

## Skills (summary)

| Skill | Role |
|---|---|
| `discover-knowledge` | Targeted SoT discovery + summary |
| `assess-knowledge` | Compatibility assessment; Suggest First |
| `update-knowledge` | Impact check + draft create/update + reviewable diff |
| `review-knowledge` | Accuracy, consistency, completeness, duplication, history |
| `manage-knowledge` | Onboarding + lifecycle orchestration |

Inventory: [skills.md](skills.md).

## Non-goals

- Universal documentation directory structure  
- Auto-reformat or mandatory Blueprint ADR/PROP adoption  
- Blocking work on formatting differences  
- Obsidian / external KM dependency  
- Duplicating specs into Agent Memory  
- A separate knowledge profile or install depth  
