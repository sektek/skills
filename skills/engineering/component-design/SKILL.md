---
name: component-design
description: Design, implement, refactor, or review software components and their composition, including dependency injection, extension points, failure handling, and production callbacks.
---

# Component design

Apply more specific organization, team, project, and language decisions within their scope.
Trace a real caller through the changed behavior. Identify what the caller supplies, what it
observes, and which decisions could change independently.

## Choose boundaries

- Give each component one responsibility. Separate retrieval from processing when each can
  change or be tested independently, even with one consumer. Avoid size quotas.
- Inspect existing contracts first. Reuse one when responsibility, role, and behavior match,
  even if the implementation has a more specific name. Keep distinct roles separate even
  when their signatures match.
- Prefer one operation. Explain in design or review why a new contract is needed or how
  consumers benefit from additional operations. A separate decision record is unnecessary.
- Inject collaborators. Default to common behavior when meaningful and require explicit
  input otherwise. For each demonstrated or reasonably anticipated customization, check
  that callers can replace just that behavior and compose overrides while retaining other
  defaults. Avoid speculative switches.
- Put components with identifiable reuse in shared scope. Group wiring into named functions
  that reveal the overall flow first. Update guides when relationships or execution paths change.

For example, if callers vary retry timing independently of retry eligibility, let them supply
a delay function while keeping the default eligibility check. Test both that combination and
a custom eligibility check with default timing.

## Trace failure and readability

Test what callers observe when a dependency fails. Propagate failures using the contract's
conventions, preserving relevant details across translations. Only recover or suppress when
the contract defines that behavior. Logging or notifying alone still requires propagation.
Define an observable failure channel for background work.

Limit production inline functions to one expression across any number of lines. Extract
complex expressions or meaningful responsibilities by name. Multi-statement callbacks are
fine in tests and prototypes. Refactor prototypes before shipping.

Improve names and structure before commenting. Explain only non-obvious reasons, including
deliberate performance tradeoffs. Keep directives as needed and reserve section markers for
justifiably long code. Keep TODOs, FIXMEs, ticket references, and history out of code.
Track work in issues, development context in pull requests, and architectural rationale in
decision records. Document consumer guarantees and constraints in API docs.

In review, tie findings to a concrete caller, failure path, or change that would force
unrelated edits. Suggest the smallest correction that addresses it.
