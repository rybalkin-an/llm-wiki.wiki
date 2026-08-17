# OPC UA Safety

Detailed in Part 15 (2,154 lines) — a **functional safety** communication layer (SCL) built on top of ordinary OPC UA, letting safety-rated devices (up to **SIL4** / **PL e**) exchange safety-critical data over a network that itself has no functional-safety guarantees. This is qualitatively different from [[OPC-UA-Security]]: Security defends against malicious actors; Safety defends against **random transmission errors** (EMI, hardware faults, systematic bugs in the non-safety stack) — the spec explicitly does not cover security at all, assuming a separate IEC 62443 threat/risk analysis handles that layer.

## The core idea: black-channel safety

OPC UA Safety treats the entire underlying transport — the OPC UA stack, physical media, routers, switches — as an unreliable **"black channel"** that can corrupt, drop, delay, duplicate, misorder, misdirect, or insert messages, without needing that channel itself to be safety-certified. All fault detection happens in the safety application endpoints (**SafetyProvider** and **SafetyConsumer**), which layer four safety measures on top of ordinary Method calls or PubSub messages to catch every error category in IEC 61784-3's fault taxonomy:

| Error | Caught by |
|---|---|
| Corruption | CRC (data integrity check) |
| Unintended repetition | MonitoringNumber + timeout-with-receipt |
| Incorrect sequence | MonitoringNumber |
| Loss | MonitoringNumber + timeout-with-receipt |
| Unacceptable delay | timeout-with-receipt |
| Insertion | MonitoringNumber |
| Masquerade (wrong sender) | MonitoringNumber + ID set + CRC |
| Addressing (wrong recipient) | ID set |

**Crucially, only the SafetyConsumer detects errors** — a SafetyProvider can't tell if something's wrong and just answers whatever it receives; all the safety logic (and all the certification burden) concentrates in the Consumer side.

## SafetyProvider / SafetyConsumer over either transport

The same abstract SCL runs identically over both communication models from [[OPC-UA-Overview]]:
- **ClientServer** — SafetyProvider = an OPC UA Server exposing a `ReadSafetyData` Method; SafetyConsumer = the Client calling it. Request and response are the Method call's input/output arguments.
- **PubSub** — SafetyProvider publishes the `ResponseSPDU` and subscribes to the `RequestSPDU`; SafetyConsumer does the reverse. Despite the pub/sub framing, the interaction is still logically request/response — repeated publishing simulates polling.

Data flow is **unidirectional and point-to-point**: a bidirectional safety exchange needs two independent SafetyProvider/SafetyConsumer pairs, one per direction. Notably, **no clock synchronization is required anywhere** — timeliness is checked entirely with a single local timer in the SafetyConsumer, sidestepping the usual distributed-systems headache of trusting multiple clocks.

## SPDU structure and the identity/timeliness mechanism

- **RequestSPDU** (Consumer → Provider): `SafetyConsumerID`, a **MonitoringNumber (MNR)** — a fresh value on every request — and non-safety Flags. No CRC (nothing safety-critical is being asserted by the request itself).
- **ResponseSPDU** (Provider → Consumer): the actual `SafetyData` (1–1500 octets, always wrapped as a Structure even for a single value, for uniform handling), an echoed `SafetyConsumerID` and `MNR`, an `SPDU_ID` (three-part identity fingerprint), a 25-octet safety trailer including the **CRC**, and separately-carried `NonSafetyData` (diagnostic info, explicitly *not* CRC-protected and must be visibly marked non-safety to the end application, e.g. by UI color).
- **SPDU_ID** is computed by XOR-ing pieces of a `SafetyBaseID`, a `SafetyProviderID`, and a `SafetyStructureSignature` (a fingerprint of the expected SafetyData layout) — the Consumer only accepts a response whose SPDU_ID matches what it expects, which is what catches "masquerade" (wrong Provider entirely) and "addressing" (right network path, wrong logical endpoint) errors without needing the Provider to know anything about who's asking.
- The **MonitoringNumber** doubles as both a sequence check and a freshness check: a response is only accepted if its MNR matches the MNR of the *specific* request that triggered it — this alone catches replay, reordering, and stale/duplicated data from a misbehaving network element that happens to cache and resend old packets.
- A response with **all fields (including CRC) equal to zero** is defined as a no-op and must be silently ignored by both ends — a deliberate rule to make an all-zeroes garbage/uninitialized packet harmless by construction rather than something that needs explicit error handling.

## Fail-safe behavior

- **Fail-Safe Values (FSV)**: the moment the SafetyConsumer's watchdog (`SafetyConsumerTimeout`) expires without a valid, on-time, correctly-identified response, it stops forwarding real process values to the safety application and substitutes zeroed/fail-safe values instead — flagged via `FSV_Activated` so the application can react appropriately (e.g. treat as "sensor unavailable," not "value is genuinely zero").
- **Per-field quality qualifiers**: SafetyData can carry its own good/bad qualifiers per value (1 = good, 0 = bad), letting a Provider signal that some — not all — fields in a structure are currently untrustworthy, triggering fine-grained FSV substitution at the field level rather than discarding the whole payload.
- **Duration-of-demand problem**: because Provider and Consumer polling cycles aren't synchronized, a single transient "demand" value (e.g. a one-shot safety trip signal) could theoretically be missed if it doesn't happen to line up with a Consumer poll. The spec's fix: a Provider holding a demand value at its interface until **at least one or two MNR changes** have been observed (depending on whether it replays the same response or serves current values on repeat), giving a proven worst-case delivery bound of roughly **2× SafetyConsumerTimeout** — a concrete, quantified guarantee rather than "usually works."
- **Operator acknowledgment**: certain fault classes can be configured to require an explicit human acknowledgment before the SafetyConsumer will resume normal operation, rather than auto-recovering the instant the fault clears — appropriate for faults where silently resuming could itself be a hazard.

## Deployment characteristics

- Runs safely on a **single, non-redundant channel** — structural redundancy is optional (for availability), not required (for safety), because the error-detection scheme itself is what provides the safety integrity, not physical redundancy.
- Supports **dynamic membership** — safety communication partners can appear/disappear at runtime, unlike classical fixed safety-bus topologies.
- Read-only configuration Information Model (`SafetyACSet` folder, `SafetyProviderType`/`SafetyConsumerType` Objects) supports online diagnostics and offline engineering (export/import a validated safety-interface configuration between engineering tools) — but explicitly **carries no safety guarantee itself**; a human must still validate the safety application after any such transfer.
- Implementation is restricted to actual certified safety devices by default — any other use (debugging, simulation, testing) requires sign-off from a notified body.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 15: Safety) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-15/full)
