# llm-wiki

Personal knowledge base, maintained by Claude Code from sources in the main repo's `raw/` folder. See `CLAUDE.md` in the main repo for how this wiki is maintained.

This page is also the index: a catalog of every other page, grouped by category, updated on every ingest.

## People

_(none yet)_

## Health

_(none yet)_

## Projects & Goals

_(none yet)_

## Concepts

_(none yet — see Engineering for tech concepts)_

## Journal

_(none yet)_

## Engineering

### Messaging

- [[Kafka]] — distributed commit-log messaging system; high throughput, long retention, exactly-once via transactions.
- [[NATS-JetStream]] — persistence layer on NATS; low latency, simpler ops, subject-based streams.

### OPC UA

Industrial automation interop standard (OPC 10000, 26-part spec series, fully ingested) — see [[2026-08-OPC-UA-Specification-Series]] for the source tracker.

- [[OPC-UA-Overview]] — industrial automation interop standard; AddressSpace/Node/Reference model, ClientServer + PubSub, security, Service Sets.
- [[OPC-UA-Security]] — OPC UA's security model: threat model, SecureChannel/Session layering, PubSub SecurityGroups/SKS, certificate management, zero-trust fit.
- [[OPC-UA-AddressSpace-Model]] — the Node/Reference/NodeClass meta-model, subtyping & ModellingRules, DataType model, standard EventTypes.
- [[OPC-UA-Services]] — the ClientServer Service Sets in behavioral detail: Sessions/SecureChannels, MonitoredItem/Subscription model, security handshakes, auditing, redundancy, reconnection.
- [[OPC-UA-InformationModel]] — the standard AddressSpace skeleton and Server Object: capabilities, diagnostics, namespace metadata, redundancy representation.
- [[OPC-UA-Mappings]] — wire-level detail: Binary/XML/JSON encodings, X.509 cert field requirements, JWT/OAuth2 tokens, UA Secure Conversation chunking, TCP/HTTPS/WebSockets transports.
- [[OPC-UA-Profiles]] — the conformance/certification model: TestCase/ConformanceUnit/Profile/Facet hierarchy, Profile Categories, how real apps combine Profiles.
- [[OPC-UA-DataAccess]] — instrumentation VariableTypes: analog/discrete/array DataItems, EURange/EngineeringUnits, PercentDeadband, data-quality StatusCodes.
- [[OPC-UA-AlarmsAndConditions]] — industrial alarm management: Condition/Acknowledge/Alarm state models, shelving/suppression, the Alarm type catalog, alarm metrics.
- [[OPC-UA-Programs]] — stateful long-running Functions: the Program Finite State Machine, causes/effects/result data, lifetime and instancing.
- [[OPC-UA-HistoricalAccess]] — historized data/Events: gap detection, HistoricalDataConfiguration, HistoryRead detail types, HistoryUpdate, history-specific data-quality codes.
- [[OPC-UA-DiscoveryAndGlobalServices]] — LDS/LDS-ME/GDS discovery, Pull vs Push certificate/KeyCredential management, Authorization Service request patterns.
- [[OPC-UA-Aggregates]] — standard aggregate functions: Simple vs Interpolated Bounding Values, the Aggregate catalog, interval generation, Aggregate-specific StatusCode bits.
- [[OPC-UA-PubSub]] — publish-subscribe messaging: DataSet/DataSetMessage/NetworkMessage, message vs transport security, SKS key handshakes, PubSubState machine, transport mappings (UDP/Ethernet/DTLS/MQTT).
- [[OPC-UA-Safety]] — SIL-rated safety communication over an unreliable "black channel": SafetyProvider/Consumer, SPDU structure, MonitoringNumber/CRC/ID error detection, fail-safe values.
- [[OPC-UA-StateMachines]] — the generic State/Transition/Cause/Effect/SubStateMachine infrastructure underlying Alarms and Programs, plus the ChoiceState/Guard branching extension.
- [[OPC-UA-AliasNames]] — DNS-like tag-name lookup: AliasNameType/AliasNameCategoryType, FindAlias, aggregation across Servers/GDS, PubSub-based change notification.
- [[OPC-UA-RoleBasedSecurity]] — Role-grant configuration: IdentityMappingRules (incl. OAuth2 role/group claims), Application/Endpoint restrictions, and the local user-account/password model.
- [[OPC-UA-DictionaryReference]] — linking Nodes to external semantic dictionaries (IEC CDD, ECLASS) via IRDI/URI dictionary entries and HasDictionaryEntry.
- [[OPC-UA-FileTransfer]] — moving whole files through the AddressSpace: FileType's Open/Read/Write/Close Method API, FileDirectoryType file-system trees, and the temporary-file handshake for atomic config/firmware transfers.
- [[OPC-UA-DeviceOnboarding]] — physical Device lifecycle: DeviceIdentity Certificates, signed Tickets surviving supply-chain custody transfers, Pull/Push authentication (TOFU), FDO integration.
- [[OPC-UA-BaseNetworkModel]] — exposing the network layer itself: IETF/IEEE Interfaces for network ports, TSN Talker/Listener stream reservation, priority (PCP/DSCP) mapping, LLDP topology discovery.
- [[OPC-UA-CommonReferenceTypes]] — reusable cross-companion-spec ReferenceTypes (execution, control, physical hardware, same-entity equivalence) plus the ReferenceDescription metadata/refinement mechanism.
- [[OPC-UA-Scheduler]] — Calendar/Schedule Information Model: weekly + exception schedules with priority resolution, wildcard date matching, Write-Variable/Call-Method actions.
- [[OPC-UA-ObjectSerialization]] — collapsing an AddressSpace subtree into one atomic-read/write Structure Value; scope filtering, and stripping constant metadata out of PubSub DataSets.
- [[OPC-UA-LogObject]] — standard diagnostic log retrieval (GetRecords, paging, severity), OpenTelemetry-style distributed TraceContext, and Event-to-LogRecord collection. (newest/experimental part)

## Sources

- [[2025-11-Kafka-vs-NATS-JetStream]] — article comparing Kafka and NATS JetStream architecture, delivery semantics, and performance.
- [[2026-08-OPC-UA-Specification-Series]] — full OPC 10000 (OPC UA) spec series, 26 parts, being ingested one part at a time.
