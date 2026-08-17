# OPC UA Services

Detailed in Part 4 — the abstract RPC layer Clients call and Servers implement (concrete wire encodings are Part 6). [[OPC-UA-Overview]] lists the Service Sets; this page covers their actual behavior, plus the cross-cutting behaviors in Part 4 clause 6 (security handshakes, auditing, redundancy, reconnection).

## Error model

Two levels of status: `serviceResult` (in every ResponseHeader) says whether the *call itself* succeeded — a bad `serviceResult` means a `ServiceFault` is returned instead of the normal response. A good `serviceResult` can still carry per-operation `StatusCode`s that are bad or uncertain (e.g. one Node in a 50-Node Read failed) — **Clients must check both**. Message-size limits are negotiated in `CreateSession` (`maxRequestMessageSize`/`maxResponseMessageSize`); exceeding them yields `Bad_RequestTooLarge`/`Bad_ResponseTooLarge` rather than a raw transport failure.

## Discovery Service Set

`FindServers`, `FindServersOnNetwork`, `GetEndpoints`, `RegisterServer`/`RegisterServer2`. All discovery calls are usable without message security (DoS risk explicitly acknowledged — Servers are told to precompute responses and add delay under load, per [[OPC-UA-Security]]'s message-flooding mitigation). An Endpoint's security configuration has four parts: **Server ApplicationInstanceCertificate**, **MessageSecurityMode**, **SecurityPolicy**, **supported UserIdentityTokens**. Because Discovery is unsecured, a Client must cross-check the `EndpointDescription`s it got from Discovery against the ones returned in the `CreateSession` response (same ApplicationUri, same Server Certificate, matching endpoint fields) — mismatch means close the channel; this is the concrete mechanic behind the "rogue Discovery Server" mitigation in [[OPC-UA-Security]].

## SecureChannel Service Set

`OpenSecureChannel`/`CloseSecureChannel`. Key lifetime discipline to survive clock skew and network latency without dropping valid messages:
- Client requests a new SecurityToken after **75%** of the current one's lifetime has elapsed.
- Server keeps signing/encrypting with the *old* token until it actually expires or it sees a message secured with the new one.
- Client accepts messages under an *expired* token for up to another **25%** of that token's lifetime.

A Server facing too many channels closes the oldest **unused** one (no Session attached) rather than refusing new connections outright — a targeted defense against channel-exhaustion DoS.

## Session Service Set

`CreateSession` → `ActivateSession` → (work) → `CloseSession`; also `Cancel`.
- A Session is independent of its SecureChannel: **N Sessions require the Server to support N+1 SecureChannels** (room to activate a new channel before dropping the old one), and a Server may host multiple Sessions per channel.
- `ActivateSession` is mandatory before any other call succeeds — skipping straight from `CreateSession` to, say, `Read` gets the Session closed by the Server.
- Proof of possession is mutual and nonce-based: both sides sign a nonce exchanged during `CreateSession`; the exact bytes signed differ between the newer **channel-bound** signature scheme (ties the signature to the specific SecureChannel via a `ChannelThumbprint`, used when the SecurityPolicy sets `SecureChannelEnhancements=TRUE`) and the **legacy** scheme (just Certificate + nonce) — see Part 4 §6.1.8 if implementing this from scratch.
- A Client can move an existing Session onto a new SecureChannel by calling `ActivateSession` again from the new channel — this is how short network interruptions get bridged without recreating Subscriptions (see Reconnection below).
- Changing the user identity mid-Session (calling `ActivateSession` again with a different `UserIdentityToken`) forces the Server to **re-evaluate every MonitoredItem's permissions** — a user downgrade can silently start producing `Bad_UserAccessDenied` on previously-working subscriptions.
- Server closes the oldest **not-yet-activated** Session first when it hits its Session limit — same DoS-resistance pattern as SecureChannel eviction.

## NodeManagement, View, Attribute Service Sets

- **NodeManagement** (`AddNodes`/`AddReferences`/`DeleteNodes`/`DeleteReferences`) — Server-specific side effects are explicitly allowed (adding one Node may cascade to more); deleting a monitored Node sends the Client a `Bad_NodeIdUnknown` Notification rather than silently dropping the MonitoredItem.
- **View** (`Browse`/`BrowseNext`/`TranslateBrowsePathsToNodeIds`/`RegisterNodes`/`UnregisterNodes`) — `TranslateBrowsePathsToNodeIds` is the mechanism for "programming against a type": build a BrowseName path valid on the ObjectType (e.g. `HeatSensor` under `Boiler`), then resolve it against any instance (`Boiler1`) to get that instance's actual NodeId. `RegisterNodes` is a pure performance hint — registered NodeIds are only valid for the current Session and must still resolve to the same canonical NodeId for auditing purposes.
- **Query Service Set** — deprecated as of 1.05.06, never saw adoption; informative only now (Annex B).
- **Attribute** (`Read`/`Write`/`HistoryRead`/`HistoryUpdate`) — `Read`'s `maxAge` lets a Client accept a slightly-stale cached value instead of forcing a fresh device poll (0 = force fresh, ≥Int32 max = accept any cached value). `Write` gives **no ordering guarantee** across multiple Attributes in one call and **no rollback** — partial failure is the Client's problem to reconcile. Continuation points (Browse, HistoryRead) let a Server defer large result sets across calls when a request would otherwise blow the Client's timeout hint.

## Method Service Set

`Call` — synchronous, runs to completion, returns via the Session that invoked it (if the Session dies mid-call, results are simply discarded — the underlying action still happens). Distinguishes failure at three levels: `Bad_InvalidArgument` (bad inputs, with per-argument detail in `inputArgumentResults`), a bad `statusCode` (execution failed), or `Uncertain` (failed but `outputArguments` carry an application-specific error code).

## MonitoredItem model

Four knobs per MonitoredItem: **sampling interval**, **monitoring mode**, **filter**, **queue parameters**.
- Sampling interval is "best effort" — the Server may sample faster internally but guarantees the *Client-visible* interval between values is no less than what was negotiated; a `0` request means "fastest practical," and `MinimumSamplingInterval` on the Variable caps how low the Server will ever go.
- Monitoring mode: `DISABLED` / `SAMPLING` (queues but doesn't report) / `REPORTING`.
- Queue overflow: `discardOldest` (drop the oldest queued value) vs. replace-newest; either way, the **Overflow bit** gets set on the surviving value's StatusCode `InfoBits` so the Client knows data was lost. Queue size 1 turns the MonitoredItem into a simple "latest value" buffer (discard policy is moot).
- **Triggering model**: link a cheap-to-sample "triggering item" to one or more "items to report" set to sampling-only — the report items only actually get flushed to the Client when the trigger fires, cutting wire traffic for data that's only interesting in context (e.g. report a batch of sensor values only when a state-change event fires).

## Subscription model

A Subscription batches its MonitoredItems' queued Notifications into periodic `NotificationMessage`s, delivered via a Client-supplied pool of standing `Publish` requests (not push — the Server can only reply when a `Publish` request is sitting in its queue).
- **Keep-alive**: if N consecutive publishing cycles produce nothing to send, the Server consumes a queued `Publish` request just to send an empty keep-alive with the next expected sequence number — proof the Subscription is still alive.
- **Sequence numbers**: monotonic per-Subscription, start at 1, never reused for ~50 days at 1000 msg/s — Clients use gaps to detect loss and request `Republish`.
- **Retransmission queue**: the Session buffers sent-but-unacknowledged `NotificationMessage`s (≥2× the Server's supported Publish-requests-per-Session); Clients acknowledge via the `Publish` request itself, and moves with the Subscription if it's transferred to another Session.
- **State machine**: `CLOSED → CREATING → NORMAL` (normal cyclic check) `→ LATE` (data ready, no Publish request queued to send it) `→ KEEPALIVE` (nothing to report, counting down to the next forced keep-alive) `→ NORMAL`. A Subscription with no serviced `Publish` requests for its full lifetime counter self-terminates and deletes all its MonitoredItems, emitting a `StatusChangeNotification` with `Bad_Timeout`.
- **Durable Subscriptions** (`SetSubscriptionDurable`, called before creating any MonitoredItems) — trade the normal in-memory-only queues for Server-persisted ones, for Clients with intermittent connectivity; requires the Server to also support `TransferSubscriptions` and larger lifetime/queue limits (minimums set by Part 7 Profiles).

## Security handshake mechanics (clause 6.1)

Concrete sequencing behind [[OPC-UA-Security]]'s model:
1. **Certificate validation** is a fixed ordered pipeline per Certificate in the trust chain: structure → chain-build → signature → security-policy-compliance → trust-list membership → validity period → hostname match → URI match → certificate-usage match → revocation-list-availability → revocation-status. Each step has its own StatusCode and AuditEvent type; some steps are suppressible by an administrator (and the suppression itself is always audited), others (structure, chain-build, signature, trust-list) never are.
2. **SecureChannel creation** requires both sides to already trust each other's ApplicationInstanceCertificate via a CTL (Certificate Trust List) — no channel opens with an untrusted peer, full stop.
3. **Continuous re-checks**: Certificate validity must be re-verified every time a SecureChannel's SecurityToken is renewed, not just once at connection time — a Certificate revoked mid-Session gets caught at the next renewal (roughly every 75% of the token lifetime, per the SecureChannel section above).

## Authorization Services (clause 6.2)

Two handshake shapes when a Server delegates auth to an external Authorization Service (e.g. OAuth2), both surfaced to the Client via `UserTokenPolicies` from `GetEndpoints`:
- **Indirect** — Client talks to the identity provider named by the Server's `IssuerEndpointUrl`, gets back an `IssuedIdentityToken`, hands that to the Server.
- **Direct** — a GDS-linked Authorization Service already knows every Server's ApplicationUri; the identity provider validates the user and issues an Identity Access Token, which the Authorization Service exchanges for a Server-specific Access Token.
Either way, the Server still owns and enforces Node-level Permissions itself — delegation only covers *authentication*, never *authorization*.

## Auditing (clause 6.5)

Confirms and sharpens [[OPC-UA-Security]]'s auditing model: which specific Services are audit-mandatory. `Write`/`HistoryUpdate`/state-changing `Call`s **must** audit both success and failure; read-only Services (`Read`, `Browse`, etc.) only need to audit *failures*. `TransferSubscriptions` is the one Subscription/MonitoredItem-family Service that's audit-mandatory (it changes who owns a Subscription). Certificate-validation failures always emit their own `AuditCertificateEventType` in addition to whatever Service-level audit event was already required.

## Redundancy (clause 6.6)

- **Transparent** — RedundantServerSet shares one `ServerUri`/`EndpointUrl`; Client does nothing, Failover is invisible. Requires the Servers to keep NodeIds, browse structure, EventIds, and continuation points synchronized with each other.
- **Non-transparent** — each Server has its own identity; Client must know the RedundantServerSet and act, per one of four Failover modes:
  - **Cold** — only one Server ever active; Client reconnects from scratch on failure (data gap expected).
  - **Warm** — Client connects to multiple Servers and pre-creates Subscriptions everywhere, but only activates sampling/publishing on the Active one (found via highest `ServiceLevel`).
  - **Hot** — Client actively receives from multiple Servers in parallel (either one Reporting + rest Sampling, or all Reporting), picking the highest-`ServiceLevel` Server for on-demand calls (Browse/Read/Write).
  - **HotAndMirrored** — Servers mirror Sessions/Subscriptions/continuation points/sequence numbers to each other; Client connects to exactly one, and Failover is just a new SecureChannel + `ActivateSession` — closest to transparent redundancy but Client-driven.
- **ServiceLevel** (a byte, Part 5) buckets into `Maintenance` (0), `NoData` (1), `Degraded` (2-199), `Healthy` (200-255) — Clients must prefer the highest-`ServiceLevel` Healthy Server and never fail over away from a Healthy one just because its level dropped within the Healthy band (that's load-balancing signal, not a failure signal).
- **Client Redundancy** piggybacks on `TransferSubscriptions` plus reading the active Client's Session/Subscription diagnostics from the Server — no dedicated protocol.
- **Network Redundancy** is either transparent (infrastructure-level path failover) or non-transparent (Server exposes multiple Endpoints, Client picks and reconnects).

## Reconnection procedure (clause 6.7)

The canonical recipe for surviving a dropped connection without losing data, in order: (1) new SecureChannel with the *same* security policy/cert/credentials, (2) `ActivateSession` on the existing Session (only create a new Session if this fails), (3) if a new Session was needed, `TransferSubscriptions` to move existing Subscriptions over, (4) `Republish` in a loop from the next expected sequence number until `Bad_MessageNotAvailable`, to drain anything the Server had queued before the drop, (5) if gaps remain that `Republish` can't fill, call `ResendData` (or manually re-`Read` every MonitoredItem) to resync current values rather than trying to recover history that's gone.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 4: Services) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-4/full)
