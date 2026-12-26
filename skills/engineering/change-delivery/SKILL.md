---
name: change-delivery
description: Plan or decompose changes into focused pull requests and stacks, prepare or verify signed Conventional Commits, review signing enforcement, or check readiness for human or agent review.
---

# Change delivery

Source EDRs include general 0002, 0005, 0006, 0012.
For clarification, uncertain scope, or conflicting guidance, use `decision-discovery`.
If needed but unavailable, stop and ask the developer how to proceed.

During planning or design, inspect repository policy and CI configuration. Outline each
PR's purpose, dependencies, and breaking changes. Record signing prerequisites, concrete
verification scenarios, and CI and review gates as acceptance criteria for each PR.
For planning alone, make no edits unless explicitly asked to save the plan or to create
or update planning tickets. Do not implement changes, provision infrastructure, run tests,
commit, or publish code. During implementation or review, apply the requirements below
and distinguish planned checks from actual results.

Check applicable organization, team, and repository decisions first. Use their specific
rules within scope. Planning or reviewing a change grants no permission to publish code.

## Plan independently verifiable changes

Give each pull request one purpose. Separate component implementation from wiring when
each can pass verification independently. Keep cohesive changes together and explain
why a larger change resists further division. Every PR must independently pass all applicable
verification, including each PR in a stack. A green stack tip cannot clear a failing base PR.
Include complete flow tests with new composition.

Use Conventional Commits for every commit, including intermediate work, and every pull
request title. Use `type(scope): summary` with optional scope. Check local release rules
before choosing a type. Inspect generated merge and squash messages too.

For breaking changes, require both `!` immediately before the colon and a
`BREAKING CHANGE:` footer explaining the impact in every breaking commit. Use the
marked subject as the PR title. Verify the squash message retains the footer even
when generated from the title.

```text
feat(storage)!: remove synchronous reads

BREAKING CHANGE: Callers must await readAsync instead of calling read.
```

## Check signing before creating commits

Every new commit by a human, agent, or service must carry an authorized cryptographic
signature. Keep enforcement independent of client and host OS. A signature establishes
signing identity. It cannot establish authorship, correctness, or whether review occurred.

- Use the repository's signing mechanism. Define each automation identity's scope
  and trace each signing request to its workload. Prefer noninteractive signing
  without distributing long-lived private keys or human credentials.
- Confirm the repository authorizes a distinct, revocable agent identity and that its
  approved signing mechanism is available. Never use a human identity for automation,
  distribute private keys to autonomous environments, or store them in source control
  or dotfiles.
- If signing is unavailable, leave the changes uncommitted and report the missing
  capability. Apply signing to every new commit, including merges, squashes, amendments,
  and rewritten commits. Verify the resulting commits after each operation.
- For existing repositories, obtain the trusted baseline from protected policy or a
  protected signed tag. Require it to be an ancestor of the evaluated commit. Never use
  timestamps as a cutoff. Verify every commit introduced since that baseline, including
  merged side branches. For a new repository check all
  commits from the first. Retain historical unsigned commits before the baseline.
- Verify incoming commits before squash or merge. Reject an unsigned incoming commit
  even if the resulting squash would be signed. Verify the integration commit too.
- Require CI to reject absent, invalid, revoked, or unauthorized signatures before
  protected branches accept changes. Check signer authorization separately from signature
  validity. Keep trust policy and enforcement under independent control and support
  identity rotation and revocation.

## Check readiness

Report verification results for each change. Confirm required CI flow tests passed before
advancing to the next stage. If review comes next, resolve failures before requesting
human or agent review. Mark missing or pending checks explicitly.
