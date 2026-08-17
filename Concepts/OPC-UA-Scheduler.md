# OPC UA Scheduler

Detailed in Part 24 (948 lines) — a self-contained Information Model for exposing *when* an OPC UA Server should run scheduled actions (write a Variable, call a Method), plus the calendars that feed exceptions into that schedule. Think building-automation timers (heating setpoints, lighting) generalized into a standard model, rather than anything specific to industrial control loops.

## Two ObjectTypes: Calendar and Schedule

- **`CalendarType`** — a named, reusable set of dates (`DateList`), exposed as a live boolean `PresentValue` ("is today in this calendar's dates, per the Server's local time"). Meant to be shared across multiple schedules — the worked example defines separate calendars for variable holidays (Easter, Ascension), fixed holidays (New Year's, Christmas), and school vacation date ranges, each referenced independently by whichever schedules need them.
- **`ScheduleType`** — the actual schedule, built from two independent, optionally-combined pieces:
  - **`WeeklySchedule`** — a fixed 7-entry array (Monday..Sunday), each a `DailyScheduleType` (a list of time→actions pairs) — the routine weekly pattern.
  - **`ExceptionSchedule`** — an array of `SpecialEventType`, each with a `Period` (either an inline date/range/recurring-pattern or a reference to a `CalendarType` Object), its own list of time→actions pairs, and an `EventPriority` (lower number wins). This is where holidays, one-off overrides, and calendar references live.
  
  At least one of the two must be present. **Priority order when both apply**: any matching ExceptionSchedule entry always wins over the WeeklySchedule, and among multiple matching ExceptionSchedule entries, the lowest `EventPriority` number wins — the spec's example stacks a facility-manager override (priority 13) over IT's (12) over the school board's (11), so more specific/authoritative actors can be given a lower number to guarantee precedence regardless of matching order.

## Date matching: DateType's wildcard fields

The whole exception mechanism rests on one flexible structure, `DateType` (Year/Month/DayOfMonth/DayOfWeek), where any field can be a concrete value or a wildcard: `Month` can be `Odd`/`Even`/`Unspecified` as well as a calendar month; `DayOfMonth` similarly adds `LastDayOfMonth`/`OddDayOfMonth`/`EvenDayOfMonth`; `Year=0` means "any year." `DayOfMonth` and `DayOfWeek` are mutually exclusive — set one, leave the other `Unspecified` — which is how "every Wednesday" and "every 24th of December" are both expressible through the same structure. `DateRangeType` (start/end `DateType`) is more constrained: only fully-concrete or fully-wildcard dates are allowed on each end, no mixing.

## Actions and startup semantics

Each scheduled time point (`TimeActionsType`: a `TimeType` hour/minute/second plus a list of actions) can carry one or more actions, extensibly typed via the abstract `BaseActionType` (tracks `LastActionResult` as a StatusCode — Good/Bad/Uncertain, the last covering "never run or Server forgot after a restart"). Two concrete subtypes ship in the base spec: `WriteLocalVariableActionType` (NodeId + value to write) and `CallLocalMethodActionType` (ObjectId + MethodId + input values, remembering `LastOutputValues` from the last run) — both scoped to "local" targets in the same Server, leaving room for other Information Models to define richer action subtypes later.

A subtlety worth remembering: schedule times are always UTC (a `LocalTime` Property tells a Client how to convert for display, and changing it is Server-specific whether it retroactively shifts anything), and **startup behavior is configurable** via `ApplyLastAfterStart` — when TRUE, a Server that (re)starts mid-schedule finds the last action set that should already have fired and executes it immediately (so a heating setpoint isn't stuck on a stale value after a reboot); when FALSE, it just waits for the next future scheduled time and ignores anything already missed.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 24: Scheduler) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-24/full)
