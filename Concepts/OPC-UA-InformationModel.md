# OPC UA Base Information Model

Detailed in Part 5 — where the abstract meta-model from [[OPC-UA-AddressSpace-Model]] (Part 3) gets filled in with concrete, standardized Nodes every Server is expected to expose. If Part 3 is "here's how to build an AddressSpace," Part 5 is "here's the AddressSpace of an empty Server" — the mandatory skeleton plus the diagnostic/capability Objects that make a Server introspectable.

## Standard AddressSpace skeleton

Every Server's AddressSpace is rooted the same way, browsable top-down:

```
Root
├── Objects            (real-world/runtime instances live here)
│   ├── Server          → the Server's own self-description (see below)
│   └── Locations
├── Types
│   ├── ObjectTypes      (rooted at BaseObjectType)
│   ├── VariableTypes    (rooted at BaseVariableType)
│   ├── ReferenceTypes   (rooted at References)
│   ├── DataTypes        (rooted at BaseDataType)
│   ├── EventTypes       (rooted at BaseEventType — a Server must expose ALL its EventTypes here so Clients can usefully subscribe)
│   └── InterfaceTypes   (rooted at BaseInterfaceType)
└── Views
```

All these folders use plain `Organizes` References and `FolderType`, so a naive Client that doesn't understand Views can still treat them as ordinary browsable folders.

## The Server Object

Every Server exposes itself as an Object under `Objects/Server` (`ServerType`), which is the single richest standardized Object in the whole model:

- **`ServerArray`/`NamespaceArray`** — the server table and namespace table; index 0 of each is reserved (local Server / OPC UA namespace respectively). These arrays are append-only while any Client is connected — a Server may add entries but must not reorder or delete while Sessions are open, since Clients cache `NamespaceIndex` values in NodeIds.
- **`ServerStatus`** (`ServerStatusDataType`) — State, StartTime, CurrentTime, BuildInfo, SecondsTillShutdown, ShutdownReason. Subscribing to this is the standard way to detect a Server-initiated shutdown (see reconnection logic in [[OPC-UA-Services]]).
- **`ServiceLevel`** — the same 0-255 health byte used throughout the redundancy model in [[OPC-UA-Services]].
- **`ServerCapabilities`** — the Server's actual negotiated limits: `MaxSessions`, `MaxSubscriptions`, `MaxMonitoredItems(PerSubscription)`, `MaxNodesPer<Service>` (via the nested `OperationLimits` Object — e.g. `MaxNodesPerBrowse`, `MaxNodesPerWrite`), `MinSupportedSampleRate`, `MaxArrayLength`/`MaxStringLength`/`MaxByteStringLength`, plus entry points to browse all `ModellingRules`, `AggregateFunctions`, and the `RoleSet` the Server supports. **A Client that wants to be a good citizen sizes its batch calls against these `OperationLimits` values rather than guessing.**
- **`ServerDiagnostics`** — `ServerDiagnosticsSummary`, per-sampling-rate diagnostics, per-Subscription diagnostics, and `SessionsDiagnosticsSummary` (which in turn exposes one `SessionDiagnosticsObjectType` child per live Session — general diagnostics, security diagnostics restricted to authorized users, and optionally `CurrentRoleIds`). Diagnostics collection is toggleable via `EnabledFlag`; turning it off makes the dynamic diagnostic Nodes (Session/Subscription entries) disappear from the AddressSpace entirely, not just stop updating.
- **`ServerRedundancy`** — concrete AddressSpace form of [[OPC-UA-Services]]'s redundancy model: `ServerRedundancyType` (base, `RedundancySupport = NONE` if unused) subtyped into `TransparentRedundancyType` (adds `CurrentServerId` so a Client can still tell which physical box answered, even though the URI is shared), `NonTransparentRedundancyType` (`ServerUriArray`), `NonTransparentNetworkRedundancyType` (adds `ServerNetworkGroups` for redundant network paths to the *same* logical Servers — distinct from redundant Servers), and `NonTransparentBackupRedundancyType` (explicit primary/backup `Mode` plus a manual `Failover` Method — always Warm Failover mode).
- **`Namespaces`** — one `NamespaceMetadataType` child per namespace, exposing version/publication-date/`ModelVersion` for comparison, whether the namespace is a `IsNamespaceSubset`, and — notably — which Nodes in that namespace are **static** (`StaticNodeIdTypes`/`StaticNumericNodeIdRange`/`StaticStringNodeIdPattern`): static means identical Attributes and InstanceDeclarations across every Server that implements that namespace (e.g. anything from a standards body), which matters a lot to an **aggregating Server** deciding what it can treat as shared vs. what it must track per-underlying-Server.
- Standard Methods on the Server Object: `GetMonitoredItems` (recover a Subscription's item handles after a lost connection — see reconnection procedure in [[OPC-UA-Services]]), `ResendData`, `SetSubscriptionDurable`, `RequestServerStateChange`.

## EventTypes representation

Confirms the Audit/ModelChange/SemanticChange EventType tree from [[OPC-UA-AddressSpace-Model]] as concrete AddressSpace Nodes, plus two not previously covered: `EventQueueOverflowEventType` (injected into a MonitoredItem's Event queue — never discarded itself — when Events are lost, per the queue-overflow behavior in [[OPC-UA-Services]]) and `AuditClientEventType`/`AuditClientUpdateMethodResultEventType` (Client-side audit events, mirroring the Server-side Audit tree for Clients that also need an audit trail of their own actions).

## Notable standard DataTypes (Clause 12)

A large catalog; the ones worth remembering:
- **`BuildInfo`** — ProductUri, ManufacturerName, ProductName, SoftwareVersion, BuildNumber, BuildDate. The de facto "what exactly am I talking to" struct, embedded in `ServerStatus`.
- **`ServiceCounterDataType`** — `{TotalCount, ErrorCount}`, reused throughout the diagnostics types (Session, Subscription, sampling-interval) for uniform request/error tallying.
- **Diagnostics structs** — `ServerDiagnosticsSummaryDataType`, `SessionDiagnosticsDataType`, `SessionSecurityDiagnosticsDataType`, `SubscriptionDiagnosticsDataType`, `SamplingIntervalDiagnosticsDataType` — the concrete payloads behind the Server Object's diagnostics Variables above.
- **Schema introspection family** — `DataTypeSchemaHeader`, `DataTypeDescription`, `StructureDescription`, `EnumDescription`, `SimpleTypeDescription`, `UABinaryFileDataType` — lets a Server describe its custom Structured/Enumeration DataTypes to a Client at runtime rather than requiring the Client to have compiled-in knowledge.
- **`PortableNodeId`/`PortableQualifiedName`** — namespace-*URI*-based (not index-based) variants of NodeId/QualifiedName, used wherever a reference needs to survive being moved between Servers or across a namespace-index reshuffle (e.g. exporting an AddressSpace to XML).
- **Geometry cluster** — `Vector`/`3DVector`, `CartesianCoordinates`/`3DCartesianCoordinates`, `Orientation`/`3DOrientation`, `Frame`/`3DFrame` — spatial primitives for companion specs modeling physical device placement/pose (robotics, machine vision, etc.), not something a typical data-integration use case will touch.
- **`SemanticVersionString`** — a DataType wrapper enforcing semver so `ModelVersion` comparisons can be programmatic instead of just publication-date heuristics.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 5: Information Model) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-5/full)
