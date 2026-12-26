---
name: package-boundaries
description: Plan, design, or review package boundaries in applications and monorepos. Decide whether to extract a library, isolate an adapter dependency, or version packages independently.
---

# Package boundaries

Source EDRs include general 0007 and 0011.
For clarification, uncertain scope, or conflicting guidance, use `decision-discovery`.
If needed but unavailable, stop and ask the developer how to proceed.

During planning or design, inspect consumers, runtimes, and manifests. Explain dependency
isolation and versioning separately using actual needs. Specify acceptance criteria for
what each consumer can install, build, and load without unrelated dependencies.
For planning alone, make no edits unless explicitly asked to save the plan or to create
or update planning tickets. Do not implement changes, provision infrastructure, run tests,
commit, or publish code. During implementation or review, apply the requirements below
and distinguish planned checks from actual results.

Follow more specific organization, team, and project decisions. List consumers by
application, the runtime and dependencies each needs, and who must coordinate upgrades.
Do not create shared abstractions or separate packages solely for hypothetical
implementations. Make two decisions separately.

1. **Where should code live?** Keep contracts and compatible implementations together.
   Move implementations requiring otherwise unnecessary dependencies or runtimes into
   separate packages. Allow shared dependencies that serve the shared package's purpose.
   Check manifests, exports, and public types for accidental dependencies back on adapters.
2. **What needs a separate version?** Prefer one application monorepo for its services
   and libraries. Multiple deployments or consumers within that application alone do
   not justify independent versions. Favor separate versions for general-purpose libraries
   across applications. Reconsider extraction when outside use rivals internal use, or
   earlier for shared contracts that govern compatibility between applications.

For example, two workers in one application can share a release even when only one uses
a database driver. Put the driver-backed adapter in its own package if the shared contract
would otherwise pull in the driver. Verify a consumer can install, build, and load the
shared contract without the adapter, then test the worker with the adapter installed.
Explain which consumer or compatibility requirement motivates each proposed split.
