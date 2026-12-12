---
name: documentation-environment
description: Default template for documentation placement, naming, and indexing conventions. Read when selecting where documentation belongs. A private implementation replaces it; install only one.
---

# Documentation environment

> **Default template.** These are portable defaults, not mandatory repository conventions. A private implementation may replace them. Install exactly one implementation.

## Resolve conventions

Resolve each applicable convention in this order:

1. Explicit developer instructions, subject to applicable mandatory policies.
2. Repository-specific instructions and established documentation conventions.
3. Defaults supplied by this environment skill.
4. Ask the developer when a necessary convention remains unresolved.

Repository-specific conventions may override environment defaults independently; do not require a project to replace the entire environment skill. Surface conflicting mandatory rules rather than silently choosing between them. Do not invent a directory layout.

## Documentation locations

Use these repository-relative defaults only when higher-priority conventions do not specify a location:

| Category | Default location |
|---|---|
| Documentation root | `docs/` |
| Playbooks | `docs/playbooks/` |
| How-to guides | `docs/guides/` |
| Conceptual documentation | `docs/concepts/` |
| Reference documentation | `docs/reference/` |
| Architecture decision records | `docs/decisions/` |
| Engineering decision records | `docs/decisions/` |
| Project README | `README.md` |

Resolve category paths relative to an overridden documentation root unless a category-specific path is specified. Create directories only when needed. For other categories, follow the resolution order above.

## Naming and discovery

Use descriptive kebab-case Markdown filenames. For decision records, use sequential four-digit identifiers followed by a descriptive slug (for example, `0001-select-storage.md`); inspect existing records before allocating an identifier. Update an existing relevant index or navigation entry when applicable. Prefer `README.md` for a directory index when one is needed. Do not create an index solely because this skill exists.

## What an implementation must provide

Keep the resolution order and the following sections:

- **Documentation locations:** Environment defaults for the documentation root and applicable document categories. Explicitly leave unsupported categories unspecified.
- **Naming and discovery:** File naming, identifiers, indexing, and navigation conventions where applicable.

An implementation keeps the same skill name and is the only copy installed. Project-specific overrides belong in repository instructions or established project conventions.
