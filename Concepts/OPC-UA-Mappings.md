# OPC UA Mappings

Detailed in Part 6 — where the abstract Services ([[OPC-UA-Services]]) and Security model ([[OPC-UA-Security]]) finally hit the wire. Three independent axes combine into a **StackProfile**; two applications can only talk to each other if they share one:

- **DataEncoding** — OPC UA Binary, XML, or JSON
- **SecurityProtocol** — how OpenSecureChannel/CloseSecureChannel actually apply crypto (OPC UA Secure Conversation, or transport-delegated via TLS)
- **TransportProtocol** — OPC UA TCP, HTTPS, or WebSockets

Concrete StackProfiles are enumerated in Part 7. This spec explicitly notes that Parts 1–5 alone are **not enough to build an interoperable application** — Part 6 is where the actually-required implementation detail lives.

## Data encoding

- **23 built-in types** underlie all three encodings (Boolean, SByte..UInt64, Float, Double, String, DateTime, Guid, ByteString, XmlElement, NodeId, ExpandedNodeId, StatusCode, QualifiedName, LocalizedText, ExtensionObject, DataValue, Variant, DiagnosticInfo). `Variant` is the universal container (any built-in type, or arrays of them, or an `ExtensionObject`) but **cannot directly nest another Variant or DataValue** — and `ExtensionObject`/`Variant` nesting depth must be supported to at least 100 levels by any decoder, a defense against stack-overflow attacks via deeply nested payloads.
- **`ExtensionObject`** carries any Structured/Union DataType value plus an identifier for its encoding — this is how a decoder that doesn't recognize a custom Structure can still skip over it safely (length-prefixed) instead of failing.
- **String forms for NodeId/ExpandedNodeId/QualifiedName** — useful wherever a Node reference needs to exist outside an active Session context (config files, database columns, log lines): `ns=<index>;i=<id>`, `nsu=<namespace-uri>;s=<string-id>`, `g=<guid>`, `b=<base64-opaque>`; ExpandedNodeId adds `svr=<index>;` / `svu=<uri>;` for cross-Server references. Example: `nsu=http://widgets.com/schemas/hello;s=水 World`.
- **JSON encoding** has two variants tuned for different consumers: **CompactEncoding** (omits default-valued fields — smaller, meant for cloud/PubSub consumers who don't need decode fidelity) and **VerboseEncoding** (includes everything, meant for JS/OPC UA-native Clients that need full fidelity). A **RawData** mode (Part 14 PubSub) drops type-identifying fields entirely once a Subscriber already has the DataSet metadata out of band, trading self-description for message size.

## Security protocol mechanics

- **SecurityPolicy** bundles the actual algorithm choices behind the policy URI referenced in [[OPC-UA-Security]]: signature/encryption algorithms, key-derivation algorithm, min/max asymmetric key length, nonce length, and (newer) `SecureChannelEnhancements` (enables channel-bound signatures — ties a CreateSession/ActivateSession signature to the specific SecureChannel it was made over, not just the Certificate) and `LegacySequenceNumbers`.
- **Certificate field requirements** — concrete beyond [[OPC-UA-Security]]'s conceptual model: an ApplicationInstanceCertificate's `subjectAltName` must contain exactly one URI equal to the ApplicationUri, plus every hostname/IP the Server is reachable at; `basicConstraints` `cA` flag must be `FALSE` for ApplicationInstanceCertificates (a Server SHOULD warn if it sees `TRUE`, for backward compatibility only); `keyUsage` for RSA must include `digitalSignature`+`nonRepudiation`+`keyEncipherment`+`dataEncipherment`. Certificate chains on the wire are just concatenated DER blobs, leaf-first — a receiver walks them using each certificate's own DER length prefix.
- **Time sync** — all SecureChannel/Certificate validity checking assumes NTP-level clock sync; a device that can't run NTP can bootstrap its clock from a Discovery Server's `ResponseHeader` timestamp instead. Servers doing internal TAI (atomic time, no leap-second discontinuities) must convert to UTC before it ever hits the wire.
- **JWT/OAuth2 concretely** — extends [[OPC-UA-Services]]'s Authorization Service handshake with the actual token shape: an Access Token's `aud` claim must equal the target Server's ApplicationUri (`resourceId`), `sub` identifies the user, optional `roles`/`groups` claims map to [[OPC-UA-Security]]'s Role model, and `cnf` optionally pins the token to a specific Certificate thumbprint (a stolen token is useless without also stealing the matching key). Three OAuth2 flows matter: **authorization_code** (interactive, browser-based), **refresh_token** (skip re-prompting the user), **client_credentials** (no human in the loop — machine-to-machine).
- **OPC UA Secure Conversation (UASC)** — the binary channel-security envelope. Messages are split into **MessageChunks** (type `MSG`/`OPN`/`CLO`, each chunk flagged `C`ontinuing/`F`inal/`A`borted) so encryption/signing can be applied per-chunk rather than needing the whole Message in memory first. Minimum negotiated buffer size is 8192 bytes for RSA, drops to 1024 for ECC. **Sequence numbers are per-SecureChannel, not per-SecurityToken** — they keep incrementing straight through a token renewal, which is what lets a receiver detect a replayed or dropped chunk regardless of which token secured it.

## Transport protocols

- **OPC UA Connection Protocol (UACP)** — the abstract handshake underneath any transport: `Hello` (buffer sizes, `EndpointUrl`) → `Acknowledge` (negotiated buffer sizes, capped by whichever side asked for less) → `OpenSecureChannel`. A `ReverseHello` variant lets a **Server behind a firewall with no inbound ports** initiate the socket to the Client and ask *it* to open the SecureChannel — practical for devices that can only make outbound connections.
- **OPC UA TCP** (`opc.tcp://`) — raw UACP over a TCP socket; the classic/default OPC UA transport.
- **OPC UA HTTPS** (`opc.https://`) — HTTP(S) as the transport, TLS provides transport security instead of UASC; SecurityPolicy here only governs signing the CreateSession/ActivateSession nonces, not the channel itself. Because an HTTPS connection's lifetime is unpredictable (proxies, load balancers), **the `AuthenticationToken` itself — not the connection — is what identifies a Client**, so it must be ≥32 random bytes and always sent over Sign+Encrypt. Supports all three DataEncodings via `Content-Type` (`application/octet-stream` = Binary, `application/soap+xml` = XML/SOAP, `application/json` = JSON, optionally gzip'd) and session-less invocation via HTTP `Authorization: Bearer <token>`.
- **WebSockets** (`opc.wss://`) — useful behind firewalls that only allow HTTP(S) ports; three sub-protocols negotiated via `Sec-WebSocket-Protocol`: `opcua+uacp` (binary MessageChunks, full UASC), `opcua+uajson` (JSON, no UASC — "not recommended"), `opcua+openapi` (JSON `ServiceMessageEnvelope`s, the modern REST-friendly option, with an `opcua+openapi+<accesstoken>` variant to smuggle a bearer token in the sub-protocol name since some WebSocket client libraries can't set arbitrary headers).
- **Well-known Local Discovery Server addresses** — `opc.tcp://localhost:4840/UADiscovery`, `opc.wss://localhost:443/UADiscovery`, `opc.https://localhost:443/UADiscovery`; a Server registers at `<base>/registration`, and if it needs a distinct Discovery endpoint from its main one, `<base>/discovery`.

## Security settings management (informative Annex E)

A standard `SecuredApplication` XML schema (cert store paths, trust list, rejected-certificate store, validation options) lets a third-party tool import/export an application's security configuration without needing app-specific tooling — either edited directly or round-tripped through an import/export utility.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 6: Mappings) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-6/full)
