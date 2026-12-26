---
name: synaptik-components
description: Plan, design, implement, or review Synaptik components using Utility Belt behavioral contracts, dependency resolution, lifecycle, resource ownership, and ProcessManager orchestration.
---

# Synaptik components and lifecycle

During ticket planning, design, or decomposition, use only the relevant guidance below.
Choose the dependency contracts, resource owners, and lifecycle operations. Identify
which collaborators vary independently. Specify acceptance criteria for receiver binding,
concurrent transitions, or cleanup as applicable.
For planning alone, stop at the plan without writing code or running tests. During
implementation or review, implement or verify the selected contracts and scenarios.

Apply `component-design` and `typescript-components`. For ambiguous or conflicting guidance,
use `decision-discovery` with both repositories' scope documents. If a needed skill is missing,
stop and ask the developer how to proceed.

Apply Utility Belt ADRs 0001, 0003, 0004 and EDR 0002 when adopting or extending those
abstractions. Synaptik ADR 0010 adds transport lifecycle requirements.

For discovery, use `docs/decisions/README.md` and `docs/decisions/0000-scope-and-authority.md` in
`sektek/synaptik` and, for adopted abstractions only, `sektek/utility-belt`.
Keep general and TypeScript guidance unless explicitly superseded in scope.

## Resolve dependencies once

Find the existing Utility Belt contract before defining a new one. For a single operation,
Utility Belt must provide three types. The function type owns the signature, the behavioral
interface references it as a named property, and the component union accepts either form.
Consumers needing only that operation should accept the union. For example, given
`ProviderFn<R>`, expose `get: ProviderFn<R>` on `Provider<R>` and accept
`ProviderComponent<R>` (function or provider) when only that operation is needed.
Multiple required operations need no artificial function equivalent.

Resolve once during initialization, typically in the constructor. Store the callable from
`getComponent(opts.provider, 'get')`, binding object methods to their receiver. Test a bare
function and a method reading instance state. Inspect the invocation path for repeated
resolution, rebinding, or branching on representation. It must only call the stored function.

## Select the lifecycle contract

Use Startable for initialization, Stoppable for shutdown, Service for both, and none
when neither is needed. A buffer that only flushes on shutdown needs Stoppable.
Implement the contract independently of ProcessManager. Use EventEmitter3 for component
events. Do not use native or alternative emitters or assume native Node.js semantics.

| Transition | Success | Failure with associated error |
| --- | --- | --- |
| start() | `service:started` | `service:startError` |
| stop() | `service:stopped` | `service:stopError` |

Report completion or failure to callers and emit one outcome per attempted transition.
Coalesce concurrent calls to the same operation. Repeating a completed start while running
or stop while stopped must neither repeat work nor emit again. Test a failed start with
a listener attached and confirm the caller still receives the failure. Restart support
after shutdown is a separate capability.

Without a manager, race two starts and then two stops. Verify one transition and one
outcome event per pair. Force shutdown failure separately and check both the caller's
error and the error carried by the single `service:stopError` notification.

Only require transport lifecycle operations for actual initialization or cleanup needs.
For managed transports, finish initialization before announcing startup. Manage owned resources
such as polling loops. Leave externally managed connections under their owner's control.
Specify calls outside the operational window and what happens to in-flight work on stop.

## Orchestrate only when needed

ProcessManager is itself an idempotent Service. Emit its own orchestration outcomes
without forwarding child events. Invoke only operations each child supports.

- Test a nested manager alongside start-only and stop-only children. Check each phase
  skips unsupported operations and each manager reports only its own outcomes.
- Configure start and stop independently for registration or reverse order, defaulting
  each to registration order. Order controls submission. Concurrent strategies may finish out of order.
- Allow separate strategies defaulting to a shared strategy, serial by default. Support
  per-component timeouts for both phases.
- Default rollback to off. When enabled, stop successfully started children using the
  configured shutdown order and strategy. Force a rollback failure in a test and verify
  it is reported alongside the original startup failure, which stays primary.
- Only the root manager handles SIGINT and SIGTERM to initiate shutdown where supported.
  Keep orchestration usable without signals.
