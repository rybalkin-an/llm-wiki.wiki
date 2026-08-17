# OPC UA (OPC Unified Architecture)

Platform-independent standard for industrial information exchange — from plant-floor PLCs/sensors up through SCADA/DCS, MES/ERP, and cloud analytics (IIoT, M2M). Successor to OPC Classic (COM-based DA/HDA/A&E), designed so existing OPC Classic data maps cleanly onto UA. Defined as a 26-part spec series, OPC 10000; see [[2026-08-OPC-UA-Specification-Series]] for the full part list.

## Two complementary interaction models

- **ClientServer** — request/response Services plus Subscriptions for async Notifications. A Client calls a Server; Servers can themselves act as Clients of other Servers (peer-to-peer or layered/chained aggregation).
- **PubSub** — Publishers send messages to a Message Oriented Middleware without knowing who (if anyone) subscribes; Subscribers express interest without knowing the Publisher. Decoupled, used for high-speed real-time dissemination, edge-to-cloud streaming, and peer-to-peer controller communication. Full detail in [[OPC-UA-PubSub]] (Part 14).

Both models share the same underlying Information Model — a typical pattern is ClientServer for configuration/control/on-demand access, PubSub for the continuous real-time data stream.

## AddressSpace (core data model)

The set of information a Server exposes to Clients, modeled as a graph — not just a hierarchy — of **Nodes** connected by **References**:

- **Node** — fundamental unit of the AddressSpace. Typed via a **NodeClass** (Object, ObjectType, Variable, Method, ReferenceType, etc.); the Base NodeClass defines Attributes common to all Nodes (id, name, description).
- **Attribute** — primitive characteristic of a Node; the *only* thing in the AddressSpace that actually holds a data value. A Variable Node's `Value` Attribute is a common example.
- **Reference** — named, typed pointer from one Node to another (e.g. "A contains B"); ReferenceTypes give References their semantics.
- **View** — a Server-defined subset of the AddressSpace, used to restrict what's visible/navigable for a given Client use case. Default View = entire AddressSpace.

Full detail is in [[OPC-UA-AddressSpace-Model]] (Part 3). A further batch of reusable ReferenceTypes shared across companion specs (execution, control/dependency, physical hardware, cross-model equivalence), plus a mechanism for attaching metadata to a Reference, is detailed in [[OPC-UA-CommonReferenceTypes]] (Part 23).

## Object model

Objects represent physical or abstract system elements (a sensor, a subsystem) in terms of their Variables, Methods, and Events, plus relationships to other Objects. ObjectTypes provide type definitions (subclassable, definable by standards bodies, vendors, or end users), letting Clients with no preprogrammed knowledge discover data formats at runtime via the AddressSpace. The standardized skeleton every Server exposes (Root/Objects/Types/Views, the Server Object's capabilities and diagnostics) is detailed in [[OPC-UA-InformationModel]] (Part 5). The instrumentation-specific VariableTypes built on top of this (analog/discrete/array DataItems, engineering units, data-quality codes) are detailed in [[OPC-UA-DataAccess]] (Part 8). Industrial alarm management (Conditions, Acknowledgement, Shelving, the Alarm type catalog) is detailed in [[OPC-UA-AlarmsAndConditions]] (Part 9). Moving whole files (configs, firmware) through the AddressSpace via a Method-driven FileType, rather than one oversized Variable, is detailed in [[OPC-UA-FileTransfer]] (Part 20). Exposing the network layer itself — interfaces, Ethernet ports, TSN stream reservation, LLDP topology discovery — as Objects/Interfaces is detailed in [[OPC-UA-BaseNetworkModel]] (Part 22). A standard Calendar/Schedule model for driving Variable writes or Method calls at specific times or dates is detailed in [[OPC-UA-Scheduler]] (Part 24). Collapsing a whole AddressSpace subtree into one atomically-read/written Structure Value is detailed in [[OPC-UA-ObjectSerialization]] (Part 25). Standard diagnostic log retrieval, including OpenTelemetry-style distributed tracing, is detailed in [[OPC-UA-LogObject]] (Part 26).

## Security model

- **SecureChannel** — transport-level, long-running, cert-based (X.509) connection between one Client and one Server; carries the negotiated encryption/signing keys. Typically implemented by the communication stack, not the application itself.
- **Session** — application-level, per-user logical connection, layered on top of exactly one SecureChannel. Holds state: Subscriptions, user credentials, continuation points. Independent of the underlying transport — a dropped TCP connection doesn't necessarily kill the Session.
- **Profiles** — named capability subsets (including which security policies/algorithms) a Server claims conformance to; Clients discover a Server's Profiles and adapt. Full detail in [[OPC-UA-Security]] (Part 2) and [[OPC-UA-Profiles]] (Part 7).

## Mappings (wire-level, Part 6)

DataEncoding (Binary/XML/JSON) × SecurityProtocol × TransportProtocol (opc.tcp/HTTPS/WebSockets) combine into a StackProfile; two applications need a shared StackProfile to talk to each other. Full detail in [[OPC-UA-Mappings]].

## Service Sets (ClientServer interface, detailed in [[OPC-UA-Services]] — Part 4)

- **Discovery** — find Servers and read their security config
- **SecureChannel** — negotiate the secure transport connection
- **Session** — establish the per-user application connection
- **NodeManagement** — add/modify/delete AddressSpace Nodes
- **View** — browse/navigate a View's Node hierarchy and References
- **Attribute** — read/write Attribute values, including historical values/Events (see [[OPC-UA-HistoricalAccess]], Part 11)
- **Method** — invoke Methods (function calls scoped to an Object; discovered via browsing). For complex, stateful, long-running Functions (start/pause/resume/abort with progress reporting), see [[OPC-UA-Programs]] (Part 10). For safety-rated (SIL-certified) data exchange over an unreliable "black channel," see [[OPC-UA-Safety]] (Part 15).
- **MonitoredItem** — Client-created entities that sample a Variable/Attribute/EventNotifier and generate Notifications on change; each is assigned to a Subscription and has its own sample rate and filter
- **Subscription** — Server-side endpoint that periodically publishes queued Notifications to a Client; survives independently of the Client Session that created it (a second/redundant Client can pick up the same Subscription); has a renewable lifetime and keep-alive/sequence-number-based loss detection

## PubSub mechanics

`DataSet` (named data values) → `DataSetMessage` (immutable payload) → `NetworkMessage` (payload + routing/security/filtering headers). Two Message Oriented Middleware variants:
- **Broker-less** — network-routed datagrams (e.g. UDP multicast, raw Ethernet, DTLS-secured unicast)
- **Broker-based** — standard messaging protocols (MQTT), via a Broker, which may translate between Publisher/Subscriber protocols

Full detail — key/delta frames, message vs. transport security, the PubSubState machine, transport mappings — in [[OPC-UA-PubSub]] (Part 14).

## Global services (centralized, cross-Application concerns)

Optional, centralized services that become valuable once a system has more than a handful of Applications — full detail in [[OPC-UA-DiscoveryAndGlobalServices]] (Part 12):
- **Discovery** — LDS (Local Discovery Server), LDS-ME (multicast extension), GDS (Global Discovery Server)
- **Certificate management** — centralized X.509 trust/revocation/renewal, via Pull (app polls the CertificateManager) or Push (CertificateManager calls the app) models
- **KeyCredential management** — centralized identifier+secret management for external entity access
- **Authorization services** — delegate user auth/role assignment to an external server (e.g. OAuth2), roles in Part 18
- **Device Onboarding** — verify device authenticity before network provisioning — see [[OPC-UA-DeviceOnboarding]] (Part 21)
- **Alias Names** — well-known lookup name ("Tag Name") for any Node, aggregable across Servers — see [[OPC-UA-AliasNames]] (Part 17)
- **Security Key Service (SKS)** — manages keys securing PubSub messages, may be centralized across a Publisher/Subscriber group — see [[OPC-UA-PubSub]] (Part 14)

## Redundancy

Standardized Client, Server, and Network redundancy for high availability/fault tolerance/load balancing. Two Server redundancy modes: transparent and non-transparent (Cold/Warm/Hot/HotAndMirrored); non-transparent also supports client-controlled load balancing via a Server's `ServiceLevel`. Full detail in [[OPC-UA-Services]] (Part 4).

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 1: Overview and Concepts) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-1/full)
