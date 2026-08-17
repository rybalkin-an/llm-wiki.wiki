# OPC UA Aggregates

Detailed in Part 13 (2,278 lines) — the standard functions ([[OPC-UA-Overview]]/[[OPC-UA-Services]] reference these for `ReadProcessedDetails` in [[OPC-UA-HistoricalAccess]] and the `AggregateFilter` on a live MonitoredItem) that turn raw time-series data into min/max/average/etc. over fixed intervals, with the goal that the same Aggregate on the same data always produces a predictable, standardized result regardless of vendor.

## Two ways to fill in a boundary gap

The single most important, non-obvious concept in this spec: when an interval's exact start/end timestamp doesn't have a stored data point, the Server must estimate a boundary value, and there are **two deliberately different strategies**:

- **Interpolated Bounding Values** — skip past Bad-quality points to find the nearest *good* data on either side and interpolate from those. Same approach as classic OPC HDA. Good for control/display use cases where you'd rather have a plausible number than nothing.
- **Simple Bounding Values** — use whatever point is immediately adjacent, even if its quality is Bad. New in OPC UA specifically for **regulatory reporting**, where silently substituting an estimated "good-looking" value in place of genuinely bad data would be actively misleading.

Because of this, many Aggregates come in **matched pairs** — e.g. `Total` (interpolated bounds) vs. `Total2` (simple bounds), `Minimum`/`Minimum2`, `TimeAverage`/`TimeAverage2` — the "2" suffix consistently means "uses Simple Bounding Values." Choosing the right one of the pair depends entirely on whether the consumer needs a display-friendly estimate or an audit-honest gap.

## AggregateConfigurationType

Governs how *any* Aggregate calculation treats data quality, settable Server-wide or per-request:
- **`TreatUncertainAsBad`** (default `TRUE`) — whether Uncertain-quality samples count as Bad or Good for the purposes of the two thresholds below.
- **`PercentDataGood`/`PercentDataBad`** (both default 100) — the interval's overall StatusCode is Good only if the good-data percentage meets `PercentDataGood`, and Bad if the bad-data percentage meets `PercentDataBad`; the two must satisfy `PercentDataGood ≥ (100 - PercentDataBad)` or the Server returns `Bad_AggregateInvalidInputs`.
- **`UseSlopedExtrapolation`** — when there's no data yet beyond the last known point (still-live collection), whether to project the value along its recent slope (`TRUE`) or just hold it flat (`FALSE`, the default — "SteppedExtrapolation").

## The Aggregate catalog (grouped by what they answer)

- **Interpolation**: `Interpolative` — the value at the interval boundary itself, computed from its neighbors.
- **Averaging**: `Average` (plain arithmetic mean of raw samples), `TimeAverage`/`TimeAverage2` (weighted by how long each value held, not just sample count — the statistically correct average for irregularly-sampled process data), `Total`/`Total2` (time integral — e.g. total flow from a flow-rate signal).
- **Min/Max/Range**: `Minimum`/`Maximum`/`Range` and their `…ActualTime` variants (which also report *when* the extreme occurred, not just the start-of-interval timestamp) and `…2` simple-bounds counterparts.
- **Counting**: `Count` (number of raw samples), `AnnotationCount`, `DurationInStateZero`/`DurationInStateNonZero`/`NumberOfTransitions` (for Boolean/discrete signals — how long was it in each state, how often did it flip).
- **Time-edge values**: `Start`/`End`/`Delta` (interpolated bounds) and `StartBound`/`EndBound`/`DeltaBounds` (simple bounds) — the value at the literal edges of the interval and the difference between them.
- **Data-quality-as-a-metric**: `DurationGood`/`DurationBad`, `PercentGood`/`PercentBad`, `WorstQuality`/`WorstQuality2` — turning the *quality* of the underlying data into the aggregate value itself, useful for reporting on sensor/collection reliability.
- **Statistics**: `StandardDeviationSample`/`VarianceSample` (n-1, sample statistics) vs. `StandardDeviationPopulation`/`VariancePopulation` (n, includes Simple Bounding Values) — the classic sample-vs-population distinction, made explicit rather than left ambiguous.

Each Aggregate has a fixed valid input DataType (numeric, or numeric-or-Boolean) and a fixed result DataType (e.g. `Average` always returns `Double` regardless of the input's raw type, but `Minimum` returns the same type as the raw data) — a Server rejects the combination with `Bad_AggregateNotSupported` if it doesn't apply.

## Interval generation rules

Given `startTime`, `endTime`, `processingInterval`, the Server slices the range into fixed-width buckets — `[Start, End)` semantics (start inclusive, end exclusive), with the very last bucket absorbing whatever remainder doesn't divide evenly. `Start == End` is explicitly invalid (`Bad_InvalidArgument`), not "zero intervals." **Time can run backwards**: if `endTime < startTime`, results come back in reverse chronological order and inclusion flips (early edge excluded, late edge included) — the same reverse-read pattern noted in [[OPC-UA-HistoricalAccess]].

## StatusCode bits specific to Aggregates

Beyond the general [[OPC-UA-HistoricalAccess]] codes: `Raw`/`Calculated`/`Interpolated` are mutually-exclusive bits telling the Client exactly where a returned value came from — critically, if an interpolated request happens to land exactly on a stored raw sample, the Server should report `Raw`, not `Interpolated`, since that's simply what the data says. The **`Partial`** bit flags an interval that's incomplete — because it overlaps the very start or very end of the available history, or because the requested range doesn't divide evenly into the interval size — meaning a Client re-running the identical query later could get a *different* answer for that interval as more data arrives. `MultipleValues` flags a tie (e.g. two timestamps share the same minimum value) where only one can be reported.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 13: Aggregates) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-13/full)
