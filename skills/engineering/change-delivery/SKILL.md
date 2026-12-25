---
name: change-delivery
description: Plan focused pull requests, prepare or verify signed Conventional Commits, review signing enforcement, or check readiness for human or agent review.
---

# Change delivery

Source EDRs include general 0002, 0005, 0006, 0012.

Check applicable organization, team, and repository decisions first. Use their specific
rules within scope. Planning or reviewing a change grants no permission to publish it.

## Plan independently verifiable changes

Give each pull request one purpose. Separate component implementation from wiring when
each can pass verification independently. Keep cohesive changes together and explain
why a larger change resists further division. Every PR must independently pass all applicable
verification, including each PR in a stack. A green stack tip cannot clear a failing base PR.
Include complete flow tests with new composition.

Use Conventional Commits for every commit, including intermediate work, and every pull
request title. Use `type(scope): summary` with optional scope and a breaking change marker
where appropriate. For example, `fix(storage): propagate failed writes`. Check local
release rules before choosing a type. Inspect generated merge and squash messages too.

## Check signing before creating commits

Every new commit by a human, agent, or service must carry an authorized cryptographic
signature. Keep enforcement independent of client and host OS. A signature establishes
signing identity. It cannot establish authorship or code correctness.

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
