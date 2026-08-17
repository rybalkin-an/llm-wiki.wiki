# OPC UA PubSub

Detailed in Part 14 (10,715 lines — the largest single part in the series) — the full publish-subscribe communication model previewed in [[OPC-UA-Overview]]. Where [[OPC-UA-Services]] is Client-driven request/response, PubSub decouples Publishers and Subscribers entirely through a Message Oriented Middleware neither side needs to know the identity of.

## DataSet → DataSetMessage → NetworkMessage

- **DataSet** — a named list of value fields (from sampled Variables, or from an Event), analogous to a data/Event MonitoredItem in [[OPC-UA-Services]] but with no live Subscription behind it. A **PublishedDataSet** is the Publisher-side configuration of *how* that DataSet is collected — the two standard sources are `PublishedDataItems` (cyclic, Variable-based) and `PublishedEvents` (acyclic, Event-based).
- **DataSetMetaData** — the schema contract: field names, types, units, and a `ConfigurationVersion`. A Subscriber can't decode a DataSetMessage without the matching metadata, so version mismatches are a real operational failure mode — if a Subscriber's DataSetMetaData is stale relative to what a DataSetMessage claims, it must go into an error state rather than guess. [[OPC-UA-ObjectSerialization]] (Part 25) builds on this: it lets a Server strip constant semantic Properties (EngineeringUnits, etc.) out of a published field entirely and push them once into `FieldMetaData.Properties` instead of repeating them on every message.
- **DataSetClass** — an optional template shared across multiple PublishedDataSets with identical structure (same `DataSetClassId`), letting a NetworkMessage declare the class once instead of repeating full metadata per DataSet.
- A **DataSetWriter** turns one DataSet into one DataSetMessage per publishing cycle. Cyclic DataSets alternate **key frames** (every field, full state) and **delta frames** (only what changed since the last key frame) — a key frame is forced periodically (`KeyFrameCount`) so a Subscriber that missed messages can always resync. A **heartbeat** DataSetMessage carries no payload at all, existing purely to say "Publisher still alive."
- A **NetworkMessage** is the actual wire packet — one or more DataSetMessages plus a header (`PublisherId`, security data, "promoted fields" pulled out for unencrypted filtering/routing). The NetworkMessage header is deliberately never encrypted, even under full message security, specifically so Subscribers and middleware can filter cheaply without decrypting.

## Two independent security layers

- **Message security** — end-to-end, Publisher-to-Subscriber, defined entirely by OPC UA regardless of transport: None / Sign / SignAndEncrypt, same three levels as [[OPC-UA-Security]]. Keys are scoped to a **SecurityGroup** (identified by `SecurityGroupId`), managed by a **Security Key Service (SKS)** — this is the SKS previewed in [[OPC-UA-Security]] and [[OPC-UA-Overview]]. Getting keys is either **Pull** (Publisher/Subscriber calls `GetSecurityKeys` on the SKS, retrying faster than key lifetime if it fails) or **Push** (a central SKS calls `SetSecurityKeys` on Publishers/Subscribers that have no Client capability of their own) — the same Pull/Push duality as [[OPC-UA-DiscoveryAndGlobalServices]]'s certificate management, applied to PubSub keys instead. Access to a SecurityGroup's keys is itself governed by ordinary Node Permissions on the SecurityGroup Object (browse/call rights), optionally behind an Authorization Service Access Token.
- **Transport security** — protocol-specific (TLS to a Broker, DTLS for broker-less unicast), hop-by-hop rather than end-to-end, and requires trusting the Broker (it can read plaintext messages in transit). The two layers are complementary and can be stacked: transport security narrows who can even reach the middleware; message security ensures the Broker itself can't read the payload.

## Publisher and Subscriber internals

- **Publisher pipeline**: collect DataSet (per PublishedDataSet config) → DataSetWriter builds a DataSetMessage (governed by `DataSetFieldContentMask`, `DataSetMessageContentMask`, `KeyFrameCount`) → DataSetWriters in the same **WriterGroup** get bundled into one NetworkMessage → security applied per the WriterGroup's SecurityMode/SecurityGroupId → delivered to the configured Address.
- **Subscriber pipeline**: listen on the configured connection → cheaply filter on unencrypted header fields (`PublisherId`, `WriterGroupId`, `DataSetWriterId`) before bothering to decrypt anything → decrypt/verify if secured → hand matching DataSetMessages to the right **DataSetReader**, which decodes using DataSetMetaData → optionally dispatch into the Subscriber's own AddressSpace via `TargetVariables` (map fields onto pre-existing Variables) or `SubscribedDataSetMirror` (auto-create matching Variables that don't exist yet).
- **Actions** — a newer addition: a request/response pattern layered *on top of* PubSub messaging (an `ActionRequest`/`ActionResponse` pair plus `ActionMetaData` describing the contract), letting something like a Method call happen over the same decoupled middleware instead of requiring a direct [[OPC-UA-Services]] connection — e.g. invoking a Method on a device that's only reachable via the pub/sub bus.

## PubSubState: a hierarchical state machine

Every PubSub component (Connection, WriterGroup, ReaderGroup, DataSetWriter, DataSetReader) exposes a `PubSubState`: `Disabled → PreOperational → Operational`, with `Paused` and `Error` as side states. States cascade from parent to child — a Connection going `Disabled` forces every WriterGroup and DataSetWriter beneath it to `Paused`, not independently `Disabled`. A DataSetReader specifically can't call itself `Operational` until it has actually received its first key frame or event message — configured-but-never-actually-synced is a distinct, detectable state from working.

## Filtering and reliability parameters worth knowing

- **DataSetReader filter chain**: `PublisherId` → `WriterGroupId` → `DataSetWriterId`, each optional (null = pass everything) — lets a Subscriber narrow from "all traffic on this connection" down to one specific DataSetWriter's stream.
- **`MessageReceiveTimeout`**: if no new DataSetMessage (including keep-alives/heartbeats) arrives within this window after going Operational, the DataSetReader flips to `Error` — the PubSub analog of a dead-man's switch, since there's no live transport-level "connection" to notice dropping.
- **Sequence numbers roll over** (UInt16 or UInt32 depending on mapping); "is this message newer" is computed via modular arithmetic (`(received - 1 - last) mod 2^N`) with defined lower/upper bounds distinguishing genuinely-newer from stale-or-reordered — same conceptual shape as [[OPC-UA-Mappings]]'s UASC sequence numbers, applied to a connectionless setting where there's no channel to just close on a gap.
- **`Priority`** on a WriterGroup governs processing order when a Publisher has multiple groups competing for resources (255 = highest).

## Transport mappings

- **OPC UA UDP** — broker-less, multicast or unicast; well-known discovery multicast address `224.0.2.14:4840`; message size conventionally capped to fit one MTU (1472 bytes IPv4 / 1452 IPv6) to avoid IP fragmentation raising loss probability, hard cap 65535 bytes.
- **OPC UA Ethernet** — raw Layer-2 frames (EtherType `0xB62C`), no IP/UDP overhead at all — for the lowest-latency, most deterministic local link scenarios; frame size capped at 1522 bytes.
- **DTLS transport** (newer addition) — adds a handshake-secured unicast option for high-speed device-to-device links where hardware DTLS acceleration exists; reuses the exact same Certificate/TrustList infrastructure as ClientServer ([[OPC-UA-Security]], [[OPC-UA-DiscoveryAndGlobalServices]]) rather than inventing new PKI; **broker-less and unicast-only** — no multicast support, so it doesn't replace UDP multicast for fan-out.
- **MQTT** — the broker-based path, JSON or UADP-binary payload, standard fit for cloud/IT integration.
- Both **UADP** (compact binary, OPC UA's own format) and **JSON** message mappings exist independent of transport choice — mirroring the DataEncoding independence from [[OPC-UA-Mappings]].

## Configuration

Publishers/Subscribers that are themselves OPC UA Servers expose their whole PubSub setup (Connections, WriterGroups, ReaderGroups, SecurityGroups) as AddressSpace Objects under a well-known `PublishSubscribe` Object, manageable via ordinary [[OPC-UA-Services]] Methods — meaning a generic configuration tool can wire up a Publisher and a Subscriber to talk to each other without vendor-specific tooling. An offline variant (`PubSubConfigurationDataType`, serialized as a binary file) covers devices with no live configuration interface at all.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 14: PubSub) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-14/full)
