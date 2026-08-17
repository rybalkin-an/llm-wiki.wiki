# OPC UA Profiles and Conformance

Detailed in Part 7 — by far the shortest part (184 lines), because the actual Profile *content* moved out of the PDF and into a live database at [profiles.opcfoundation.org](https://profiles.opcfoundation.org/) (versioned faster than the doc publication cycle). This part just defines the conformance *model* other parts reference constantly (e.g. [[OPC-UA-Security]]'s SecurityPolicies, [[OPC-UA-Services]]'s redundancy/durable-Subscription minimums).

## The conformance hierarchy

`TestCase` → tests a → `ConformanceUnit` (a specific testable feature slice — a group of Services, part of a Service, or an information-model chunk; no feature appears in more than one ConformanceUnit) → aggregated into a → `Profile` (a named, testable bundle of ConformanceUnits *and other Profiles* — including a Profile makes it mandatory, recursively). `ConformanceGroup` is a purely organizational label over ConformanceUnits (Service Sets, security, transport, per-information-model) — it has zero effect on testing itself.

A **Facet** is a Profile that isn't meant to stand alone — it covers one specific feature (e.g. "DataChange Subscriber Client Facet") and is meant to be combined with an **Application Profile** (the category that adds the baseline transport + security requirements needed for a functional application at all).

## Profile Categories

`Application Profiles`, `Server`, `Client`, `Publisher`, `Subscriber`, `Transport` (protocol mappings — its URI has to appear in an EndpointDescription), `Security` (SecurityPolicies — URI appears in EndpointDescriptions from `GetEndpoints`), `Global Directory Service`.

## Conformance rules

- All **mandatory** ConformanceUnits in a claimed Profile must be implemented and pass certification.
- **Optional** ConformanceUnits: fine to skip, but if you claim support, it must pass certification too — the test report explicitly lists which optional units were exercised.
- Versioning is year-suffixed as Profiles evolve: `Core Server Facet` → `Core 2017 Server Facet` → `Core 2022 Server Facet`.
- Real applications virtually always combine several Profiles — a single Profile alone "may not yield a complete application." Example from the spec: an HMI Client = `Minimum UA Client 2022 Profile` + `Data Access Client Facet` + `DataChange Subscriber Client Facet` + `Attribute Write Client Facet` → gets you UA-TCP/Security/Binary transport, Subscriptions, Writes, and the DA model, nothing more.
- `Standard UA Client Profile` exists specifically for generic Clients that need to talk to a *wide, unpredictable* range of Servers (broad functional coverage); a purpose-built Client (e.g. a trend/history viewer) should scope down to just the Profiles/Facets it actually needs rather than implementing everything.
- **Practical implication for evaluating a real Server/Client**: don't assume Subscription support — some Servers only implement Read/Write; a well-behaved generic Client falls back accordingly.

## Sources

- [[2026-08-OPC-UA-Specification-Series]] (Part 7: Profiles) — [full spec text](https://reference.opcfoundation.org/specs/OPC-10000-7/full)
