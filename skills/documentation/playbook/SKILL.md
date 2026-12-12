---
name: playbook
description: Write, revise, or review operational playbooks that prescribe repeatable procedures for humans or agents, including authorization, verification, and failure handling.
---

# Playbook

A playbook prescribes how to perform an operation safely and repeatably. Unlike a how-to guide, it defines execution boundaries and required outcomes rather than primarily teaching a reader. Authoring or reviewing a playbook does not authorize executing it.

Apply the `technical-writing`, `markdown-authoring`, `documentation-workflow`, and `documentation-review` skills. Apply `code-examples` for executable examples and `api-research` when public APIs are involved. If a needed skill is unavailable, stop and ask the developer how to proceed.

## Discover the operation

- Identify the trigger, intended operator, outcome, affected systems, and starting state.
- Inspect authoritative procedures, tooling, permissions, and policies. Do not invent commands, authorization, approval requirements, or recovery guarantees.
- Resolve placement and discovery through documentation-workflow; do not prescribe a directory.
- Distinguish established procedures from proposed ones and flag unresolved operational decisions.

## Structure the playbook

Adapt these sections to the operation; omit irrelevant sections, not necessary safeguards.

- **Purpose:** Intended outcome and scope.
- **Applicability:** When to use the procedure and when not to.
- **Prerequisites:** Access, tools, inputs, dependencies, and starting-state checks.
- **Execution constraints:** Required authorization, human-only steps, approval checkpoints, prohibited actions, and stop conditions.
- **Procedure:** Ordered actions with explicit inputs, expected results, and conditional branches.
- **Verification:** Observable success criteria and required evidence.
- **Recovery:** Failure handling, safe retry conditions, rollback where supported, and escalation.

## Writing rules

- Identify the responsible actor when responsibility matters. Never imply that possession of a playbook grants permission.
- Put safety checks and approvals before the actions they govern. Identify destructive or irreversible actions explicitly.
- Make branching, retries, partial completion, and stop conditions unambiguous. Do not assume an operation is idempotent.
- Specify how to verify the target environment before consequential actions.
- Prefer deterministic instructions and link to authoritative reference material instead of duplicating it.
- Do not embed secrets or sensitive operational data.

## Verify and deliver

Check commands, links, prerequisites, branching, permissions, success criteria, and recovery paths against evidence. Use non-mutating checks or an authorized test environment where available; do not execute consequential operations merely to verify documentation. Review with documentation-review. Report what was verified, what remains untested, and any unresolved decisions.
