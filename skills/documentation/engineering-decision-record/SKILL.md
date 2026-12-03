---
name: engineering-decision-record
description: Write, revise, or review engineering decision records (EDRs) for engineering practices, standards, conventions, and development policies.
---

# Engineering decision record

An EDR records a choice about how engineering work should be performed or how recurring engineering problems should be addressed.

Load and apply the `decision-record` skill for shared structure, lifecycle, and review guidance. If it is unavailable, stop and ask the developer how to proceed.

## Establish applicability

- Identify the practice being standardized and the recurring problem it addresses.
- Establish which organizations, teams, projects, languages, or kinds of work the decision applies to. Do not assume universal applicability.
- Identify existing policies and authoritative decisions. Document precedence and permitted overrides according to the applicable governance conventions; surface unresolved conflicts.
- Distinguish an engineering practice from a specific system architecture choice. Use the `architecture-decision-record` skill for the latter; if unavailable, stop and ask.

## Specify the practice

- State the expected behavior in terms that developers and agents can apply consistently.
- Distinguish requirements from recommendations and preferences. Use normative language only when the decision establishes an obligation.
- Explain the rationale and practical consequences, including costs or constraints imposed on engineering work.
- Document permitted exceptions, their conditions, and any approval requirements that have actually been established. Do not invent exceptions or enforcement mechanisms.
- Include concise examples when they clarify a boundary or prevent misinterpretation. Do not turn the record into an exhaustive implementation guide.

## Review

In addition to the shared review, check whether the practice is actionable, its scope and exceptions are clear, and a reviewer could distinguish compliance from noncompliance. Avoid treating an EDR as an implementation task or a substitute for an operational skill.
