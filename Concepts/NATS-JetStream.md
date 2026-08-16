# NATS JetStream

Persistence layer built on top of core NATS messaging. Streams subscribe to subject patterns and durably capture matching messages; consumers are first-class server-managed resources that track their own delivery state.

## Core concepts

- **Subjects and streams** — a stream captures messages published to one or more subject patterns (e.g. `events.>`).
- **Push and pull consumers** — push consumers have messages sent to them by the server; pull consumers fetch on demand.
- **Ack policies** — none / all / explicit, controlling redelivery behavior.
- **Retention modes** — three options:
  - **Limits** — discard old messages by max size/count/age (default for most use cases).
  - **Interest** — keep messages only while at least one consumer exists; removed once all consumers ack.
  - **WorkQueue** — each message delivered to exactly one consumer, removed once acknowledged.
- **Clustering** — NATS-native clustering; JetStream uses Raft consensus for stream/consumer metadata, with per-stream configurable data replication.

## Delivery & durability

- **Ordering**: guaranteed within a stream. Push consumers with `max_ack_pending > 1` can see out-of-order redelivery.
- **At-least-once** by default: message redelivers if acknowledgment times out (`ack_wait`).
- **Exactly-once-like behavior**: achieved via message deduplication using the `Nats-Msg-Id` header — the stream rejects duplicates within its dedup window (not transactional like Kafka's EOS).

## Performance

Optimized for low latency over sustained throughput: smaller default batch sizes, synchronous acks by default, optional memory storage for maximum speed. Typical throughput 50–200MB/s per server. Sub-millisecond latency out of the box within a datacenter; 1–5ms p99 with R=3 replication.

## When to reach for it

Sub-millisecond latency requirements, small teams without dedicated messaging-infra expertise, many logical subjects/channels, mixed push/pull consumption needs, edge or embedded deployments, or request-reply-style communication layered onto messaging.

## Sources

- [[2025-11-Kafka-vs-NATS-JetStream]]

## See also

- [[Kafka]] — comparable streaming system with different tradeoffs (higher throughput, long retention, more operational complexity)
