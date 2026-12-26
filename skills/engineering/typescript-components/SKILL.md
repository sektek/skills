---
name: typescript-components
description: Plan, design, write, or review TypeScript components, classes, constructor options, object and function types, and typed event notifications. Apply only to TypeScript code.
---

# TypeScript components

Source EDRs include TypeScript 0001–0004 and general 0010.
For clarification, uncertain scope, or conflicting guidance, use `decision-discovery`.
If needed but unavailable, stop and ask the developer how to proceed.

During planning or design, inspect public signatures and callers for compatibility impact.
Choose declarations, constructor options, access and extension points, and serialization
contracts as applicable. Specify failure criteria. When typed notifications are needed,
include what callers observe with and without listeners in the acceptance criteria.
For planning alone, make no edits unless explicitly asked to save the plan or to create
or update planning tickets. Do not implement changes, provision infrastructure, run tests,
commit, or publish code. During implementation or review, apply the requirements below
and distinguish planned checks from actual results.

Extend general engineering guidance within TypeScript. Honor applicable organization, team,
and project decisions first. Inspect callers, subclasses, and existing public signatures
before changing a contract. Flag compatibility impact and update affected callers.

## Choose the declaration

Use `interface` for object contracts intentionally designed for extension or class
implementation. Use it for both extensible base options and specialized options extending
them. Intent is enough before the first implementation exists. Hypothetical future use
alone is insufficient. Use `type` for everything else, always for function signatures.

Constructors accepting arguments must take a single options object named `opts` with an
explicitly defined type or interface, even for one dependency or configuration value.
Supply sensible defaults where possible and require inputs that lack them.
Leave no-argument constructors
alone. Value objects may take one or two clear intrinsic values positionally. Three or more
arguments require options. Follow externally mandated signatures where they differ,
including required error constructor signatures.

```ts
interface Provider<T> {
  get(): Promise<T>
}

interface ProviderOptions {
  timeoutMs: number
}

interface HttpProviderOptions extends ProviderOptions {
  url: string
}

type Point = { x: number; y: number }
type LoadPoint = () => Promise<Point>
type StaticOptions = { value: Point }

class StaticProvider implements Provider<Point> {
  private readonly value: Point

  constructor(opts: StaticOptions) {
    this.value = opts.value
  }

  async get() {
    return this.value
  }
}
```

The provider is a class contract. HTTP options specialize a deliberate extension point.
Static options describe only the inputs to one constructor. Keep them a type even though
TypeScript would also accept an interface.

Use `private` internally and `protected` for intentional subclass access. Avoid accessors
whose only purpose is preserving hard privacy. Reserve new `#` fields for a specific, demonstrable
benefit from runtime enforcement, such as preventing subclass field collisions.
Migrate existing fields only for a practical benefit. Define
an explicit serialization contract and benchmark performance claims on representative workloads.

## Check notifications

Components should expose events for operationally significant actions, lifecycle changes,
or outcomes consumers need to observe independently. Skip events when the invocation
contract suffices. Expose cache hits and misses on a caching provider when callers need
that visibility. Keep those events off the general Provider contract. Use a Node.js-compatible emitter,
type event names and listener argument tuples, and document exactly when each event fires.

For a write, verify that success fires only after persistence succeeds. If failure is
announced, test with and without listeners. Preserve the caller's failure and relevant
cause in both cases. Account for special unhandled `error` event behavior. Define how
background failures reach observers when there is no waiting caller.
