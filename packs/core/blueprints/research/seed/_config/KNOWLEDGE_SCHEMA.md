# Knowledge schema

## Source

- Stable `source_id`, title, URL/path, type, captured_at, approved_at
- Lives under `sources/<type>/`

## Concept / entity / topic

- One primary note under `knowledge/concepts|entities|topics/`
- Frontmatter: `id`, `aliases`, `related`, `sources[]`, `updated`

## Synthesis

- Cross-cutting notes under `knowledge/synthesis/`
- Must list contributing `source_id`s and open questions

## Evidence claim

- Statement + confidence + evidence refs (paths) + limitations
