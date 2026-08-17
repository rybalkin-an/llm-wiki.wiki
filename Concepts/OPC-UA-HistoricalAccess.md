# OPC UA Historical Access

Detailed in Part 11 (2,106 lines) — how a Server (backed by a "Historian": a process/event archive, which may itself be a separate OPC UA Server aggregating from others) exposes stored past values and past Events, distinct from the live data covered in [[OPC-UA-Services]]/[[OPC-UA-DataAccess]].

## Core guarantee and gap handling

The one hard requirement across all Historians: raw historical values returned for a time range must match what a Client would have seen **had it been subscribed live at that time** — history isn't allowed to silently smooth over or reinterpret what actually happened. When data collection is interrupted (subscription break, comms loss, event-queue overflow), the Historian must surface that as a **gap**, not silently join two disconnected periods — reported via `Bad_DataLost` for data, or by storing/reporting `EventQueueOverflowEventType` for Events. If a subscription drops and later recovers, the Historian compares the SourceTimestamp of the freshly recovered value to its last stored value: identical means no gap; later means an unknown amount was lost, and the Historian must record a bad-status entry at the point the connection broke rather than pretend continuity.

## HistoricalDataConfigurationType

Attached to any `HistoricalDataNode` via `HasHistoricalConfiguration`, describing *how* it's collected — this is what a Client reads to correctly interpret and display raw history:
- **`Stepped`** — whether to render raw points as sloped-line interpolation (continuous process value) or stepped/horizontal (holds its value until the next change, e.g. a discrete state).
- **`MaxTimeInterval`/`MinTimeInterval`** — if equal and non-zero, collection is on a fixed periodic sample rate; otherwise it's exception-based with bounds on how sparse/dense samples can be.
- **`ExceptionDeviation`/`ExceptionDeviationFormat`** — the deadband controlling exception-based collection (only store a new point if the value moved enough), expressed as absolute, %-of-value, %-of-InstrumentRange, or %-of-EURange (tying back to [[OPC-UA-DataAccess]]'s Range Properties).
- **`StartOfArchive`/`StartOfOnlineArchive`** — where the data actually begins, distinguishing a (possibly slower) offline/cold archive from the online archive.
- **`MaxTimeStoredValues`/`MaxCountStoredValues`** — retention limits (a circular buffer by time, by count, or whichever limit is smaller triggers first).

`HasCurrentData`/`HasCurrentEvent` ReferenceTypes link a HistoricalDataNode/HistoricalEventNode back to the live Node it's historizing — typically useful when that live Node lives in a different Server than the Historian.

## Reading history — HistoryRead detail types

`HistoryRead` (from [[OPC-UA-Services]]) takes an extensible `HistoryReadDetails` parameter that selects the actual operation:
- **`ReadRawModifiedDetails`** — raw stored values (or, with `isReadModified=TRUE`, the modification history of edited values instead).
- **`ReadProcessedDetails`** — computed Aggregates over a time domain (min/max/average/etc. — see [[OPC-UA-Aggregates]] for the actual functions).
- **`ReadAtTimeDetails`** — values at specific requested timestamps (interpolated if nothing was stored exactly there).
- **`ReadEventDetails`/`ReadEventDetails2`** — historical Events matching an `EventFilter`+time domain; `ReadEventDetails2` adds a modified-Events variant.
- **`ReadAnnotationDataDetails`** — reads Annotations (free-text notes attached to specific historical points, e.g. "sensor recalibrated here") via the same `Annotations` Property mechanism, accessible either directly or by first reading raw-modified data to discover which timestamps carry an annotation flag.

**Bounding values**: a request can ask for `returnBounds` — the closest data point at or beyond the requested start/end even if it falls slightly outside the exact window (labeled `FIRST`/`LAST` in the response), useful for correctly extrapolating a trend chart's edges. If no bound can be found in the Server's search depth, it returns `Bad_BoundNotFound`; some Historians don't support bounding at all (`Bad_BoundNotSupported`).

**Reverse-order reads** are explicit and intentional: if `endTime < startTime` (or only `endTime`+`numValuesPerNode` are given), results come back newest-first, "as if time were flowing backward" — not an error condition.

**Continuation points** follow the same general pattern as [[OPC-UA-Services]]'s Browse continuation, with one extra constraint: a Client can't change the `HistoryReadDetails` or `TimestampsToReturn` parameters mid-continuation — behavior if it tries is Server-specific (ignore, error, or silently treat as a new request).

## Writing history — HistoryUpdate

`HistoryUpdateDetails` types: `UpdateDataDetails` (Insert/Replace/Update raw values), `UpdateStructureDataDetails` (same, for Annotations or structured history), `UpdateEventDetails` (Insert/Replace/Update Events), and delete variants (`DeleteRawModifiedDetails`, `DeleteAtTimeDetails`, `DeleteEventDetails`). Every edit to already-stored history should generate a modification record (original value + who changed it) plus an audit Event — **except** bulk backfill of brand-new data from an offline source (e.g. a lab analysis import) with past timestamps, which doesn't need a modification record since nothing is being overwritten. **Events are keyed by `EventId`, which itself is never editable** — you can correct an Event's field values, but not its identity, since other things (like an Alarm acknowledgment) may already reference that EventId.

## Data-quality vocabulary specific to history

- `Bad_NoData` (an action was requested over an interval where data was expected but none exists) vs. `Good_NoData` (a plain read simply found nothing, not an error) — the distinction that matters is whether the caller had a reasonable expectation data should exist.
- `Bad_DataLost`, `Bad_DataUnavailable` (archive volume offline, not actually lost), `Bad_BoundNotFound`/`Bad_BoundNotSupported`, `Bad_TimestampNotSupported` (Client asked for a timestamp type — e.g. ServerTimestamp — the Historian doesn't store).
- `Good_EntryInserted`/`Good_EntryReplaced`/`Good_DataIgnored` confirm what actually happened to a write.
- The `SemanticsChanged` StatusCode bit (from [[OPC-UA-AddressSpace-Model]]) should **not** be set by the Historian itself on replay — it should faithfully reproduce whatever bit was stored at collection time, since the Client needs the historical truth, not a reinterpretation.

## AddressSpace change awareness

If a Node stops being historized but its history still matters, the Server should keep the Node itself around (with `Historizing=FALSE`) rather than deleting it — otherwise old history becomes orphaned and unbrowsable. Changes to historical configuration or to which Nodes have Annotations both trigger `GeneralModelChangeEvent`s (from [[OPC-UA-AddressSpace-Model]]), and a dedicated `AuditHistoryConfigurationChangeEventType` covers configuration edits specifically.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 11: Historical Access) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-11/full)
