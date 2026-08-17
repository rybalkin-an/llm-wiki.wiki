# OPC UA Discovery and Global Services

Detailed in Part 12 (5,695 lines, the largest of the "global services" companion specs) — the concrete mechanics behind the Discovery, Certificate management, KeyCredential management, and Authorization services previewed in [[OPC-UA-Overview]] and touched on in [[OPC-UA-Services]]/[[OPC-UA-Security]].

## Discovery: three tiers, growing scope

- **LDS (Local Discovery Server)** — one per host with multiple installed applications; apps `RegisterServer2` with it (falling back to legacy `RegisterServer` on `Bad_ServiceUnsupported`), tagging themselves with **ServerCapabilityIdentifiers** (short strings like support-for-GDS or support-for-Alarms) that Clients can filter on *before* connecting. A single-Server embedded host can skip a separate LDS and implement `FindServers`/`GetEndpoints` at the well-known LDS address itself.
- **LDS-ME (multicast extension)** — adds mDNS-based announcement on the local subnet so a Client with no idea what hosts exist can `FindServersOnNetwork` and discover everything on the segment. Explicitly **insecure by nature** (mDNS trusts whoever's on the wire) — the spec's mitigation is the same one from [[OPC-UA-Security]]: rely on Certificate trust checks at connection time, don't trust discovery data itself. mDNS's `.local` domain suffix is a known trap: URLs from a *remote* LDS-ME might carry a `.local` name that resolves to a completely different machine on the Client's own subnet — the rule is to ignore `.local` domains unless they came from the LDS-ME on the Client's own host.
- **GDS (Global Discovery Server)** — authoritative, admin-curated directory across an entire administrative domain, reached over a secured channel via the `QueryApplications` Method rather than casual `FindServers`. Distinct because entries are verified by an administrator, not just self-announced.

**Reverse-connect discovery** is its own smaller track: Clients that support reverse connect publish `ClientUrl`s with an `rcp+` prefix, discoverable via GDS `QueryApplications` filtered on the `RCP` capability — there's no LDS-based path since Clients don't register with an LDS.

## GDS: registration and access model

Two well-known Roles (`DiscoveryAdmin`, `SecurityAdmin`) plus two Privileges (`ApplicationSelfAdmin` — manage your own registration; `ApplicationAdmin` — manage a set of registrations, identity established from the SecureChannel Certificate). The **Application Registration Workflow**: connect with SignAndEncrypt → `FindApplications` by ApplicationUri (empty result → new registration; one matching result → already registered, proceed; one non-matching or multiple results → something's wrong, needs a `DiscoveryAdmin` to sort out) → `RegisterApplication` (returns a persisted `ApplicationId`) → browse the `CertificateGroups` folder to pick which ones apply → hand off to either Pull or Push certificate management to actually get provisioned. A practical operational note: **GDS connections should be short-lived** — connect, do the sequence, disconnect; a GDS under load will forcibly close non-admin Sessions first, then the longest-idle ones.

## Certificate management: Pull vs. Push

Both models exist to keep [[OPC-UA-Security]]'s ApplicationInstanceCertificates and TrustLists current without manual per-device fiddling — same goal, opposite direction of control:

- **Pull** — the managed application acts as a *Client* of the CertificateManager, periodically calling Methods to check its own status and pull updates. Natural fit for OPC UA Clients (which are Servers of nothing, so there's no Endpoint to push *to*).
- **Push** — the CertificateManager acts as a *Client* calling Methods exposed by the managed application's `ServerConfiguration` Object (or an `ApplicationConfiguration` Object for non-Server apps via a proxy). Natural fit for Servers, since they already have a reachable Endpoint.

**Pull workflow** (once registered): connect anonymously using `ApplicationSelfAdmin` → check `GetCertificateStatus` per CertificateGroup/CertificateType → if a signing request is already pending, poll `FinishRequest`; otherwise generate a CSR locally and call `StartSigningRequest` (or, if the device lacks good entropy for key generation, `StartNewKeyPairRequest` to have the CertificateManager generate the keypair instead) → poll `FinishRequest` with a small repeat count, persisting the `RequestId` if it's not done yet → separately check `GetTrustList`'s `LastUpdateTime` before bothering to download it → persist Certificate and TrustList updates **atomically together** (a Certificate without its matching trust chain, or vice versa, can brick connectivity).

**Push workflows** (CertificateManager-initiated), each composable into the next:
1. **Update TrustList** — open the Server's `TrustListType` object for writing, stream the new content, `CloseAndUpdate`. The Server may respond `ApplyChangesRequired=TRUE`.
2. **Update Single Certificate** — if no usable existing Certificate, either `CreateSelfSignedCertificate` (Server-side, letting the CertificateManager dictate the exact fields like DNS names) or `CreateSigningRequest` (Server generates/reuses its own private key) → CertificateManager gets it signed externally → `UpdateCertificate` pushes the result back.
3. **Update Certificates** (orchestrates the above per CertificateGroup) — TrustList always updated *before* the new Certificate, specifically so the new cert's issuer chain is already trusted when it lands; ends by calling `ApplyChanges` if flagged, which can force the Server to drop all Endpoints and reconnecting Clients.
4. **Create Endpoint** — for provisioning an entirely new Endpoint (new CertificateGroup/CertificateType/UserToken/SecuritySettings combination), staged through a generic **Update Configuration** transaction: open a `ConfigurationFile`, write the new config, `CloseAndUpdate` with a list of `UpdateTargets` describing exactly which records changed (by index path, e.g. `ServerEndpoints.[3]`), then — critically — the CertificateManager must **disconnect and successfully reconnect** within a bounded window before calling `ConfirmUpdate`, or the Server reverts the change. This is a safety valve against a config push that locks everyone out (new Endpoint has no valid path back in).

**TrustListType** mechanics worth remembering: it's a `FileType` subtype (from Part 20) carrying a UA-Binary-encoded `TrustListDataType`; `OpenWithMasks` lets a Client fetch only part of the list (e.g. just CRLs); writes don't take effect until `CloseAndUpdate` — a plain `Close` discards them; an `ActivityTimeout` (default 60s) auto-discards an open-but-abandoned write; and `LastUpdateTime` is the cheap way a Pull Client checks "did anything change" before paying for a full download.

## KeyCredential management

A parallel Pull/Push system, but for a **fundamentally different kind of secret**: not Certificates+private keys, but plain `client_id`/`client_secret`-style values an application needs to authenticate itself to an external Authorization Service or PubSub Broker (OAuth2's client credentials, an MQTT username/password). The `KeyCredentialServiceType` Object exposes `ResourceUri` (what the credential is for) and `ProfileUris` (which auth mechanism, e.g. MQTT username or the standard UserNamePassword profile). Structurally mirrors certificate Pull (`StartRequest`/`FinishRequest`, two-stage to allow human approval) and Push (a `KeyCredentialConfiguration` Object under `ServerConfiguration`).

## Authorization Services: three request shapes

Concretizes [[OPC-UA-Services]]'s Indirect/Direct Authorization Service handshake into three named patterns, differing in **where the user's identity comes from**:
- **Implicit** — the Client creates its own Session with the Authorization Server using credentials it already has (out-of-band configured), then calls `StartRequestToken`/`FinishRequestToken`; the resulting AccessToken carries **network Roles** (abstract, admin-defined Roles), which the actual Target Server maps onto its own local Roles via `IdentityMappingRules` (Part 18). Good fit when the Client's own identity *is* the thing being authorized.
- **Explicit** — the Client instead passes a `UserIdentityToken` directly in the `FinishRequestToken` call itself (no separate authenticated Session with the Authorization Server needed) — usable even via session-less Method calls.
- **Chained** — same as Explicit, but the `UserIdentityToken` handed to the Authorization Server is itself an AccessToken freshly obtained from a separate Identity Provider — the pattern for "IT already manages who-the-user-is; the Authorization Server's only job is mapping that identity onto system-specific Roles."

## Related

- [[OPC-UA-DeviceOnboarding]] (Part 21) reuses this Pull/Push Certificate machinery one layer up the stack, for authenticating a physical Device before its Applications ever reach this Certificate-management step.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 12: Discovery and Global Services) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-12/full)
