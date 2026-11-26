# Knowledge lifecycle workflow

## Onboarding (Suggest First)

```text
First meaningful project interaction
                 |
                 v
        knowledge_assessment
        pointer in memory?
                 |
          +------+------+
          |             |
         Yes            No
          |             |
          v             v
   Use existing    discover-knowledge
   convention              |
                           v
                    assess-knowledge
                           |
                    +------+------+
                    |             |
                 Keep         Suggest
                    |             |
                    v             v
                 Continue   Accept / Reject / Defer
                    |             |
                    |        Accept → update + review
                    |        Reject/Defer → keep; no re-pitch
                    +------+------+
                           |
                           v
                    Continue work
```

## Task lifecycle

```text
Task / Requirement / Technical Change
                 |
                 v
          discover-knowledge
                 |
                 v
         Execute or Design Work
                 |
                 v
       Documentation Impact Check
                 |
          +------+------+
          |             |
       No impact      Impact found
          |             |
          v             v
       Continue     update-knowledge
                         |
                         v
                    Draft Diff
                         |
                         v
                   review-knowledge
                         |
                    +----+----+
                    |         |
                  Revise    Human accept
                    |         |
                    +----<----+
                              |
                              v
                 Selective memory pointers
                              |
                              v
                         Complete
```

## Proposal / ADR (when the project uses them)

Templates (projected with engineering/product profiles): `templates/prop.md`, `templates/adr.md`.

```text
Requirement → PROP (prop.md) → Technical review → Approved
    → ADR (adr.md) only if architectural decision required
    → Implementation
    → Documentation impact check → update / review
```

Accepted ADR means the **decision** is approved, not that implementation is done.

PROP frontmatter `status`: `draft` | `proposed` | `approved` | `rejected` | `superseded`  
ADR frontmatter `status`: `proposed` | `accepted` | `superseded`
