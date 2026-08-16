# Kafka vs NATS JetStream (article, 2025-11-06)

**Raw source:** `raw/assets/nats-vs-kafka.txt`
**Tags:** distributed-systems, golang, kafka, messaging, nats

A technical comparison of Kafka and NATS JetStream as distributed messaging/streaming systems: architecture, delivery semantics, retention, performance, and operational characteristics, with Go client examples for both.

## Summary

Kafka and JetStream solve the same broad problem — durable, replayable event streaming — with different tradeoffs:

- **Kafka** is a distributed commit log: partitioned topics, strict per-partition ordering, consumer-tracked offsets, disk-persisted with configurable retention. KRaft (since Kafka 3.3) replaced ZooKeeper for metadata/consensus.
- **JetStream** is a persistence layer on top of core NATS: subject-based streams, push or pull consumers, configurable ack policies, three retention modes (limits / interest / work-queue).

See [[Kafka]] and [[NATS-JetStream]] for the concept pages this source contributed to.

## Key comparison points

| Aspect | Kafka | NATS JetStream |
|---|---|---|
| Core model | Distributed commit log | Subject-based streams |
| Ordering | Per partition | Per stream |
| Latency | 5-10ms (tuned) | Sub-millisecond |
| Throughput | 100MB/s - 1GB/s per broker | 50-200MB/s per server |
| Retention | Time/size-based, compaction | Limits, interest, work-queue |
| Exactly-once | Transactions + idempotent producer | Message deduplication (`Nats-Msg-Id`) |
| Operations | More complex, JVM-based | Simpler, single binary |

**When to choose Kafka:** long-term replay, sustained high throughput, stream-processing ecosystem (Kafka Streams/Flink), cross-topic exactly-once transactions, existing Kafka infrastructure.

**When to choose JetStream:** sub-millisecond latency, simpler ops with a small team, many logical subjects, mixed push/pull consumption, edge/embedded deployments, request-reply patterns.

**Hybrid pattern noted in the article:** JetStream at the edge for real-time fan-out and local aggregation, bridged to Kafka as the central data lake for analytics/long-term storage.

## Notes

- Article includes full Go client examples: `sarama` for Kafka (producer + consumer group), `nats.go` for JetStream (publisher + durable pull consumer).
- No claims here conflict with anything else currently in the wiki (first source on this topic).
