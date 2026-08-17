# OPC UA Security Model

Detailed in Part 2. Complements [[OPC-UA-Overview]]'s brief SecureChannel/Session/Profiles summary — OPC UA specifies a security *model* (mechanisms to select and configure), not a mandate for which mechanisms a given site must use; actual security requirements come from the site's own Cyber Security Management System (CSMS).

## Security objectives

Authentication, Authorization, Confidentiality, Integrity, Non-Repudiation, Auditability, Availability, and Perfect Forward Secrecy (can't derive past SymmetricKeys even if a Private Key is later compromised — provided by ECC + Diffie-Hellman).

## Threat model (Part 2 §4.3, reconciled against objectives in a summary table)

Denial of service (message flooding / resource exhaustion / application crashes), eavesdropping, message spoofing, message alteration, message replay, malformed messages, Server profiling, session hijacking, rogue Server/Publisher/Local-Discovery-Server, compromised user credentials or identity services, repudiation, message suppression, downgrade attacks, network infrastructure attacks (ARP spoofing, etc.).

Notable mitigations:
- **Message flooding**: Server does minimal processing before authentication (only `GetEndpoints`/`OpenSecureChannel` are handled pre-auth); Server can delay processing or cap concurrent channels once a threshold of bad requests is seen.
- **Resource exhaustion**: doesn't apply to PubSub (no sessions/resources allocated) — only ClientServer.
- **Downgrade attacks**: Client compares the security options seen at Discovery vs. at ActivateSession; disconnects on mismatch.
- **Rogue GDS**: Servers must only register with their configured Discovery Server, never register blindly; Clients validate via TLS server certificate and by cross-checking `EndpointDescriptions`.

## Two-layer architecture (ClientServer)

- **Application Layer** — Session-based; handles user Authentication/Authorization (Part 4 Session Services). Communicates over a SecureChannel created below it. A dropped SecureChannel doesn't necessarily kill the Session — the Client can re-establish a new SecureChannel and resume within the Session's lifetime.
- **Communication Layer** — establishes the SecureChannel: encryption (Confidentiality), Message Signatures (Integrity), Certificates (application Authentication). Perfect Forward Secrecy only when using ECC + Diffie-Hellman.
- **Transport Layer** — e.g. HTTPS can itself provide Confidentiality/Integrity (shared platform certs, no application-level auth by itself).
- **Session-less invocation** exists too (Part 4/6): Confidentiality/Integrity from the channel, user auth via an AccessToken from an AuthorizationService; restricted to encrypted channels.

## PubSub security

Two variants (detailed further in [[OPC-UA-PubSub]]):
- **Broker-less** — Confidentiality/Integrity via Symmetric Encryption + signatures; SymmetricKeys distributed by a **Security Key Service (SKS)** to a **SecurityGroup** of Publishers/Subscribers. Everyone in a SecurityGroup trusts everyone else — any member can publish or decode. Keep groups small/scoped (e.g. one controller + one HMI, not many HMIs sharing one group) to limit blast radius of a compromised member.
- **Broker-based** — same shared-SymmetricKey option available; if not used, the Broker itself sees plaintext, creating man-in-the-middle risk.
- Key rotation: typically ≥2 hours for ClientServer SymmetricKeys, ~1 hour (or more often) for PubSub given higher message rates.

## SecurityPolicies and Profiles

- A **SecurityPolicy** = signing/encryption algorithms + key derivation algorithm, announced by a Server via Discovery, selected by the Client. Normatively defined online (not just in the PDF) so they can be updated faster than doc publication cycles — important because algorithm strength degrades over time (NIST 800-57 guidance).
- **Security Mode**: `None` (testing only, disabled by default whenever any real Profile exists), `Sign`, `SignAndEncrypt`.
- Profile `None` provides no security and must be disabled by default outside test scenarios.

## Application vs. user identity

- **Application Authentication** — every ApplicationInstance has an `ApplicationInstanceCertificate` (X.509 v3), exchanged at SecureChannel establishment, checked against a **TrustList**.
- **User Authentication** — via `UserIdentityToken`: username/password, X.509 certificate, or JWT. Certificate-based tokens use a challenge-response (Server-issued Nonce, Client signs it in `ActivateSession`).
- **Authorization** — via [[OPC-UA-RoleBasedSecurity]] (Part 18 detail) — Permissions assigned to Roles, Roles granted to Clients based on Session/connection info (user auth, app auth, security mode, transport can all restrict which Roles apply). Standard Roles: SecurityAdmin, ConfigureAdmin, Supervisor, Engineer, Operator, Observer, AuthenticatedUser.
- **OAuth2/JWT** — AccessTokens (JWTs) from an external AuthorizationService can carry role claims; a GDS can host this AuthorizationService.

## Certificate management

- Self-signed vs. CA-signed: self-signed is simpler for tiny installs but the admin burden of copying every peer's public key to every other peer doesn't scale; CA-signed centralizes trust to "trust the CA's public key" instead. Company-specific CA recommended over a commercial CA — a commercial CA would control trust decisions instead of the company.
- **GDS (Global Discovery Server)** can centralize Certificate management, KeyCredential management, and Authorization services (Part 12) — push or pull model for certs/CRLs/TrustLists to Clients and Servers.
- RSA vs ECC (Annex B): RSA does both encryption and signing but is computationally heavier with larger keys; ECC is lighter (smaller keys, less compute) and signs/derives shared secrets (via ECDH) but doesn't itself encrypt — less universally implemented, and some curves are patent-encumbered.

## Auditing

Traceability between Client and Server audit logs via a shared Client-issued audit-entry id passed in the request; the Server logs its own entry referencing it. Works across aggregating/chained Servers (each hop passes the id along), even through a non-auditing intermediate Server. OPC UA doesn't mandate audit log storage mechanics — only that entries be producible/available and that Audit Events can be subscribed to (Part 5 defines the data types).

## Deployment guidance highlights (Part 2 §6, informative but concrete)

- Reasonable timeouts everywhere — long timeouts enable both DoS and resource exhaustion via idle Sessions.
- Strict message-format validation; drop or error rather than tolerate malformed input; randomize failure-path timing to avoid timing side-channels.
- Real entropy sources for key generation — plain `rand()` is not enough; embedded devices are especially vulnerable to predictable-entropy attacks (e.g. generating certs on first boot with only boot time as entropy).
- Least-privilege principle — grant only the Role needed for the current task, even temporarily elevate via ActivateSession rather than granting SecurityAdmin/ConfigureAdmin persistently.
- OPC UA's per-Node permissions, dual-layer (app + user) authentication, and centralizable Authn/Authz (GDS) map well onto **zero-trust architecture** principles (NIST 800-207) — treats no device or network segment as inherently trusted.
- TLS 1.2+ only; SSL disabled entirely (site-wide, not just for the UA app); WebSockets inherits HTTPS/TLS guidance.
- Passwords: never hardcoded, must be changeable, secured in transit and storage, following site CSMS complexity/rotation rules.

## Reference material not summarized in depth

- Annex A: a line-by-line mapping of ISA/IEC 62443-4-2 control requirements to specific OPC UA parts/Profiles/ConformanceUnits — useful only when doing formal 62443 compliance mapping, not summarized here.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 2: Security Model) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-2/full)
