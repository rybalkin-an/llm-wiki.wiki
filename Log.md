# Log

Append-only chronological record of ingests, queries, and lint passes. Each entry starts with a consistent prefix so it stays greppable: `## [YYYY-MM-DD] <type> | <title>` where `<type>` is `ingest`, `query`, or `lint`.

## [2026-08-16] ingest | Kafka vs NATS JetStream

Ingested `raw/assets/nats-vs-kafka.txt`. Added Sources/2025-11-Kafka-vs-NATS-JetStream.md, created Concepts/Kafka.md and Concepts/NATS-JetStream.md, added a new Engineering category to Home.md.

## [2026-08-17] ingest | OPC UA Specification Series (part 1/26)

Started full ingest of `raw/assets/opc-ua-specs/` (26-part OPC 10000 series) per Aleksei's direction — deep read of all parts, one at a time, with review at each step. Added Sources/2026-08-OPC-UA-Specification-Series.md as the running catalog/tracker for all 26 parts. Read Part 1 (Overview and Concepts) and wrote Concepts/OPC-UA-Overview.md covering AddressSpace/Node/Reference model, ClientServer vs PubSub, security (SecureChannel/Session/Profiles), Service Sets, PubSub mechanics, global services, and redundancy.

Read Part 2 (Security Model) and wrote Concepts/OPC-UA-Security.md: threat model and mitigations, ClientServer's Application/Communication/Transport security layering, PubSub SecurityGroups + Security Key Service, SecurityPolicies/Profiles/Security Modes, application vs. user authentication, certificate management (self-signed vs CA vs GDS-managed), RSA vs ECC, auditing, and deployment best practices (entropy, least-privilege, zero-trust fit).

Read Part 3 (Address Space Model, 3492 lines) and wrote Concepts/OPC-UA-AddressSpace-Model.md: the 8 NodeClasses, Properties vs DataVariables, the subtyping/InstanceDeclaration/ModellingRules type system (Mandatory/Optional/Placeholder/ExposesItsArray), Interfaces vs AddIns, the full ReferenceType hierarchy, the DataType model (Built-in/Simple/Structured/Enumeration/OptionSet/abstract, plus the newer DataTypeRefinement/SubtypeRestriction mechanisms), and standard EventTypes (Audit tree, ModelChangeEvents/NodeVersion coupling, SemanticChangeEvent). Skipped the built-in DataType catalog (Clause 8, mostly self-explanatory scalar types) and Annexes B/C (UML model and graphical notation conventions) as reference material not worth summarizing.

Read Part 4 (Services, 5827 lines) and wrote Concepts/OPC-UA-Services.md: the Service error model, Discovery/SecureChannel/Session Service Set behaviors (SecurityToken 75%/25% renewal discipline, N+1 channel rule, proof-of-possession signatures), NodeManagement/View/Attribute/Method Service Sets, the MonitoredItem model (sampling/mode/filter/queue/triggering) and Subscription model (keep-alive, sequence numbers, retransmission queue, state machine, durable subscriptions), plus clause 6 cross-cutting behaviors: the Certificate validation pipeline, Authorization Service handshakes, per-Service-Set auditing requirements, Server/Client/Network redundancy (transparent vs Cold/Warm/Hot/HotAndMirrored, ServiceLevel bands), and the reconnection procedure. Skipped the deprecated Query Service Set and Clause 7's common parameter-type reference tables (StatusCode/DataValue/etc. — pure wire-format reference already touched on inline). Next: Part 5 (Information Model).
