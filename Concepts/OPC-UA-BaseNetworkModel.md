# OPC UA Base Network Model

Detailed in Part 22 (1,606 lines) — a small, mechanical Information Model for exposing a Device's *network layer itself* (interfaces, Ethernet ports, TSN streams, LLDP neighbor discovery) through the AddressSpace, so OPC UA tooling can inspect/configure the network a Server runs on rather than just the industrial data flowing over it. Deliberately scoped to Ethernet/TSN only for now — the spec flags a future version covering other network technologies.

## Design pattern: Interfaces, not a fixed ObjectType tree

Rather than one rigid ObjectType hierarchy, BNM defines its parameter sets as **OPC UA Interfaces** (mixins, `HasInterface` — see [[OPC-UA-AddressSpace-Model]]) so other Information Models can attach network-related properties to their own Objects without inheriting a specific BNM class. `IIetfBaseNetworkInterfaceType` (AdminStatus/OperStatus/PhysAddress/Speed — deliberately mirrored 1:1 onto IETF RFC 2863's `ifAdminStatus`/`ifOperStatus`/etc. so it maps cleanly onto existing SNMP/YANG tooling) is the base; `IIeeeBaseEthernetPortType` (Speed/Duplex/MaxFrameLength) and `IIeeeAutoNegotiationStatusType`/`IBaseEthernetCapabilitiesType`/`IVlanIdType` layer Ethernet- and VLAN-specific detail on top. BNM only ships one *concrete* ObjectType built from these, `IetfBaseNetworkInterfaceType`, as the default representation of a physical or virtual network interface — anything implementing the Interface still counts.

## TSN: Talkers, Listeners, and streams

A cluster of Interfaces models Time-Sensitive Networking stream reservation (IEEE 802.1Qcc, the Stream Reservation Protocol): `IIeeeBaseTsnStreamType` (StreamId, StreamName, a `TsnStreamState` lifecycle — Disabled → Configuring → Ready → Operational/Error — plus AccumulatedLatency), `IIeeeBaseTsnTrafficSpecificationType` (MaxFrameSize/MaxIntervalFrames/Interval — the bandwidth contract for a stream), `IIeeeBaseTsnStatusStreamType` (TalkerStatus/ListenerStatus/FailureCode, with a `TsnFailureCode` enum lifted essentially verbatim from 802.1Qcc's Table 46-15), and interface-configuration Interfaces (`IIeeeTsnInterfaceConfigurationTalkerType`/`...ListenerType`, MAC-address and VLAN-tag stream identification) for the end-station side. `ISrClassType` models an SR class (Id/Priority/Vid) — the priority tier a stream reservation belongs to. This is the concrete plumbing behind the abstract "reserve bandwidth for a real-time flow" idea; it's a distinct configuration surface from ordinary [[OPC-UA-PubSub]] DataSets, meant to sit underneath a PubSub UDP/Ethernet mapping when deterministic Ethernet delivery is required (see Annex A.5 worked example).

## Priority mapping: connecting application intent to wire priority

`IPriorityMappingEntryType`/`PriorityMappingTableType` translate an abstract `PriorityLabel` (the same string a [[OPC-UA-PubSub]] WriterGroup's QoS settings would carry) into concrete PCP (VLAN 802.1Q priority bits) and/or DSCP (IP header priority) values, keyed by a `MappingUri` naming which well-known label set is in play. A network interface Object links to its mapping table via a `UsesPriorityMappingTable` Reference; if it has none, the table from its next lower-layer interface (via `HasLowerLayerInterface`) applies instead — letting a stack of virtual-on-physical interfaces (e.g. a VLAN sub-interface) share one mapping table without repeating it at every layer.

## LLDP: topology self-discovery

A parallel `LldpInformationType` subtree exposes the Link Layer Discovery Protocol data an LLDP agent already collects: `LocalSystemData` (this Device's own ChassisId/SystemName/SystemCapabilities), and a `Ports` folder of `LldpPortInformationType` instances, each linking to a `NetworkInterfaces` Object by name and holding a `RemoteSystemsData` folder of `LldpRemoteSystemType` entries — one per directly-connected neighbor, populated straight from received LLDP TLVs (unrecognized TLVs preserved raw as `LldpTlvType`). This gives an OPC UA Client physical-topology visibility (who's plugged into which port) without needing separate SNMP/YANG tooling — BNM is explicitly a passive read-only mirror of the LLDP agent's data, not a way to configure LLDP itself.

## AddressSpace entry points

A fixed browse path standardizes where all of this lives: `Server.Resources` (general device-resource entry point, also reused by [[OPC-UA-DeviceOnboarding]]-style Device modeling) → `Communication` folder → `NetworkInterfaces` / `Streams` (split into `TalkerStreams`/`ListenerStreams`) / `MappingTables` / `LLDP`. Keeping TSN streams and any future DetNet flows in separate folders is called out as a forward-compatibility recommendation, not yet a hard requirement.

## Skipped as reference detail

The exhaustive enum value tables (`Duplex`, `InterfaceAdminStatus`/`OperStatus`, `NegotiationStatus`, `ChassisIdSubtype`, `PortIdSubtype`, `ManAddrIfSubtype`) and the LLDP structure DataTypes (`LldpManagementAddressType` and its Tx-port variant, `LldpTlvType`) are mostly a direct 1:1 restatement of IEEE 802.1AB/802.1ABcu YANG/MIB fields with OPC UA types bolted on — noted above by name but not reproduced field-by-field. Annex A's modelling examples (virtual interfaces, link aggregation, PROFINET companion-spec integration) are worked illustrations of patterns already covered conceptually.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 22: Base Network Model) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-22/full)
