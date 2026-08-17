# OPC UA Alias Names

Detailed in Part 17 (809 lines) — a DNS-like lookup layer for the AddressSpace: a stable, human-meaningful name (e.g. an ISA-5.1 instrument tag like `TI101`) that resolves to the actual NodeId(s) it currently points at, so Client configuration can reference *names* instead of baked-in addresses that break the moment a device moves, a Server is replaced, or a system gets rebalanced across the cloud.

## Core model

- **`AliasNameType`** — a plain Object whose BrowseName *is* the alias string (non-localized, immutable once created — renaming means delete-and-recreate, specifically so aggregating Servers can detect the change as an add/remove pair rather than needing diff logic). Points at its target(s) via one or more **`AliasFor`** References (subtype of NonHierarchicalReferences) — deliberately allowed to reference **multiple** Nodes, e.g. the same tag served redundantly by two Servers.
- **`AliasNameCategoryType`** — a FolderType subtype that organizes AliasNames (and nested sub-categories) and exposes the lookup Method (`FindAlias`) scoped to everything beneath it. Two **well-known categories** ship standard: `TagVariables` (aliases that must point at Variables) and `Topics` (aliases that must point at PubSub `PublishedDataSetType` instances from [[OPC-UA-PubSub]]) — both organized under a root `Aliases` folder.
- **`FindAlias`/`FindAliasVerbose`** — wildcard search (`Like`-style patterns, same as [[OPC-UA-Services]]' filter syntax) returning an ordered list of matches, best-match first, ordering criteria left Server-specific (could be load, health, `ServiceLevel` from [[OPC-UA-InformationModel]]). Since one alias can resolve to more than one Node, **a Client must be prepared to fall through the list**, not just take entry zero unconditionally.
- **`LastChange`** — a `VersionTime` Property, propagated upward through nested categories (a parent's `LastChange` is always the max of everything beneath it) so a Client or aggregator can cheaply detect "did anything in this whole subtree change" with a single read instead of walking the tree.

## Why this exists (use cases)

Explicitly framed as solving five variants of the same problem — **decoupling configuration from physical address** — for systems where the actual location of a tag is expected to move: multi-tool/multi-engineer configuration in complex plants, dynamic Server topologies, cloud-elastic Server scaling, aggregating simple devices that can't run their own name resolution, and device replacement (swap the box, keep the alias). Notably the spec deliberately defines **no naming convention** itself (it cites ISA-5.1 tag-naming only as an example) — AliasNames is purely the plumbing, not the taxonomy.

## Aggregation: Servers, GDS, and standalone lookup

- **Aggregating Server** — merges AliasNames from multiple underlying Servers into one composite list; can choose to either link straight through to the original Node or to a locally-replicated copy. If the same alias exists in two underlying Servers (e.g. a redundant sensor), the aggregator just reports both targets — resolution ambiguity is pushed to the Client, not resolved server-side.
- **GDS-based aggregation** ([[OPC-UA-DiscoveryAndGlobalServices]]) — a GDS advertising the "Alias" capability automatically merges AliasNames from every Server that registers with it, keyed by matching category names, and maintains the `ServerArray` mapping so a Client resolving through the GDS knows which Server each returned NodeId actually lives on. Unregistering a Server cleans up its contributed aliases — but only once *no* registered Server still references that entry, since the same alias can be contributed by multiple Servers.
- **Standalone AliasName Server** — a dedicated lookup-only Server for systems where the underlying devices have no alias support and no spare resources to add it.

## Lightweight change notification over PubSub

A newer, still-experimental (per the spec's own editor's note) addition: instead of requiring every aggregator to hold a standing [[OPC-UA-Services]] Subscription per Server just to watch `LastChange`, a Server can optionally **publish** its alias state over [[OPC-UA-PubSub]] to a multicast address — key frames (full category list) and delta frames (only categories whose `LastChange` moved) using the same key/delta-frame pattern as ordinary PubSub DataSets, plus keep-alives so an aggregator can tell "Server went away" apart from "Server has nothing new to say." This trades ClientServer's per-connection overhead for PubSub's fire-and-forget model specifically for the "did anything change" signal — the aggregator still falls back to an ordinary Browse/Read once it knows *something* changed, since PubSub delivery isn't guaranteed and a missed delta frame is expected to be caught by the next key frame.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 17: Alias Names) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-17/full)
