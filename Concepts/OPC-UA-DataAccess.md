# OPC UA Data Access

Detailed in Part 8 — the companion spec that turns a plain `Variable` from [[OPC-UA-AddressSpace-Model]] into something with real instrumentation semantics: typical range, engineering units, precision, discrete state meaning. This is the VariableType family you'll actually see on sensors, setpoints, and PLC tags in the wild.

## DataItem VariableType hierarchy

All rooted at **`DataItemType`** (subtype of `BaseDataVariableType`), which adds two optional Properties: `Definition` (human-readable formula, e.g. `"(TempA - 25) + TempB"`) and `ValuePrecision` (max precision the Server can actually maintain — decimal digits for Float/Double/Decimal, nanoseconds for DateTime; a Server silently rounds to this, using Banker's rounding — round-half-to-even, so 0.5→0 and 1.5→2 — meaning a value read back can legitimately differ slightly from what was written).

- **`BaseAnalogType`** (DataType `Number`) → subtypes progressively make Properties mandatory instead of optional: `AnalogItemType` (mandatory `EURange`), `AnalogUnitType` (mandatory `EngineeringUnits`), `AnalogUnitRangeType`/`AnalogNumberItemType`/`AnalogNumberUnitRangeType` combine both plus a `NumberRange`-typed variant for when the range's DataType must match the Variable's own DataType exactly.
  - `InstrumentRange` — physical limits the instrument itself can report (e.g. a 4-20mA sensor's absolute min/max).
  - `EURange` — the *typical operating* range, used for UI scaling (bar graphs) and required for the `PercentDeadband` filter below. A value can legitimately fall outside `EURange` (sensor fault) — Clients must handle that, not treat it as a protocol error.
  - `EngineeringUnits` — semantic units (`EUInformation`); flagged strongly-recommended-though-optional with the Mars Climate Orbiter unit-mismatch crash cited as the cautionary example.
- **`DiscreteItemType`** (abstract) → `TwoStateDiscreteType` (`TrueState`/`FalseState` display strings, e.g. "RUN"/"STOP"), `MultiStateDiscreteType` (`EnumStrings` — sequential 0-based lookup table), `MultiStateValueDiscreteType` (`EnumValues` — for enumerations with gaps or non-zero-based values, plus a `ValueAsText` Property for Clients that just want the label without needing the lookup table).
- **`ArrayItemType`** (abstract) — for values where the *array itself* is one entity (a spectrum, an image), not a set of independent readings: `YArrayItemType` (1D, e.g. a spectrum with implicit constant-interval X axis), `XYArrayItemType` (1D array of explicit `(x,value)` pairs, e.g. peak lists), `ImageItemType` (2D matrix), `CubeItemType` (3D), `NDimensionArrayItemType` (generic N-D, harder for Clients to special-case so used only when the fixed-dimension types don't fit). Each carries per-axis `AxisDefinition` Properties (its own EngineeringUnits + Range + Title + scale type).

`SemanticsChanged` (the StatusCode bit from [[OPC-UA-AddressSpace-Model]]) is pinned to specific Properties per type here — e.g. changing `EURange` or `EngineeringUnits` on an AnalogItem must set it, because a `PercentDeadband` Subscription or a Client doing unit-aware math would otherwise silently misbehave.

## PercentDeadband filter

Extends the `DataChangeFilter` from [[OPC-UA-Services]] with a second deadband kind (beyond `AbsoluteDeadband`): the threshold is a **percentage of `EURange`**, not an absolute value —

```
DataChange if |lastCachedValue - currentValue| > (deadbandValue/100) * (EURange.high - EURange.low)
```

Only usable on Variables that actually have `EURange` set (otherwise `Bad_DeadbandFilterInvalid`); for array values, the check runs per-element and the whole array is returned on the first element that trips it.

## Data quality StatusCodes

DA-specific codes layered on top of the generic ones from [[OPC-UA-Services]] — genuinely useful vocabulary for anything doing real device integration:
- **Bad**: `Bad_DeviceFailure`, `Bad_SensorFailure`, `Bad_OutOfService`, `Bad_ConfigurationError`, `Bad_NotConnected` (Variable was never wired to a source).
- **Uncertain**: `Uncertain_SensorNotAccurate` (sensor at its limit or degraded), `Uncertain_EngineeringUnitsExceeded` (value outside configured range — check `LimitBits`), `Uncertain_SubstituteValue` (manually overridden), `Uncertain_SimulatedValue`, `Uncertain_SensorCalibration`, `Uncertain_NoCommunicationLastUsable` (comms down, showing the last known-good value — note `Bad_LastKnown` from classic fieldbus systems maps to *this*, not a Bad code, since OPC UA requires Bad severity values to be Null).
- **Good**: `Good_LocalOverride` (input disconnected, value manually forced).
- **`LimitBits`** — bottom bits of the StatusCode flag which physical limit (if any) was hit, without changing the overall Bad/Uncertain/Good severity.

## Quantities and Units model

A newer, more elaborate layer for semantically linking `EngineeringUnits` to external ontologies — a `Quantities` folder off the Server Object holds `QuantityType` Objects (e.g. "pressure", with a `Dimension` in power-representation and a `Symbol`), each with a `ServerUnits` list of the actual units used, and `HasDictionaryEntry` References out to **Syntax References**: UCUM, QUDT, IEC CDD, UNECE trade codes, or LaTeX `siunitx` — letting a Client (or a human) resolve "what does unit X actually mean" against an established external vocabulary instead of just a display string. Niche compared to the core DataItem model above, but relevant if you need cross-vendor unit reconciliation.

## Skipped as legacy/pure reference

- **Annex A (OPC COM DA → UA mapping)** — normative but only relevant when bridging a classic COM-based OPC DA server into UA; not needed unless doing that specific migration (see [[OPC-UA-Overview]]'s note on OPC Classic migration).
- **Annex B (UCUM symbol tables)** — a lookup table of unit codes, not a concept.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 8: Data Access) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-8/full)
