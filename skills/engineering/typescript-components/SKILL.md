---
name: typescript-components
description: Write or review TypeScript classes, constructor options, object and function types, and typed event notifications. Apply only to TypeScript code.
---

# TypeScript components

Extend general engineering guidance within TypeScript. Honor applicable organization, team,
and project decisions first. Inspect callers, subclasses, and existing public signatures
before changing a contract. Flag compatibility impact and update affected callers.

## Choose the declaration

Use `interface` for object contracts intentionally extended or implemented by classes,
including extensible base options. Use `type` otherwise, always for function signatures.
A possible future subclass is insufficient reason to choose an interface.

Use one explicitly typed parameter named `opts` for dependencies or configuration, even
a single dependency. Require inputs without sensible defaults. Leave no-argument constructors
alone. Value objects may take one or two clear intrinsic values positionally. Three or more
arguments require options. Follow externally mandated signatures where they differ,
including required error constructor signatures.

```ts
type ReadText = (key: string) => Promise<string>
type ReaderOptions = { read: ReadText; prefix?: string }

class Reader {
  private readonly read: ReadText
  private readonly prefix: string

  constructor(opts: ReaderOptions) {
    this.read = opts.read
    this.prefix = opts.prefix ?? ''
  }

  get(key: string) {
    return this.read(this.prefix + key)
  }
}
```

Use `private` internally and `protected` for intentional subclass access. Avoid accessors
whose only purpose is preserving hard privacy. Reserve new `#` fields for demonstrated
runtime privacy needs. Migrate existing fields only for a practical benefit. Specify
serialized state explicitly and benchmark performance claims on representative workloads.

## Check notifications

Consider events for significant operations, lifecycle changes, or independently observable
outcomes. Skip them when the invocation contract suffices. Use a Node.js-compatible emitter,
type event names and listener argument tuples, and document exactly when each event fires.

For a write, verify that success fires only after persistence succeeds. If failure is
announced, test with and without listeners. Preserve the caller's failure and relevant
cause in both cases. Account for special unhandled `error` event behavior. Define how
background failures reach observers when there is no waiting caller.
