# OPC UA State Machines

Detailed in Part 16 (772 lines) — the generic state-machine modeling infrastructure that [[OPC-UA-AlarmsAndConditions]] (Part 9, Alarm/Shelving/ExclusiveLimit state models) and [[OPC-UA-Programs]] (Part 10, the Program FSM) are both built on top of. Deliberately minimal: states, transitions, causes (Methods), effects (Events) — no parallel states, forks/joins, or history states, though the base is extensible enough that companion specs add exactly that (see ChoiceState/Guards below).

## StateMachineType vs. instance

- **`StateMachineType`** (abstract description) vs. a concrete **StateMachine instance** (just tracks current state) — the same type-vs-instance split as everywhere else in [[OPC-UA-AddressSpace-Model]]. `CurrentState` and `LastTransition` are Variables on the instance; if the machine (or a SubStateMachine whose parent state isn't active) isn't currently active, both read back with StatusCode `Bad_StateNotActive` rather than a stale value.
- **`FiniteStateMachineType`** — the concrete case where every possible State and Transition is known up front and modeled explicitly as Nodes (`StateType`/`TransitionType` Objects) rather than left implicit. Once a concrete (non-abstract) FiniteStateMachineType defines its States/Transitions, **subtypes cannot add or remove them** — only add SubStateMachines, Causes, or Effects. This mirrors how [[OPC-UA-Programs]]' Program FSM is fixed and only extended via nested sub-state-machines, never by inventing new top-level states.
- **`AvailableStates`/`AvailableTransitions`** — a specific *instance* may support only a subset of what its type defines (e.g. a limit alarm instance wired to a sensor that only supports Hi/HiHi, not Lo/LoLo), and this subset can even change at runtime (e.g. entering a maintenance mode) — the type declares the maximum vocabulary, the instance declares what's actually live right now.

## The five building blocks

- **State** (`StateType` Object) — has a `StateNumber`, unique within its StateMachine (not globally — a SubStateMachine can safely reuse numbers from its parent). At most one State can be an `InitialStateType` — the state a machine (or SubStateMachine) enters on activation.
- **Transition** (`TransitionType` Object) — exactly one `FromState` and one `ToState` Reference (both required); optionally one or more `HasCause` References (typically Methods — calling one can trigger the transition, though a transition can equally be internally-triggered with no client-visible cause at all) and `HasEffect` References (typically an EventType — triggering the transition fires that Event).
- **SubStateMachine** (`HasSubStateMachine`) — nests another whole StateMachineType instance under a specific State, only active while that parent State is active. A transition straight into the parent state normally routes the sub-machine to *its* initial state, but a transition can instead target a specific sub-state directly, bypassing the sub-machine's own initial state.
- **StateVariableType`/`TransitionVariableType`** — the human-readable + machine-readable (`Id`, `Name`, `Number`) representation used both on live `CurrentState`/`LastTransition` Variables and embedded in `TransitionEventType` Events, so a Client subscribing to transition Events gets the same identifying fields it would get by reading the state directly.
- **`TransitionEventType`**/**`AuditUpdateStateEventType`** — the former just reports a transition happened (From/To state + which transition); the latter is specifically the auditing companion (`OldStateId`/`NewStateId`), tying into [[OPC-UA-Security]]'s auditing model for any state change caused by a Method call.

## Subtyping rules (stricter than ordinary ObjectTypes)

Because States and Transitions have no ModellingRule (they're metadata on the type, not instantiated per-instance the way Variables/Objects are), ordinary [[OPC-UA-AddressSpace-Model]] instantiation rules don't apply — instead: every State/Transition on a supertype must be **replicated identically** (same BrowseName, same StateNumber/TransitionNumber) on any subtype, and a non-abstract StateMachineType's subtypes may only *add* — new SubStateMachines, new Causes/Effects on existing Transitions — never remove or add new top-level States/Transitions. This is exactly why [[OPC-UA-AlarmsAndConditions]]' Alarm hierarchy (ExclusiveLimitAlarmType → ExclusiveLevelAlarmType, etc.) extends by nesting rather than by redefining the base Active/Inactive shape.

## ChoiceState and Guards (extension for branching)

A later addition covering conditional branching without violating "no new states on subtype":
- **`ChoiceStateType`** — a pseudo-state that's exited the instant it's entered; which outgoing Transition actually fires is decided by evaluating **Guards** on each candidate Transition (`HasGuard` Reference to a `GuardVariableType`). A ChoiceState's outgoing Transitions must have no `HasCause` — since nothing external triggers them, the Guards alone decide.
- **`ExpressionGuardVariableType`** — a machine-evaluable Guard: a `ContentFilter` (same filter language as [[OPC-UA-Services]]' event/query filters, restricted to basic operators) evaluated against Variables on the StateMachine's owning Object.
- **`ElseGuardVariableType`** — the fallback: true only if every other Guard leaving that State evaluates false, guaranteeing a well-formed ChoiceState always has *some* valid exit (at most one Else Guard per State, and it must be the Transition's only Guard). The spec's own worked example is a simplified robot: load a program → ChoiceState checks if the robot is already on the right path (`Expression` Guard) → ready immediately, or (`Else`) → needs a `Prepare()` step first.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 16: State Machines) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-16/full)
