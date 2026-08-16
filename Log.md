# Log

Append-only chronological record of ingests, queries, and lint passes. Each entry starts with a consistent prefix so it stays greppable: `## [YYYY-MM-DD] <type> | <title>` where `<type>` is `ingest`, `query`, or `lint`.

## [2026-08-16] ingest | Kafka vs NATS JetStream

Ingested `raw/assets/nats-vs-kafka.txt`. Added Sources/2025-11-Kafka-vs-NATS-JetStream.md, created Concepts/Kafka.md and Concepts/NATS-JetStream.md, added a new Engineering category to Home.md.
