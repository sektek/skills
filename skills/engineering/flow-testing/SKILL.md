---
name: flow-testing
description: Plan, design, add, or review end-to-end integration tests for application flow composition, HTTP or event-driven behavior changes, or application defect fixes.
---

# Flow testing

Source EDRs include general 0002.
For clarification, uncertain scope, or conflicting guidance, use `decision-discovery`.
If needed but unavailable, stop and ask the developer how to proceed.

During planning or design, trace the proposed flow through production wiring. Specify
external substitutions, self-contained infrastructure, and any required database engine
and schema. Assign the complete flow test to the composition PR. Record observable
success, failure, edge and applicable regression scenarios and CI gates as acceptance criteria.
For planning alone, make no edits unless explicitly asked to save the plan or to create
or update planning tickets. Do not implement changes, provision infrastructure, run tests,
commit, or publish code. During implementation or review, apply the requirements below
and distinguish planned checks from actual results.

Apply more specific organization, team, and project decisions first. Trace the production
entry point through composition to observable outputs. Include a complete flow test in
the same pull request that introduces the composition.

## Set up the flow

Design transport boundaries so substituting a transport leaves application logic unchanged.
Engineering time generally takes priority over execution time. Optimize test speed only
while preserving fidelity, coverage, and maintainability.

- Exercise HTTP flows through their HTTP interface. Inject inbound events directly at the
  flow boundary, bypassing the gateway. Capture delivered events with a test transport.
- Use production wiring and real internal components. Simulate external HTTP services at
  the protocol boundary so request construction and response handling still run.
- Provision isolated, production-equivalent infrastructure wherever its semantics matter.
  Run actual persistence code against the corresponding database engine and schema.
  Infrastructure definitions should allow self-contained tests without shared systems.
  If infrastructure is unavailable, report verification as incomplete and do not advance.
  A mocked store cannot
  establish that the complete flow works.

## Choose assertions

Cover success, known failures, and plausible edge interactions. Assert observable results
including emitted events. For example, submit a duplicate request through HTTP and check
the documented response, persisted state, and event count against the retry contract.

Unit-test component and independent subflow contracts, including failures, edge conditions,
and events. Controlled substitutes are appropriate at this level. Even comprehensive
unit and subflow coverage cannot replace complete flow tests.

For a defect, add a regression test through the affected flow. A wiring defect needs only
that regression test. For a defect inside a component or independently tested subflow,
also add a regression at that level. Either test or implementation may come first.

Run the relevant suites and check that CI actually ran and passed the flow tests before
advancing the change, including requesting human or agent review when review comes next.
Distinguish local results from pending, skipped, or failed CI checks.
