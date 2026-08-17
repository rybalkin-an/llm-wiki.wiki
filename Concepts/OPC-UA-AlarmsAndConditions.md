# OPC UA Alarms and Conditions

Detailed in Part 9 (4,348 lines) — extends the base Event model from [[OPC-UA-AddressSpace-Model]] into a full industrial alarm-management system, based on ISA 18.2 / IEC 62682. Its state models (Condition/Ack/Alarm, Shelving, ExclusiveLimit) are all built on the generic [[OPC-UA-StateMachines]] infrastructure (Part 16). This is one of the richest companion specs and directly relevant to any SCADA/HMI-adjacent integration work.

## Condition → AcknowledgeableCondition → Alarm

A **Condition** represents the state of a system or component (temperature over limit, device needs maintenance, a batch step needing confirmation) — a subtype of `BaseEventType` with actual persistent state, not just a fire-and-forget Event. Three layers of specialization:

1. **ConditionType** (base) — `Enabled`/`Disabled` primary state. A transition to Disabled stops further Event generation until re-enabled; ISA 18.2/IEC 62682 have since dropped disable/enable entirely, so **the spec itself now recommends never disabling alarms** — it's kept only for backward compatibility.
2. **AcknowledgeableConditionType** — adds `AckedState` (and optionally `ConfirmedState` for a stricter two-step "I saw it" → "I fixed it" workflow). Not exclusively for alarms — also used for simple confirmable events like an operator-initiated grade change that just needs acknowledgment.
3. **AlarmConditionType** — adds `ActiveState` (the situation exists right now) plus `SuppressedState`, `OutOfServiceState`, and `ShelvingState`, each settable by a different actor (system logic, maintenance staff, operator respectively) and each distinct from `Disabled`: a suppressed/shelved/out-of-service Alarm is still fully live and still reportable — it's just hidden from a display, versus Disabled which stops functioning entirely. `SuppressedOrShelved` is the convenience flag a Client checks to decide whether to actually show it.

## ConditionBranches and Refresh

A Condition can have multiple **branches** — the trunk (current state, `BranchId = NULL`) plus separate branches preserving prior states that still need attention (e.g. a safety system requiring every transition into Active to be individually acknowledged, even if several happened in quick succession). Branches get deleted once acknowledged or once they reach a final state with `Retain = False`.

Because a new Subscription only sees *future* transitions, a Client must call the **`ConditionRefresh`** Method to learn current state: the Server replies with a `RefreshStartEventType`, then one Event per retained Condition/branch, then `RefreshEndEventType`. A well-behaved "current alarm display" Client flags existing entries suspect on `RefreshStart`, clears the suspect flag as matching entries arrive, and drops anything still suspect at `RefreshEnd`. A `RefreshRequiredEventType` tells the Client to redo this — e.g. after the Server itself lost sync with an underlying system. These three special EventTypes always bypass Subscription content filters, so a Client can't accidentally filter them out.

## Alarm mechanics

- **Delays**: `OnDelay` suppresses nuisance alarms from a signal briefly overshooting; `OffDelay` holds an alarm active for a period after the condition clears, to stop rapid re-triggering ("chattering").
- **Deadbands** (`HighDeadband`, `LowDeadband`, etc. on `LimitAlarmType`) delay the *return to normal* until the value has moved comfortably back past the limit, not just barely crossed it — noise-tolerant hysteresis.
- **ReAlarmTime** — if an Alarm hasn't cleared within this window, the Server re-raises it (resets silence/ack state, bumps it back to the top of an alarm list); `ReAlarmRepeatCount` tracks how many times this has happened, useful for auto-escalating priority on a stuck alarm.
- **LatchedState** — once Active, stays retained (even after the underlying condition clears) until explicitly `Reset()`; calling `Reset` while still Active is an error (`Bad_InvalidState`) — the point is to force an explicit acknowledgment step even after physical recovery, useful when a real-world inspection is required.
- **AlarmGroupType / AlarmSuppressionGroupType** — group related alarms (e.g. "first sensor to trip" tracking via `FirstInGroupFlag`) or wire up automatic suppression: when any Boolean member Variable or member Alarm's ActiveState in a Suppression Group goes true, every Alarm referencing that group via `HasAlarmSuppressionGroup` gets `SuppressedState` set — the standard mechanism for taming alarm floods.
- **Shelving** (`ShelvedStateMachineType`, states `Unshelved`/`TimedShelved`/`OneShotShelved`) — **operator-initiated**, distinct from system-driven Suppression: `TimedShelve` hides an alarm for a fixed duration regardless of state changes (classic nuisance-alarm silencing); `OneShotShelve` hides it only through its current/next Active episode and auto-clears the moment it goes inactive (good for "this whole plant area is shut down" cases). `MaxTimeShelved` caps how long either can run, returning `Bad_ShelvingTimeOutOfRange` if a Client asks for longer.

## Alarm type catalog

- **`LimitAlarmType`** (abstract) — up to four configurable limits (`LowLow < Low < High < HighHigh`), each with its own optional severity and deadband; splits into:
  - **`ExclusiveLimitAlarmType`** — mutually exclusive sub-state (`LimitState`: exactly one of `LowLow`/`Low`/`High`/`HighHigh` at a time) → `ExclusiveLevelAlarmType`, `ExclusiveDeviationAlarmType` (vs. a target/setpoint rather than a fixed limit), `ExclusiveRateOfChangeAlarmType`.
  - **`NonExclusiveLimitAlarmType`** — multiple limit-states can be true simultaneously (e.g. both `High` and `HighHigh` flagged at once) → matching Level/Deviation/RateOfChange non-exclusive variants.
- **`DiscreteAlarmType`** — for values with a small fixed set of states (not exceeding a numeric limit, just being "not normal"): `OffNormalAlarmType` (active whenever the source Variable ≠ its configured `NormalState`) → `TripAlarmType` (equipment trip/fault), `InstrumentDiagnosticAlarmType` (field-device fault), `SystemDiagnosticAlarmType` (system/sub-system fault), `SystemOffNormalAlarmType` (the *Server itself* lost communication with an underlying system — the standard way to surface "my data might be stale" to Alarm Clients) → **`CertificateExpirationAlarmType`** (built-in: fires when the Server's own Certificate nears expiry, default 2-week warning, auto-clears on renewal — a genuinely useful operational alarm to actually wire up).
- **`DiscrepancyAlarmType`** — fires when a value hasn't reached an expected target within an expected time (e.g. "motor didn't report running within 5s of a start command"), with an optional `Tolerance` band.

## ConditionClasses

An orthogonal classification axis (not a subtype hierarchy of the Condition itself) so a Client can filter by *domain* regardless of which ConditionType is used: `ProcessConditionClassType`, `MaintenanceConditionClassType`, `SystemConditionClassType`, `SafetyConditionClassType`, `HighlyManagedAlarmConditionClassType`, `TrainingConditionClassType`, `StatisticalConditionClassType`, `TestingConditionClassType` — set via the `ConditionClassId` Property. [[OPC-UA-LogObject]] (Part 26) adds one more to this axis, `LogEntryConditionClassType` — any Event classified with it (or a SubConditionClassId of it) gets automatically collected into a LogObject as a LogRecord, letting PLC-program-generated Conditions land in a standard diagnostic log without any Server-code awareness of them.

## StateMachine effects on Alarms

`HasEffectDisable`/`HasEffectEnable`/`HasEffectSuppressed`/`HasEffectUnsuppressed` are ReferenceTypes from a **process/equipment StateMachine's Transition** to the Alarm(s) it should affect (an Object, an AlarmType — cascading to all instances below it — or a specific Alarm instance). This is how "tank goes into shutdown mode" cleanly cascades into "suppress all of the tank's level alarms" without bespoke per-alarm logic.

## Alarm summary and metrics

`AlarmStateVariableType` can be attached to any Object/Variable to roll up everything beneath it in the `HasNotifier` hierarchy: `HighestActiveSeverity`, `HighestUnackSeverity`, `ActiveCount`, `UnacknowledgedCount`, `UnconfirmedCount`, plus an optional `ContentFilter` to scope which alarms count. A companion `AlarmMetricsType` exists for ISA-18.2-style alarm-system health metrics (rates, floods) at any level of the hierarchy — Server-wide or scoped to one piece of equipment.

## Operational notes

- Recommended Severity convention: 1-1000 overall, but **Alarms specifically should use 400-1000**, subdivided further by the application.
- On Server/AlarmManager restart, the current `ActiveState` must always be recovered accurately — losing track that a device is genuinely in alarm is explicitly called out as unacceptable, even if secondary details (comment, ack state) are allowed to be lost.
- Redundant Servers ([[OPC-UA-Services]]) must produce **identical `EventId`s** for the same Event across the redundant set (shared state or a deterministic generation algorithm) — Cold/Warm failover requires a Client-initiated `ConditionRefresh`; Hot failover requires one only if the Server signals `RefreshRequiredEventType`; transparent redundancy requires nothing from the Client.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 9: Alarms and Conditions) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-9/full)
