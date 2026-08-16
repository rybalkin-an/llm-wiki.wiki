# Kafka

Distributed commit-log messaging system. Messages are appended to partitioned topics; each partition is an ordered, immutable log that consumers read via tracked offsets.

## Core concepts

- **Topics and partitions** — a topic is split into partitions for parallelism; each partition is strictly ordered.
- **Consumer groups** — multiple consumers share a topic's partitions, each partition owned by exactly one consumer in the group at a time.
- **Offsets** — consumers own their offset, enabling independent progress and replay from any point.
- **Replication** — partitions replicate across brokers with leader election for fault tolerance.
- **KRaft mode** (since Kafka 3.3) — a controller quorum of brokers runs Raft consensus for cluster metadata, replacing ZooKeeper.

## Delivery & durability

- **Ordering**: strict within a partition; not guaranteed across partitions.
- **At-least-once** by default: broker writes to in-sync replicas, consumer commits offset after processing; uncommitted messages redeliver on consumer crash.
- **Exactly-once semantics (EOS)**: idempotent producers + transactional messaging, allowing atomic writes across multiple partitions and consumers reading only committed messages.
- **Retention**: `delete` (age/size-based cleanup) or `compact` (keep only the latest value per key — used for changelog-style topics).

## Performance

Optimized for sustained high throughput over low latency: batched writes, zero-copy reads, compression (lz4/zstd/snappy), sequential disk access. Typical throughput 100MB/s–1GB/s per broker. Tuned for low latency (disabling batching, `WaitForLocal` acks) can reach 5–10ms p99, trading off durability/throughput.

## When to reach for it

Long-term event replay, sustained multi-GB/s ingestion, stream-processing ecosystems (Kafka Streams, Flink), cross-topic transactional exactly-once processing, or existing Kafka infrastructure (Kafka Connect, Schema Registry).

## Sources

- [[2025-11-Kafka-vs-NATS-JetStream]]

## See also

- [[NATS-JetStream]] — comparable streaming system with different tradeoffs (lower latency, simpler ops, lower throughput)
