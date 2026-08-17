# OPC UA AddressSpace Model

Detailed in Part 3 — the meta-model all other OPC UA information models (and companion specs) are built on. [[OPC-UA-Overview]] gives the one-paragraph version; this page is the full model.

## Node model

Everything in the AddressSpace is a **Node**, described by **Attributes** (the only elements that actually hold data values) and connected to other Nodes by **References**. Every Node has a **Base NodeClass** set of Attributes:

- `NodeId` — unique identifier (namespace index + type + identifier value); persists across Sessions even if the namespace index itself might not.
- `NodeClass` — which of the 8 NodeClasses this Node is (see below).
- `BrowseName` vs `DisplayName` — BrowseName is a non-localized, path-building name (case-sensitive, used with `TranslateBrowsePathsToNodeIds`); DisplayName is the localized, user-facing name. **Never show BrowseName to a user, never use DisplayName to build a path.**
- `WriteMask`/`UserWriteMask` — which Attributes are writable, with/without accounting for the current user's rights.
- `RolePermissions`/`UserRolePermissions`/`AccessRestrictions` — the Node-level permission model (ties into [[OPC-UA-Security]]'s Roles: a Node's effective permissions are the OR of its granted Roles' permissions, falling back to a namespace-wide `DefaultRolePermissions` if unset).

## The 8 NodeClasses

| NodeClass | Purpose |
|---|---|
| **Object** | Instance representing a system, device, or software component. Always has exactly one `HasTypeDefinition` Reference to an ObjectType. |
| **ObjectType** | Type definition for Objects; subclassable via `HasSubtype`. |
| **Variable** | Holds a value (via the mandatory `Value` Attribute). Two flavors sharing one NodeClass — see below. |
| **VariableType** | Type definition for Variables, providing a default `Value`. |
| **Method** | A callable, stateless function scoped to an owning Object/ObjectType; invoked via the `Call` Service; input/output arguments described by `InputArguments`/`OutputArguments` Properties. |
| **ReferenceType** | Defines the semantics of a kind of Reference (see below). |
| **DataType** | Describes the structure of a Variable's `Value` (see DataType model below). |
| **View** | A Server-defined subset of the AddressSpace for restricting Client browsing scope. |

### Variables: Properties vs. DataVariables

Both use the Variable NodeClass but differ in role:
- **Properties** — characteristics of a Node (e.g. `EngineeringUnits`), reached via `HasProperty`. Leaves only — never have their own Properties, never the target of `HasComponent`. BrowseName must be unique in the context of their owning Node.
- **DataVariables** — represent an Object's actual content (e.g. a temperature reading), reached via `HasComponent`. Can be complex (containing other DataVariables via `HasComponent` when the DataType is itself structured).

Key Variable Attributes beyond `Value`: `DataType` (NodeId of a DataType Node), `ValueRank` (scalar / array / any-dimension), `AccessLevel`/`UserAccessLevel` (read/write/history, with/without user rights), `Historizing` (whether the Server is actively archiving this Variable — see [[OPC-UA-Overview]]'s pointer to Part 11).

## Type system: subtyping and instantiation

This is the part of OPC UA that behaves most like an object-oriented type system, and it's worth understanding precisely because it's not obvious from the Node/Reference primitives alone:

- **InstanceDeclaration** — a Node hung off a TypeDefinitionNode (ObjectType/VariableType) via a hierarchical Reference, tagged with a `HasModellingRule` Reference. It describes what instances of the type *should* look like, without being a real instance itself.
- **ModellingRules** govern how an InstanceDeclaration is realized when the type is instantiated:
  - **Mandatory** — a similar Node must exist on every instance.
  - **Optional** — a similar Node may or may not exist.
  - **MandatoryPlaceholder** — at least one instance-specific Node must exist under this BrowsePath pattern, but its BrowseName isn't fixed (e.g. "at least one DeviceParameter, name TBD by the instance").
  - **OptionalPlaceholder** — same idea, but zero-or-more.
  - **ExposesItsArray** — a VariableType whose Value is an array also exposes each array element as its own child Variable.
  - Subtyping can only *tighten* a ModellingRule (Mandatory stays Mandatory; Optional can become Mandatory; a Placeholder rule can only gain a "Mandatory" prefix), never loosen it.
- **Subtyping** (`HasSubtype`, single inheritance only for the type hierarchy semantics, though the Reference graph itself permits more) — a subtype inherits the parent's *fully-inherited InstanceDeclarationHierarchy* and may override individual InstanceDeclarations (same BrowseName/NodeClass required; type can only narrow to a subtype; ModellingRule can only tighten).
- **Interfaces vs. AddIns** — two different composition mechanisms for when subtyping doesn't fit:
  - **Interface** — an abstract ObjectType (`HasInterface` Reference) representing a reusable feature; applying one imposes structural requirements (all its Mandatory members must have a matching Node on the applying type) without becoming the type's actual supertype. Analogous to interfaces in mainstream OO languages.
  - **AddIn** — a plain Object reference (`HasAddIn`) bolting a self-contained feature block onto a Node, with an optional well-known default BrowseName. Pure composition, no structural contract enforced.

## Reference model

References are typed, directional (`SourceNode`→`TargetNode`), and either:
- **Symmetric** (meaning identical from both ends, e.g. "ConnectsTo") — no `InverseName`.
- **Non-symmetric** — has an `InverseName` describing the reverse direction (e.g. `Contains`/`ContainedIn`); can be made *bidirectional* by instantiating both directions as separate References, recommended for hierarchical ones to preserve browse connectivity.

ReferenceType hierarchy (all standard ones are subtypes of the abstract root `References`):
- **HierarchicalReferences** (abstract) → **HasChild** (abstract, no-loop guarantee) → **Aggregates** (abstract, part-of) → `HasComponent` (Objects/DataVariables/Methods contained in an Object/ObjectType), `HasProperty` (characteristics), `HasOrderedComponent`, `HasSubtype`.
- `Organizes` — also hierarchical, but explicitly allowed to create additional cross-cutting hierarchies/loops independent of `Aggregates`, typically from `FolderType` Objects or Views.
- `HasEventSource` / `HasNotifier` — wire up which Nodes report which Events (see EventTypes below); the Server Object is always an implicit root notifier for everything.
- **NonHierarchicalReferences** (abstract) → `HasTypeDefinition` (Object/Variable → its Object/VariableType, exactly one per instance), `HasModellingRule`, `HasEncoding`, `GeneratesEvent`/`AlwaysGeneratesEvent`, `HasInterface`, `HasAddIn`, `IsDeprecated`, and a newer cluster for **DataTypeRefinement** (`HasDataTypeRefinement`, `UsesDataTypeRefinement`, `HasFieldDescription` and its `...SetMandatory`/`IsDisabledOptionalField` subtypes) and **SubtypeRestriction** (`UsesSubtypeRestriction`, `AllowedSubtype`) — mechanisms to narrow which subtypes/fields a specific Variable instance is allowed to carry, layered on top of a Structured DataType without changing its wire encoding.

[[OPC-UA-CommonReferenceTypes]] (Part 23) extends this same hierarchy with a further batch of reusable ReferenceTypes (execution, control/dependency, physical hardware, cross-model equivalence) meant to stop companion specs from each inventing their own near-duplicates, plus a ReferenceDescription mechanism for attaching metadata to a Reference.

## DataType model

- **Built-in** (fixed set — Int32, Double, Boolean, String, NodeId, StatusCode, etc.) — encoding is universally known, never exposed in the AddressSpace.
- **Simple** — subtype of a Built-in, indistinguishable on the wire from it (e.g. `Duration` is a `Double` under the hood; the Client only knows it's a Duration by reading the `DataType` Attribute).
- **Structured** — inherits from `Structure`; can have multiple encodings (Binary/XML/JSON) exposed via `HasEncoding`; encoding tag travels with every value on the wire.
- **Enumeration** — always wire-encoded as Int32; human-readable labels via `EnumStrings` (dense, zero-based) or `EnumValues` (sparse/non-zero-based). Subtyping an enumeration can only *remove* values, never add or relabel.
- **OptionSet** — bit masks, either a plain UInteger or a dedicated `OptionSet` structured type; human-readable per-bit labels via `OptionSetValues`.
- **Abstract** (e.g. `BaseDataType`, `Integer`, `Number`) — never appear as a concrete value on the wire, only used to type a Variable/field that accepts any concrete subtype.
- `NodeId` structure: `NamespaceIndex` + `IdType` (Numeric/String/Guid/Opaque) + `Identifier`. Canonical null NodeId = Numeric, namespace 0, identifier 0.

## Roles

Defined here at the model level (`RolePermissions`/`UserRolePermissions`/`AccessRestrictions` Attributes, `DefaultRolePermissions`/`DefaultUserRolePermissions` namespace-wide fallback) — full Role concept, well-known Roles table, and worked examples are in [[OPC-UA-Security]]; the normative Role-grant configuration mechanics (IdentityMappingRules, Application/Endpoint restrictions, user management) are in [[OPC-UA-RoleBasedSecurity]] (Part 18).

## Standard EventTypes

`BaseEventType` is the root; notable branches:
- `SystemEventType`, `ProgressEventType`, `DeviceFailureEventType`, `SystemStatusChangeEventType` — general operational events.
- `AuditEventType` → deep subtype tree mirroring Service Sets: `AuditSecurityEventType` (→ Channel/Session/Certificate audit events, matching the auditing model in [[OPC-UA-Security]]), `AuditNodeManagementEventType`, `AuditUpdateEventType`. Every auditable action's AuditEvent carries a human-readable `AuditEntryId` correlating Client-side and Server-side log entries, and aggregating Servers propagate the same id downstream rather than minting a new one.
- `ModelChangeEvents` (`BaseModelChangeEventType` → `GeneralModelChangeEventType`) — signal AddressSpace structure changes (Nodes/References added or deleted, or a Variable's DataType changing). Tightly coupled to the `NodeVersion` Property: a Server must support both or neither, and one always triggers the other. Scoped per-View (the default View included), so one underlying change can emit multiple Events if the changed Node belongs to multiple Views. Servers may batch ("compress") a burst of changes into a single Event.
- `SemanticChangeEventType` — narrower: fires only when a Property flagged with the `SemanticChange` bit (e.g. `EngineeringUnits`) actually changes value, since that can invalidate how a Client should interpret an already-subscribed value.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 3: Address Space Model) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-3/full)
