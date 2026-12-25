---
name: synaptik-transports
description: Build or review Synaptik Transport Channels and Transport Gateways, including delivery, batching, codecs, acknowledgement, recovery, and resource ownership.
---

# Synaptik transport boundaries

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
  Where supported, allow acknowledgement on receipt or after successful propagation.
  A job gateway may propagate failure to the executor to trigger its retry policy.
- Keep native retry and redelivery available even with custom recovery. Allow independent
  configuration of acknowledgement, rejection, recovery, destination selection, and delivery
  where applicable. Supply sensible transport defaults.

## Separate conversions

Serialization encodes data for transport. Deserialization decodes it. Transformation maps
between event and transport data structures using relevant metadata. Supply that metadata
to transformers. Allow independent replacement of each applicable step with common defaults.
Let the transport determine necessary steps and ordering without prescribing interface
names or provider types. Retain other defaults when replacing one step, provided adjacent
input and output contracts still match. For example, swap decoders while preserving the
transformer's input shape. Where headers exist, change header mapping without replacing
a compatible body encoder.

## Verify the promises

Hold delivery pending, then fail it. Verify blocking send waits and rejects. Repeat with
nonblocking acceptance and verify the completed call stays successful while the failure
notification arrives. Vary batching separately. Fail propagation under both acknowledgement
policies. Check that receipt acknowledgement already occurred in the first case and that
success-based acknowledgement is withheld in the second. Check rejection or redelivery
against the configured policy.

Assert processing success separately from a later acknowledgement failure.
For managed transports test startup readiness, calls outside the active
lifecycle, and shutdown with pending work. Check an injected externally owned connection
remains usable after shutdown without a ProcessManager.
