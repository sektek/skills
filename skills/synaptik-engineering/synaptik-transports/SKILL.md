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
  Document exactly when `send` completes and which guarantees it provides. Distinguish acceptance
  for later delivery from delivery itself. Define how later failures reach observers.
  When applicable, make blocking versus nonblocking delivery independent of batching.
- A Transport Gateway starts a new flow via its required handler. Keep receipt mechanics
  out of downstream contracts. Document how propagation success and failure map to supported
  acknowledgement, rejection, and redelivery operations. Keep processing and receipt outcomes
  separate even when the latter depends on the former.
- Preserve native retry and redelivery options. Keep extra recovery policies independently
  configurable. Provide sensible transport defaults for variable behavior, including
  destination selection, delivery, acknowledgement, and rejection where applicable.

## Separate conversions

Serialization encodes data for transport. Deserialization decodes it. Transformation maps
between event and transport data structures using relevant metadata. Supply that metadata
to transformers. Allow independent replacement of each applicable step with common defaults.
Skip unnecessary conversions. Test changing the decoder while retaining header mapping,
then changing outbound metadata mapping while keeping the encoder.

## Verify the promises

Test queued acceptance followed by failed delivery, successful processing followed by failed
acknowledgement, and a decoding failure after successful receipt. Assert each operation's
outcome separately. For managed transports test startup readiness, calls outside the active
lifecycle, and shutdown with pending work. Check an injected externally owned connection
remains usable after shutdown without a ProcessManager.
