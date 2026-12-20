# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Pack versions are tracked per pack in `catalog.yaml` / `packs/*/pack.yaml`. This file records notable pack and catalog changes across releases.

## [Unreleased]

### Added

### Changed

### Fixed

## [1.5.7] - 2026-12-20

### Highlights

- `/init-project` before-work prep (`ARCHITECTURE.md`, then `CREDENTIALS.md`)
- Profile `research` with vault seed tree
- Project Knowledge Management skills and policy

### Added

- `/init-project`: before other work, write `ARCHITECTURE.md` then a concise `CREDENTIALS.md` (assessment only; no secret values)
- Core **1.5.7**: profile **`research`** (`blueprints/research/`) with vault **seed** tree (`_config/`, `raw/`, `sources/`, indexes, templates); research-domain skills deferred to M1
- Core **1.5.6**: `assess-knowledge` skill; policy onboarding (Suggest First / Accept·Reject·Defer); knowledge assessment dimensions; lifecycle onboarding diagram
- Core **1.5.5**: Project Knowledge Management — rule `knowledge-management.mdc`; skills `discover-knowledge`, `update-knowledge`, `review-knowledge`, `manage-knowledge`; doc `docs/knowledge-management.md`; templates `prop.md` + refreshed `adr.md`
- Core **1.5.4**: managed gitignore ignores `.agent-blueprint.yaml` (install state stays local)
- Core **1.5.3**: `/do` + `grill-me` Loop Engineering (requirement discovery → confirm → Decision Engine → existing skills); doc `docs/loop-engineering.md`
- `scripts/render-release-notes.sh` — compact GitHub Release notes from CHANGELOG `### Highlights` (wired into Assets Release / Pre-release)

### Changed

- `docs/knowledge-management.md` is the product SoT for Project Knowledge policy + lifecycle (graduated from ideation PROPs)
- `templates/entrypoints/HARNESS.md`: `BP:IF` / `BP:CUSTOM_BANNER` markers so CLI can emit component-filtered Custom installs (markers never left in consumer files)

## [1.5.2] - 2026-09-29

### Highlights

- Skills inventory clarified (🟦 = Blueprint-original)
- Pack version SoT is `pack.yaml` (synced with `catalog.yaml`)
- Human-triggered pack pre-release → production flow

### Added

- Root `CHANGELOG.md` (Keep a Changelog) for pack/catalog release notes
- Assets pre-release workflow and release-workflow docs for human-triggered pack publishes
- Catalog version check helper for release packaging
- Skills inventory as Skill / Intent / Notes tables; 🟦 marks Blueprint-original skills

### Changed

- Assets release pipeline aligned with CLI two-step pre-release → production flow
- Docs architecture cleanup: slim README (link CLI architecture-split), PROPOSAL marked Accepted (Wave 1)
- Drop redundant `packs/core/VERSION`; pack semver SoT is `pack.yaml` (keep `catalog.yaml` in sync for publish)
- Clearer Assets Pre-release/Release confirm errors when CLI vs pack version is confused

[Unreleased]: https://github.com/krerapus/assets-blueprint/compare/core-v1.5.7...HEAD
[1.5.7]: https://github.com/krerapus/assets-blueprint/releases/tag/core-v1.5.7
[1.5.2]: https://github.com/krerapus/assets-blueprint/releases/tag/core-v1.5.2
