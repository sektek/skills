---
name: decision-discovery
description: Clarify a cited engineering or architecture decision, determine which ADRs or EDRs apply, or resolve conflicting guidance from authoritative sources. Read only.
---

# Discover applicable decisions

Use engineering skills directly for routine planning, design, implementation, and review.
Look up decisions when a citation needs clarification, scope is uncertain, guidance conflicts,
or a task requires discovery. Start with the specific question and affected behavior.

## Locate the authority

1. Read project governance and follow its references to organization, team, and project
   architecture and engineering decision indexes. Identify affected languages from source
   and configuration. Limit language-specific research to the affected parts.
2. For SEKTEK projects, use the authoritative GitHub repository `sektek/engineering`.
   Start with the general index `README.md` and follow its relevant language indexes.
   For TypeScript, use `typescript/README.md` and its scope document
   `typescript/decisions/0000-scope-and-authority.md`. That document governs the scope
   and is not an EDR. For other projects, use their designated sources.
3. Use an authoritative checkout at the applicable revision or retrieve the indexed
   records from the source repository. Open only relevant records and any necessary
   supersession or governance references. Qualify each identifier by authority, scope,
   and record kind. General EDR 0002 concerns flow tests. TypeScript EDR 0002 concerns
   constructors. A bare number alone cannot distinguish them.

## Apply the record

Check status and supersession under the source's lifecycle rules. Follow replacements.
Do not enforce proposals as accepted decisions. Read the decision and relevant guidance
for requirements, recommendations, exceptions, and rationale. Prefer the authoritative
record over a skill summary.

Apply documented precedence. In SEKTEK projects, language decisions can refine or
explicitly supersede general decisions within that language. Applicable organization,
team, or project decisions take precedence within their stated scope. Keep general
guidance elsewhere. Never infer precedence from numbering or recency alone.

Return the answer with source, scoped identifier, status, and the reason it applies.
If access fails, report the unavailable source and what remains unverified. If material
ambiguity or conflict remains, state the competing readings and ask for clarification
before relying on either. Continue independent work. Do not treat missing access as evidence of the absence
of policy.

Keep discovery read-only. Leave drafting, modification, and approval to a separate
documentation task. Interpreting a decision requires no authoring or ticket workflow.
