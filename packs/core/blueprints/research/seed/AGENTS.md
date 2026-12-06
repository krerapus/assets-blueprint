# Research System

This vault is a **Research System** install via Blueprint profile `research`.

## How to work here

1. Capture into `raw/` (never discard silently).
2. Promote to `sources/` only after human Review approval.
3. Run research under `research/active/<research-id>/`.
4. Publish knowledge into `knowledge/` via Publish gates in `_config/APPROVAL_POLICY.md`.
5. Keep indexes in `indexes/` current (`HOME.md` is the map).

## Agent entry

- Shared harness: see `HARNESS.md` when present.
- Policies & contracts: `_config/`
- Templates: `templates/`
- Research-domain skills: projected into your agent runtime (`.cursor` / `.claude` / `.agents`) when packaged (M1+).

Do not put research-domain procedures into generic `default` / `engineering` / `product` profiles.
