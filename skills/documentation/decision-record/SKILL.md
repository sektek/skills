---
name: decision-record
description: Write, revise, or review decision records that preserve a decision, its context, alternatives, rationale, consequences, and lifecycle. Provides shared guidance for specialized decision record skills.
---

# Decision record

Record a consequential choice and why it was made so future readers can understand and revisit it without reconstructing the original discussion.

Apply the `technical-writing`, `markdown-authoring`, and `documentation-environment` skills. Resolve placement, naming, and indexing using the environment skill's precedence rules. If a required skill is unavailable, stop and ask the developer how to proceed.

## Establish scope and intent

- Identify the decision, its intended audience, and the authority and scope under which it applies.
- Inspect existing records, templates, indexes, and applicable organizational, team, and project conventions before choosing placement, identifiers, or status vocabulary.
- Use `engineering-decision-record` for engineering practices and standards, or `architecture-decision-record` for architectural choices. When called by a specialization, apply its guidance without invoking it again.
- Distinguish an open question from a proposed or approved decision. Ask the developer to resolve material ambiguity; do not infer approval from a request to write a record.
- Keep one coherent decision per record. Link related decisions rather than duplicating them.

## Discover applicable decisions

- Read project governance documents and follow their references to authoritative
  decision repositories or indexes.
- Identify the languages affected by the work from project configuration and
  source files. Read the general decision index and any applicable language
  indexes identified by the authoritative repository.
- Apply the scope and precedence rules documented by those sources. In
  multi-language projects, distinguish shared decisions from those applicable
  only to a particular language.
- Use the relevant scope's numbering sequence and index when creating records.
  Identical numbers in separate scopes do not identify the same decision.
- Report inaccessible authoritative sources or unresolved precedence conflicts
  rather than assuming that no applicable decisions exist.

## Write the record

Follow the established local template. In its absence, use these sections, adapting headings to the decision type:

- **Title and metadata:** a descriptive title, status, date, and identifier if applicable.
- **Context:** the problem, constraints, and relevant facts at the time of the decision.
- **Decision:** the selected approach, stated explicitly, with its scope.
- **Rationale:** why the choice fits the context and how it compares with alternatives actually considered.
- **Consequences:** benefits, costs, risks, limitations, and resulting obligations.
- **Reconsideration:** conditions that would justify revisiting the choice, when known.

Do not invent alternatives, evidence, historical motivations, or consensus. Distinguish observed outcomes from expected consequences. Keep implementation tasks in their appropriate tracking system and link them when useful.

## Maintain the record

Use local lifecycle conventions. If none exist, use Proposed, Approved, Rejected, and Superseded as applicable. Default new unapproved decisions to Proposed. Change status only with evidence of the appropriate decision or explicit authorization.

Preserve the original rationale of approved records. Correct factual or editorial errors without changing the decision; record substantive changes in a new decision and cross-reference the superseded record. Update the existing index if applicable.

## Review

Check that the decision is explicit, the rationale is grounded in available evidence, alternatives and consequences are represented fairly, and scope and status are accurate. Verify links and consistency with related records. Report unresolved questions and any conflicts with authoritative decisions rather than silently resolving them.
