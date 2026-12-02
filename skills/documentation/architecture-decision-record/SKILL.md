---
name: architecture-decision-record
description: Write, revise, or review architecture decision records (ADRs) for consequential system design, technology, integration, and architectural boundary choices.
---

# Architecture decision record

An ADR records a consequential architectural choice within a system and the reasoning behind it.

Load and apply the `decision-record` skill for shared structure, lifecycle, and review guidance. If it is unavailable, stop and ask the developer how to proceed.

## Establish architectural context

- Identify the affected system, components, interfaces, and boundaries.
- Establish the requirements, constraints, and quality attributes that materially influence the decision, such as reliability, performance, security, maintainability, or cost.
- Inspect relevant architecture, contracts, and existing decisions. Distinguish the current system from the proposed design.
- Use the `engineering-decision-record` skill instead when the choice concerns a general engineering practice rather than a system architecture; if unavailable, stop and ask.

## Explain the choice

- Describe the selected architectural approach and its significant boundaries or contracts.
- Compare alternatives actually considered against the relevant decision drivers. State tradeoffs and assumptions without inventing measurements or evaluations.
- Explain consequences for affected components, dependencies, operations, and evolution where relevant.
- Identify migration, compatibility, reversibility, and operational implications when they materially affect the choice.
- Record known conditions that would invalidate assumptions or justify reconsideration.
- Link supporting designs, research, and implementation work rather than duplicating detailed specifications or task plans.

## Review

In addition to the shared review, check that the architecture choice is distinguishable from its implementation details, the tradeoffs follow from the stated constraints, and the affected boundaries and consequences are clear. Flag unverified assumptions and unresolved architectural questions.
