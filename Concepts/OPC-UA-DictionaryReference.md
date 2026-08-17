# OPC UA Dictionary Reference

Detailed in Part 19 (257 lines, one of the shortest parts) — a small, standalone bridge from OPC UA's own type system to **external semantic classification systems** (IEC Common Data Dictionary, ECLASS) so a Node can say not just "I'm a `DifferentialPressureTransmitterType`" (an OPC UA type) but "and specifically, I'm *this exact* entry in the IEC CDD" — letting a Client that already understands IEC CDD semantics recognize and classify the device automatically, without vendor-specific mapping.

## The gap this fills

OPC UA's own type hierarchy ([[OPC-UA-AddressSpace-Model]]) already lets Servers express *some* semantics via ObjectTypes (e.g. Part 100's `DeviceType` and its subtypes). But that stops at "this is a device" — it doesn't connect to industry-standard external classification schemes with their own globally-registered identifiers. Dictionary Reference is purely that connective layer: a Reference from any Node to a dictionary entry Object, plus a couple of concrete entry types for the two common identifier formats.

## Core model

- **`DictionaryEntryType`** (abstract) — the minimum shape for "this represents one entry in some external dictionary." Concrete standard bodies subtype it to add whatever extra fields their dictionary format needs (versioning, etc.).
- **`IrdiDictionaryEntryType`** — for dictionaries using **IRDI** (International Registration Data Identifier, ISO/IEC 11179-6) — the format used by IEC CDD, ECLASS, and similar (e.g. `0173/1///#02-8AD792#s` = "Inductive distance sensor, Design of analog output" in ECLASS). The identifier string itself becomes the Node's NodeId/BrowseName and is guaranteed **immutable** — once minted, a given identifier is never reassigned to a different dictionary entry, so a Client can safely cache it long-term.
- **`UriDictionaryEntryType`** — the same idea for dictionaries that key entries by URI instead of IRDI.
- **`HasDictionaryEntry`** — the ReferenceType doing the actual linking, from *any* Node to a `DictionaryEntryType` instance (or subtype). A single Node can carry multiple such References — e.g. pointing into both IEC CDD and ECLASS simultaneously for the same physical property.
- **`DictionaryFolderType`** / the optional **`Dictionaries`** Object (under the Server Object) — lets a Server optionally expose the *browsable hierarchy* of a referenced dictionary, not just point at leaf entries — resource-cost tradeoff explicitly flagged for firmware-embedded Servers, hence optional.

## Enumeration special case

Because `MultiStateValueDiscreteType`'s `EnumValues` ([[OPC-UA-DataAccess]]) is a single array Property rather than individually addressable child Nodes, you can't attach a `HasDictionaryEntry` Reference to "just the third enum value" the normal way. `MultiStateDictionaryEntryDiscreteBaseType` works around this with a parallel **`EnumDictionaryEntries`** Property — a 2D array of NodeIds, same length as `EnumValues`, second dimension covering multiple dictionaries per value — plus an optional (mandatory in the stricter `MultiStateDictionaryEntryDiscreteType` subtype) `ValueAsDictionaryEntries` giving the current value's dictionary-entry NodeIds directly, writable in place of the raw value for Clients that only know the dictionary identifiers and not the underlying enum encoding.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 19: Dictionary Reference) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-19/full)
