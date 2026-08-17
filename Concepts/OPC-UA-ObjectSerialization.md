# OPC UA Object Serialization

Detailed in Part 25 (612 lines) — a mechanism for collapsing a whole subtree of the AddressSpace into a single Variable's Value, so a Client can read (or write) many related Values in one atomic Service call instead of browsing and reading each one individually. Solves a specific pain point in [[OPC-UA-Services]]'s Read/Write model: reading N related Variables normally costs N round-trips (or one Read call with N items, still N separately-timestamped results) with no guarantee of a consistent snapshot across them.

## Core idea: SerializationScope → SerializationValue

A **SerializationStartNode** (any Object/Variable, or an ObjectType/VariableType for type-level definitions) points via a `HasSerializationEntity` Reference at one or more **SerializationEntity** Objects (`SerializationEntityType`). Each SerializationEntity owns a **`SerializedData`** Variable whose Value — the **SerializationValue** — is a dynamically-generated Structure that mirrors the shape of a selected subtree (the **SerializationScope**) rooted at the start Node, with every included Variable's Value folded in as a nested field. Reading `SerializedData` triggers the **SerializationProcess** on demand (by Read, Subscription, or PubSub publish — never pre-computed) and returns a consistent snapshot of everything in scope at once. Writing it (if the Server allows) attempts to write all the underlying Variables as a transaction — one failure rolls back everything already written, unless the Server flags `NonatomicWrite` because it can't guarantee that.

## Scoping: which Nodes get folded in

Four SerializationProperties on the SerializationEntity control the SerializationScope, defaulting to "just direct HasChild-referenced children" if left unset:
- **`IncludeReferenceTypes`/`ExcludeReferenceTypes`** — which ReferenceTypes (and their subtypes) to walk when building the scope; exclude always wins over include, and `HasSerializationEntity` itself is always excluded to avoid the scope swallowing its own configuration Object.
- **`SerializationDepth`** — how many levels deep to descend (0 = unlimited; a Server implementing unlimited depth needs its own cycle-detection, since the spec doesn't provide one).
- **`ConsiderSubElementSerializationProperties`** — lets a *nested* Node's own SerializationEntity (matched by BrowseName) further refine the scope beneath it, so one root-level SerializationEntity's filter rules can be locally overridden partway down the tree instead of being all-or-nothing for the whole subtree (used in Part 25's own RIO worked example to reach past a `HasComponent`-only boundary that the outer entity's ReferenceType filter would otherwise stop at).

`ConfigureSerialization` lets a Client change these live (behind a Part 100 `DI:LockingServicesType` lock, so concurrent reconfiguration can't race) — successful reconfiguration always mints a **new DataType NodeId** for `SerializedData`, since the shape of the Structure changed; in PubSub terms this is exactly a metadata/ConfigurationVersion change ([[OPC-UA-PubSub]]).

## The generated Structure's shape

Rules are mechanical and recursive: a leaf Variable (no children) becomes a single field carrying its own DataType directly; a Variable *with* children gets promoted to a Structure with a `Value` field plus a `Children` sub-structure (one field per child, named by BrowseName); an Object with children skips the `Value` field (Objects have none) and puts child fields directly on its own Structure. Three more booleans — `IncludeStatus`, `IncludeSourceTimestamp`, `IncludeDictionaryReference` (the last hooking into [[OPC-UA-DictionaryReference]]'s `HasDictionaryEntry`) — force every leaf Variable to expand from a bare value into a small `{Value, Status?, SourceTimestamp?, DictionaryReferences?}` Structure when metadata needs to travel with the data. BrowseNames become Structure field names directly, so they're constrained to letters/digits/underscore (non-conforming characters get name-encoded per [[OPC-UA-Mappings]]; a BrowseName collision at the same level fails the whole process with `Bad_BrowseNameDuplicated`).

## Why this exists: PubSub bandwidth

The main motivating use case is [[OPC-UA-PubSub]] efficiency: semantic Properties like EngineeringUnits or an accuracy class don't change often, but naively including them in every published DataSet field multiplies bandwidth for no benefit. Object Serialization lets a Server strip that constant metadata out of the SerializationScope (via `ExcludeReferenceTypes = [HasProperty]`) and instead push it once into the DataSet's `FieldMetaData.Properties` — either inline via `CustomMetaDataProperties` (a KeyValuePair array a Server builds up from the excluded metadata) or by reference via `CustomMetaDataRef` (pointing at another SerializedData Variable holding it) — so metadata reaches Subscribers once via `DataSetMetaData`, not on every message. The worked examples throughout (PROFINET RIO channel groups, PROFIenergy measurement values) are both companion-spec use cases doing exactly this: separate SerializationEntities on the same Object tree, tuned to serve "give me just the live values" vs. "give me just the configuration" as two independent, differently-shaped reads of the same underlying data.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 25: Object Serialization) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-25/full)
