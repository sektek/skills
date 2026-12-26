---
name: synaptik-flows
description: Plan, design, implement, or review Synaptik event flows, Endpoint, Processor, Channel and Gateway contracts, execution strategies, and downstream failure boundaries.
---

# Synaptik event flows

During ticket planning, design, or decomposition, use only the relevant guidance below.
Assign handler roles and trace who controls propagation. Separate independently variable
policies from scheduling. Specify acceptance criteria for successful dispatch and for
failures on each side of a handler boundary.
For planning alone, stop at the plan without writing code or running tests. During
implementation or review, implement or verify the selected contracts and scenarios.

Apply `component-design` and `typescript-components`. Use `synaptik-components` for
Utility Belt component resolution and managed lifecycle, `synaptik-observability` for
notifications, and `flow-testing` for application composition. If a needed skill is
missing, stop and ask the developer how to proceed.

For uncertainty or conflicts, use `decision-discovery` with Synaptik ADRs 0001–0004,
0007 and EDR 0005 in `sektek/synaptik`. General EDR 0010 and TypeScript EDR 0003 still apply.

For discovery, use `docs/decisions/README.md` and `docs/decisions/0000-scope-and-authority.md` in
`sektek/synaptik` and, for adopted abstractions only, `sektek/utility-belt`.
Keep general and TypeScript guidance unless explicitly superseded in scope.

## Trace ownership of the next step

Choose roles by return value and propagation responsibility regardless of flow position.
A Processor can also run independently or serve a request-reply interaction.

| Role | Operation | Who propagates next? |
| --- | --- | --- |
| Endpoint | `handle` | Nobody. Perform the terminal responsibility and return no resulting event. |
| Processor | `process` | Return the resulting event to the caller, who owns continuation. |
| Channel | `send` | The channel controls propagation and returns no resulting event. |

A channel may route, discard, transform, or distribute zero or more original or derived
events locally or externally. A terminal transport handoff is still a channel. Successful
send means only that the defined responsibility completed. Document any stronger guarantees
about forwarding, processing, persistence, or receipt. Keep handlers independent of flow
position and destination internals. Compose roles without requiring interface or class inheritance.

A Gateway originates or introduces events and owns the initiating execution boundary.
Each concrete gateway's options extend the existing `GatewayOptions<T>` and inherit
its required `handler: EventHandler<T>`. Delegate independently variable gateway duties
to configurable components with sensible defaults wherever possible.
Start propagation through that handler and handle returned
failures per the gateway contract. Leave subsequent propagation to handlers. Avoid imposing
a common runtime interface, transport, polling, or lifecycle on every gateway.

## Exercise boundaries

- Make variable behaviors independently replaceable with sensible defaults. For multiple
  events, including gateway batches, delegate individual propagations to a configurable
  Utility Belt execution strategy. Choose a suitable default. Test switching between
  serial and bounded concurrency without rewriting dispatch or building a scheduler.
- Propagate unhandled failures back to the initiating caller. Only an explicit handling
  boundary may suppress them. Test a filter with a throwing predicate, then with a passing
  predicate and a rejecting destination. Both failures should reach the caller. Only
  the first belongs in predicate error handling and instrumentation. Invoke downstream
  outside that boundary.
- Keep downstream calls inside deliberate handling or observation boundaries. An
  `ErrorTrapChannel` may suppress a downstream failure by contract. Its success says
  only that it handled the failure. A channel measuring downstream execution may wrap
  the call for timing while still propagating its failure.
- Channels and gateways must expose component events independently of flow propagation.
  Check that adding a listener leaves the failure contract intact.
