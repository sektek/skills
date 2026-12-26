---
name: synaptik-transports
description: Plan, design, implement, or review Synaptik Transport Channels and Transport Gateways, including delivery guarantees, batching, codecs, acknowledgement, recovery, and resource ownership.
---

# Synaptik transport boundaries

During ticket planning, design, or decomposition, use only the relevant guidance below.
Define send completion or receipt guarantees and identify independently configurable
policies. Specify acceptance criteria for supported modes, failure timing, and any owned
resources that need cleanup.
For planning alone, stop at the plan without writing code or running tests. During
implementation or review, implement or verify the selected contracts and scenarios.

Apply `synaptik-flows` for handler and gateway contracts, `synaptik-observability` for
notifications, and `synaptik-components` for lifecycle. Use `flow-testing` for assembled
application flows. If a needed skill is unavailable, stop and ask the developer how to proceed.

Use `decision-discovery` for ambiguity or conflicts in `sektek/synaptik` ADRs 0006,
0008, 0010–0012 and EDR 0009. Retain inherited channel and gateway requirements.

For discovery, use `docs/decisions/README.md` and `docs/decisions/0000-scope-and-authority.md` in
`sektek/synaptik` and, for adopted abstractions only, `sektek/utility-belt`.
Keep general and TypeScript guidance unless explicitly superseded in scope.

## Define the handoff

Draw the producing and receiving flows separately. A logical boundary can be in memory,
synchronous, and transient. Neither side can assume a Synaptik peer.

- A Transport Channel ends the producing flow. Compose another channel for local continuation.
  Document the delivery boundary and when `send` completes. A broker may require confirmation,
  while a job queue may complete delivery upon accepting a job.
  - Blocking `send` stays pending until the configured delivery outcome is known. Propagate
    delivery failure to that caller. Blocking alone promises no wait for consumption or processing.
  - Nonblocking `send` may complete on acceptance for deferred delivery. Communicate later
    failures through the documented failure notification contract.
  - Where applicable, configure blocking independently of batching.
- A Transport Gateway starts a new flow via its required handler. Keep receipt mechanics
  out of downstream contracts. Document how propagation success and failure map to supported
  acknowledgement, rejection, and redelivery operations. Keep processing and receipt outcomes
  separate even when the latter depends on the former.
  Document the supported policy. Acknowledgement on receipt and acknowledgement after
  successful propagation are both valid where available. An adapter need not offer both.
  A job gateway may propagate failure to the executor to trigger its retry policy.
- Keep native retry and redelivery available even with custom recovery. Allow independent
  configuration of acknowledgement, rejection, recovery, destination selection, and delivery
  where applicable. Supply sensible transport defaults.

## Separate conversions

Serialization encodes data for transport. Deserialization decodes it. Transformation maps
between event and transport data structures using relevant metadata. Supply that metadata
to transformers. Allow independent replacement of each applicable step with common defaults.
Omit serialization, deserialization, and transformation when the transport does not need
them. Let the transport determine the steps and ordering without prescribing interface
names or provider types. Retain other defaults when replacing one step, provided adjacent
input and output contracts still match. For example, swap decoders while preserving the
transformer's input shape. Where headers exist, change header mapping without replacing
a compatible body encoder.

## Verify the promises

Hold delivery pending, then fail it. Verify blocking send waits and rejects. Repeat with
nonblocking acceptance and verify the completed call stays successful while the failure
notification arrives. Vary batching separately. For each supported acknowledgement policy,
fail propagation. With acknowledgement on receipt, verify it already occurred. With
acknowledgement after success, verify it is withheld. Check rejection or redelivery
against the configured policy.

Assert processing success separately from a later acknowledgement failure.
For managed transports test startup readiness, calls outside the active
lifecycle, and shutdown with pending work. Check an injected externally owned connection
remains usable after shutdown without a ProcessManager.
