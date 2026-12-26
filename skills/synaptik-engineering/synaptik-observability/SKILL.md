---
name: synaptik-observability
description: Plan, design, implement, test, or review Synaptik component notifications, canonical event and transport contracts, and local and downstream outcomes.
---

# Synaptik observability

During ticket planning, design, or decomposition, use only the relevant guidance below.
Map each observable outcome to its owner and canonical contract. Identify where variable
policies change timing. Specify acceptance criteria for expected notifications and those
that would falsely imply success or misattribute failure.
For planning alone, stop at the plan without writing code or running tests. During
implementation or review, implement or verify the selected contracts and scenarios.

Apply `typescript-components` for typed events and `synaptik-components` for lifecycle
notifications. For unclear requirements use `decision-discovery` with Synaptik ADRs
0002, 0003, 0011, 0012 and Utility Belt EDR 0002. If a needed skill is missing, stop
and ask the developer how to proceed.

For discovery, use `docs/decisions/README.md` and `docs/decisions/0000-scope-and-authority.md` in
`sektek/synaptik` and, for adopted abstractions only, `sektek/utility-belt`.
Keep general and TypeScript guidance unless explicitly superseded in scope.

## Map each notification to an operation

1. Find the canonical event maps, payloads, emission sites, and tests in the target code.
   Code defines exact names, payloads, and conditions. Reuse canonical Synaptik contracts
   for equivalent event operations and canonical transport contracts for semantically
   equivalent transport operations, including across transports where applicable. If a
   common operation lacks a contract, define one shared contract before specializing it.
2. Synaptik strengthens TypeScript guidance by requiring meaningful component notifications
   from channels and gateways. Participation alone imposes no such duty on Providers or
   Predicates. Utility Belt components, implementations, and extensions requiring emission
   must use EventEmitter3. Never import native Node.js EventEmitter for this purpose,
   substitute another emitter, or rely on native unhandled `error` semantics.
   Keep notifications separate from sending Synaptik events.
3. Emit at the actual activity or outcome, within the component's responsibility. Keep
   downstream calls outside local instrumentation unless observing them is an explicit
   responsibility. Preserve failure propagation regardless of listeners.
4. Add specialized notifications only for additional responsibilities. Components using
   the same transport must share applicable transport contracts. Transport Channels and
   Transport Gateways must expose meaningful transport operations and outcomes alongside
   applicable Synaptik notifications. Document the guarantee of each operation.

## Test with a notification trace

Capture typed listener arguments, order where guaranteed, and the caller's result.
Use the following as semantic checks. Look up actual event identifiers in code.

| Scenario | Expected distinction |
| --- | --- |
| Receipt succeeds, decoding fails | Preserve receipt success. Report the conversion failure without claiming event processing. |
| Processing succeeds, response write fails | Preserve processing success and report transport failure separately. |
| A batch accepts an event and later flushes | A queue notification is optional. If emitted, it represents acceptance only. Delivery notifications reflect actual outcomes even after send returns. |
| Publication succeeds | Never imply consumer receipt or processing beyond the documented guarantee. |
| A filter passes and its destination fails | Propagate the rejection without attributing it to predicate evaluation. |
