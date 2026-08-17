# OPC UA Programs

Detailed in Part 10 (1,022 lines — a short, self-contained companion spec) — the model for **complex, stateful, long-running Functions**, as distinct from a plain [[OPC-UA-Services]] `Call`. A Method is a one-shot function call (calculate something, reset a counter); a **Program** is something with a lifecycle a Client needs to start, monitor, and potentially pause/resume/abort — running a batch process, executing a machine-tool part program, managing a firmware/domain download.

## Program Finite State Machine (PFSM)

Every Program is an instance of `ProgramStateMachineType` (subtype of the generic `FiniteStateMachineType` from [[OPC-UA-StateMachines]], Part 16), with four standard states and nine standard transitions:

| State | Meaning |
|---|---|
| `Ready` | initialized, can be started |
| `Running` | actively executing |
| `Suspended` | paused, can resume from where it left off |
| `Halted` | terminal or failed — needs `Reset` before it can run again |

Standard transitions, each caused by a **Program Control Method** (or internally by the Server) and each emitting an **Event** as its effect: `Start` (Ready→Running), `Suspend` (Running→Suspended), `Resume` (Suspended→Running), `Halt` (Running/Suspended/Ready→Halted), `Reset` (Halted→Ready). A Program only needs to implement the subset of Methods that make sense for it — e.g. a Program that can't be paused simply omits `Suspend`/`Resume` from its type definition entirely, and a Client can tell from the AddressSpace which controls exist rather than guessing.

Vendors extend this by nesting **sub-state-machines under a base state** — e.g. the spec's own worked example (`DomainDownloadType`, a firmware-transfer Program) adds an `Opening → Sending → Closing` sub-machine under `Running`, and an `Aborted`/`Completed` sub-machine under `Halted`, giving Clients finer-grained visibility into what "Running" actually means for this specific Program without changing the base FSM contract.

## Causes, effects, and result data

- Every transition has a `HasCause` Reference to the Method that triggers it and a `HasEffect` Reference to the Event type it fires — `ProgramTransitionEventType` (carries `IntermediateResult` data relevant to that specific transition, e.g. bytes-transferred-so-far) and optionally `AuditProgramTransitionEventType` (audits *who* called the Method and when, tying back to [[OPC-UA-Security]]'s auditing model).
- **Intermediate result data** is transient, delivered only via the transition Event — if no Client is subscribed when it happens, it's simply lost (not retained for later polling).
- **Terminal (final) result data** is different: it persists in a `FinalResultData` Object after the Program stops, so a Client that wasn't watching live can still read final performance/failure info after the fact — until the Program Invocation itself is deleted.
- `ProgramDiagnostic2Type` (the "2" distinguishing it from an earlier, flawed version kept only for backward compat) tracks operational history per invocation: which Session created it, the last Method called and by which Session, its last input/output argument values, and its last return status — useful for after-the-fact debugging of "what did this Program actually do."

## Lifetime and instancing

- **`Creatable`/`Deletable`/`AutoDelete`** Properties control whether a Client can spin up or tear down Program Invocations itself, or whether that's Server/vendor-controlled only; `AutoDelete` means the Server removes the instance automatically once it terminates.
- **Multiple instancing**: a Server can run several Invocations of the same Program type in parallel (e.g. one domain-download per target device), each independently addressable and controllable — `InstanceCount`/`MaxInstanceCount` cap and report how many exist.
- **Recycling**: some Programs run once and get discarded; others are reusable via `Reset` after reaching `Halted`, tracked by `RecycleCount`/`MaxRecycleCount` (0 = never recyclable, negative = unlimited).

## Security note

Since Programs can drive real control actions, the spec explicitly calls out restricting them to authorized users and recommends emitting `AuditUpdateMethodEvent`s to track how often and by whom Programs are being run — the same least-privilege posture [[OPC-UA-Security]] recommends generally.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 10: Programs) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-10/full)
