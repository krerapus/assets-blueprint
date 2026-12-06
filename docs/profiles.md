# Blueprint profiles

Profiles (also called blueprints) are the TUI choices when you run `blueprint install`. They share the same core harness and differ by **extra commands, skills, templates, and (for research) vault seed**.

```text
default
├── engineering  (+ optional --overlay gitlab)
├── product
└── research     (+ vault seed into TARGET_DIR)
```

| Profile | Best for | Extra vs `default` |
|---|---|---|
| **`default`** | Any repo / general use | `/start`, `/review`, safety + task-execution rules, memory templates, base skills |
| **`engineering`** | Day-to-day coding + review/commit | Adds `/commit`, `refactor-code`, review prompt, ADR template; optional **GitLab** overlay (`/pr`, `/prerequisite`, `/fix-comment`, `/sync-dev`) |
| **`product`** | Early product / discovery work | Adds **PRD** + **ADR** templates; light branch defaults (`integration_branch: main`) |
| **`research`** | Obsidian vault / research folder | Projects **Research Vault seed** (`_config/`, `raw/`, `sources/`, …) into `TARGET_DIR`; research-domain skills deferred to M1 |

Formerly named `startup` — use **`product`**. The CLI still accepts `startup` as an alias and rewrites it to `product` in state.

## Choosing at install

```bash
blueprint install default --runtime all --target /path/to/repo
blueprint install engineering --overlay gitlab --runtime all --target /path/to/repo
blueprint install product --runtime cursor --target /path/to/repo
blueprint install research --runtime cursor --target /path/to/vault
```

Interactive TUI: pick target → **install** → blueprint → overlay → runtime → skill-mode.

Runtime (`cursor` / `claude` / `codex` / `all`) is **where** harness files are projected, not which profile content you get. Research **seed** lands at the vault root (not under `.cursor/`).

## Switching after you already installed

Re-running install with a different profile updates `.agent-blueprint.yaml` `blueprint:` and re-projects managed files. Switch removes **Blueprint-managed exclusive extras** from the previous profile (e.g. product `prd.md`, GitLab overlay commands). Research vault seed is **not** deleted on switch away.

```bash
# CLI
blueprint switch product --target /path/to/repo
blueprint switch research --target /path/to/vault
# or re-install explicitly:
blueprint install engineering --runtime all --target /path/to/repo
```

Interactive TUI: choose **switch** (or run **install** again and pick another blueprint). Current runtimes / skill-mode from state are reused unless you change them.

Notes:

- Memory files (`PLANNING.md`, …) are not wiped.
- `sync` / `update` keep the **current** profile from state; they do not ask you to switch.

## Related

- Pack sources: `packs/core/blueprints/`
- Setup flow: [agent-harness-blueprint docs/setup.md](https://github.com/krerapus/agent-harness-blueprint/blob/master/docs/setup.md)
- Research System ideation: [agent-harness-blueprint docs/ideation/](https://github.com/krerapus/agent-harness-blueprint/blob/master/docs/ideation/)
