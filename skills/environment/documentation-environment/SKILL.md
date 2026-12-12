---
name: documentation-environment
description: Neutral template for documentation placement, naming, and indexing conventions. Read when selecting where documentation belongs. A private implementation replaces it; install only one.
---

# Documentation environment

> **Neutral template.** No environment-specific paths or conventions are set. A private implementation replaces this skill. Install exactly one implementation.

## Resolve conventions

Resolve each applicable convention in this order:

1. Explicit developer instructions, subject to applicable mandatory policies.
2. Repository-specific instructions and established documentation conventions.
3. Defaults supplied by this environment skill.
4. Ask the developer when a necessary convention remains unresolved.

Repository-specific conventions may override environment defaults independently; do not require a project to replace the entire environment skill. Surface conflicting mandatory rules rather than silently choosing between them. Do not invent a directory layout.

## Documentation locations

No default locations are set. Resolve the documentation root and locations for playbooks, how-to guides, conceptual documentation, reference documentation, architecture decision records, engineering decision records, and other documentation categories as applicable.

## Naming and discovery

No default file naming, identifier, index, or navigation conventions are set. Follow the resolution order above. Do not create an index solely because this skill exists.

## What an implementation must provide

Keep the resolution order and the following sections:

- **Documentation locations:** Environment defaults for the documentation root and applicable document categories. Explicitly leave unsupported categories unspecified.
- **Naming and discovery:** File naming, identifiers, indexing, and navigation conventions where applicable.

An implementation keeps the same skill name and is the only copy installed. Project-specific overrides belong in repository instructions or established project conventions.
