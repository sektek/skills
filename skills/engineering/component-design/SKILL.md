---
name: component-design
description: Plan, design, implement, refactor, or review software components and their composition, including dependency injection, extension points, failure handling, and callbacks supplied during application flow composition.
---

# Component design

Source EDRs include general 0001, 0003, 0004, 0008, 0009, 0010.
For clarification, uncertain scope, or conflicting guidance, use `decision-discovery`.
If needed but unavailable, stop and ask the developer how to proceed.

During planning or design, inspect callers and existing contracts. Assign responsibilities,
choose collaborators and defaults, and identify independently testable work. Write acceptance
criteria showing which behaviors callers can replace independently and how failures reach them.
For planning alone, make no edits unless explicitly asked to save the plan or to create
or update planning tickets. Do not implement changes, provision infrastructure, run tests,
commit, or publish code. During implementation or review, apply the requirements below
and distinguish planned checks from actual results.

Apply more specific organization, team, project, and language decisions within their scope.
Trace a real caller through the changed behavior. Identify what the caller supplies, what it
observes, and which decisions could change independently.

## Choose boundaries

- Give each component one responsibility. Separate retrieval from processing when each can
  change or be tested independently, even with one consumer.
  Independent testing or reduced coupling alone
  can justify separation. Logical boundaries dictate neither packaging nor deployment.
  Avoid size quotas.
- Inspect existing contracts first. Reuse one when responsibility, role, and behavior match,
  even if the implementation has a more specific name. Keep distinct roles separate even
  when their signatures match. Never define PredicateFn in terms of CommandFn just
  to deduplicate signatures. A converter or enricher can implement Processor without
  sharing its name.
- Prefer one operation. Explain in design or review why a new contract is needed or how
  consumers benefit from additional operations. A separate decision record is unnecessary.
  A justified composite can satisfy a narrower contract structurally. Alternatively,
  pass a bound operation such as `store.keys.bind(store)` to a function consumer.
- Inject collaborators. Choose sensible defaults for the most common expected use.
  Never require callers to configure behavior with a sensible default.
  Require input when no sensible default exists. Never invent a default to make an
  input optional. For each demonstrated or reasonably anticipated customization, check
  that callers can replace just that behavior and compose overrides while retaining other
  defaults. Defaults must expose those same customization points for independently
  variable parts. Avoid speculative switches.
- Put components with identifiable reuse in shared scope. Follow consistent naming and composition
  conventions. Group wiring into named functions
  that reveal the overall flow first. Update guides when relationships or execution paths change.

For example, if callers vary retry timing independently of retry eligibility, let them supply
a delay function while keeping the default eligibility check. Test both that combination and
a custom eligibility check with default timing.

## Trace failure

Test what callers observe when a dependency fails. Propagate failures using the contract's
conventions, preserving relevant details across translations. Only recover or suppress when
the contract defines that behavior. Logging, instrumentation, and
notification alone never authorize success. Never report success after failure unless
the contract defines that handling. For example, propagate a lookup timeout instead of
returning an empty list unless the contract explicitly provides that fallback.
Define an observable failure channel for background work.

## Keep application flow composition readable

Application flow composition configures and connects components to fulfill an application
requirement, including supplying function-based components as providers, predicates,
processors, or handlers. Classify the code by its responsibility, not its location.
A class method that assembles an application flow is subject to this rule too.

Simple, single-expression inline functions are permitted when supplying component behavior
during production application flow composition. This is permission to inline simple behavior,
not a preference for inline functions over named functions or components.

If an existing function or component already satisfies the required contract, supply it directly.
Do not wrap a compatible function or component in an inline function solely to delegate to it.
A simple inline function may adapt behavior when the contracts differ, but must satisfy the
same single-expression constraint.

Do not extract a simple expression solely because it is inline. Inline functions in this scope
must consist of one expression across any number of lines. Extract multistatement callbacks,
complex expressions, or independently meaningful responsibilities into named functions or
components that can be tested independently. Unit test nontrivial extracted behavior outside
the flow. Never compress multiple statements into a complex expression just to meet the rule.

When `MyProcessor` already satisfies the processor contract, avoid this forwarding callback:

```typescript
const myProcessor = new MyProcessor();

const myComponent = new MyComponent({
  processor: event => myProcessor.process(event),
});
```

Supply the compatible component directly instead:

```typescript
const myProcessor = new MyProcessor();

const myComponent = new MyComponent({
  processor: myProcessor,
});
```

This simple inline provider is acceptable when the component's contract permits an optional
identifier:

```typescript
const component = new MyComponent({
  provider: event => event?.id,
});
```

In contrast, this flow wiring requires extraction:

```typescript
const component = new MyComponent({
  provider: event => {
    const id = event.id.trim();
    if (!id) throw new Error('Missing ID');
    return id;
  },
});
```

Supply the independently implemented and tested provider by name instead:

```typescript
import { requireEventId } from './require-event-id';

const component = new MyComponent({ provider: requireEventId });
```

Internal implementation callbacks are outside the rule, even if passed to a constructor or
function. For example, this Promise executor and timer callback implement a component's own
timeout behavior:

```typescript
let handle: ReturnType<typeof setTimeout>;
const timeout = new Promise((_resolve, reject) => {
  handle = setTimeout(() => {
    const error = new Error('Operation timed out');
    reject(error);
  }, maxWaitMs);
});

try {
  await Promise.race([promise, timeout]);
} finally {
  clearTimeout(handle!);
}
```

Do not extract these callbacks solely to satisfy the flow-composition rule. Test the component
through its contract and apply the responsibility-boundary guidance above when independently
meaningful internal behavior warrants extraction. Multi-statement callbacks are fine in tests
and prototypes. Refactor prototype flow composition before shipping.

## Document and review behavior

Improve names and structure before commenting unless the structure deliberately serves
performance. Comment only to explain otherwise unclear reasons.
Keep directives as needed and reserve section markers for
justifiably long code. Keep TODOs, FIXMEs, ticket references, and history out of code.
Track work in issues, development context in pull requests, and architectural rationale in
decision records. Never use API docs to bypass these restrictions. Document consumer
behavior, guarantees, and constraints. Omit implementation rationale, history, and repetition.

In review, tie findings to a concrete caller, failure path, or change that would force
unrelated edits. Suggest the smallest correction that addresses it.
