# State Restoration in Event-Driven Microservices — Quick Notes

> See also: [Event Sourcing Pattern](../60_Event_Sourcing_Pattern/README.md) | [Event Sourcing vs Event Streaming](../61_Event_Sourcing_vs_Event_Streaming/README.md) | [Error Handling in EDA](../63_Error_Handling_in_Event_Driven_Architecture/README.md)

## What is it?
State restoration is the process of recovering a microservice's application state and resuming event processing after a failure — without losing data or reprocessing events incorrectly.

## Why it matters
- Services crash; without a recovery strategy, in-flight events and accumulated state are lost permanently
- At-least-once delivery means recovery must handle duplicates safely (idempotency is mandatory)
- Interviewers test whether you can design a system that survives failures, not just one that works under normal load

## Two Recovery Operations
Every failure recovery has two independent phases:

| Phase | Goal | Mechanism |
|---|---|---|
| **Application State Restoration** | Recover lost/corrupted data | Snapshots, event replay, DB replicas, backups |
| **Message Processing Recovery** | Resume consuming from the right position | Broker offsets, stream checkpoints |

Both must succeed for full recovery — restoring state but replaying already-processed events causes duplicates; resuming offsets without restoring state causes incorrect results.

## Key Techniques

### 1. Event Replay
Reconstruct current state by reprocessing stored events from the beginning (or from a snapshot).

> Event sourcing basics and replay cost covered in [Event Sourcing Pattern](../60_Event_Sourcing_Pattern/README.md)

### 2. Snapshotting
Periodically save a full state snapshot at a known event version. On recovery, load the latest snapshot then replay only the events that came after it — avoids replaying the entire history.

```
Full recovery = load snapshot(v500) + replay events v501..v600
```

> Snapshot concept covered in [Event Sourcing Pattern](../60_Event_Sourcing_Pattern/README.md)

### 3. Offset / Checkpoint Management
Brokers (Kafka, SQS) track consumer position via **offsets**. Stream processors (Flink, Spark) use **checkpoints**.

- Commit offsets **only after** the result is durably stored — committing early risks losing events on crash
- Seek back to the last committed offset on restart to resume without gaps

> Offset vs checkpoint distinction covered in [Event Sourcing vs Event Streaming](../61_Event_Sourcing_vs_Event_Streaming/README.md)

### 4. Idempotent Processing
Recovery inevitably reprocesses some events. Consumers must deduplicate using stored event IDs to prevent double side-effects (e.g. charging a card twice).

```
IF event_id NOT IN processed_events:
    apply(event)
    store(event_id)
```

### 5. Data Replication
Maintain synchronous or asynchronous replicas of service state across nodes. On primary failure, a replica promotes instantly — no replay needed.

| Replication Type | Consistency | Recovery Speed |
|---|---|---|
| Synchronous | Strong (no data loss) | Fast (replica is current) |
| Asynchronous | Eventual (small lag) | Fast but may miss recent writes |

## Failure Recovery Flow

```
1. Service crashes mid-processing
        ↓
2. Restart: load latest snapshot (if available)
        ↓
3. Replay events from snapshot version → current
        ↓
4. Seek broker offset to last committed position
        ↓
5. Resume consuming — deduplicate via event IDs
        ↓
6. Commit offset only after durable state write
```

## Trade-offs
| Pro | Con |
|---|---|
| Event log is source of truth — always replayable | Large event streams → slow recovery without snapshots |
| Snapshots cut replay time significantly | Snapshot storage adds cost and complexity |
| Offset management gives precise resume point | Early offset commit → data loss; late commit → duplicates |
| Replication gives near-instant failover | Async replication can lose the most recent writes |
| Idempotency makes retries safe | Deduplication store adds latency and storage overhead |

## When to use / avoid
- **Use event replay** when: you need full auditability and can tolerate slower cold-start recovery
- **Use snapshots** when: your event stream is long (thousands of events) and replay latency is unacceptable
- **Use replication** when: RTO (recovery time objective) must be near-zero and RPO (data loss tolerance) is minimal
- **Avoid committing offsets before durable write** — this is the most common cause of silent data loss on recovery

## Real-world examples
- **Apache Kafka + Flink:** Flink checkpoints state to durable storage every N seconds; on crash, restores checkpoint and seeks Kafka offset to matching position
- **Apache Kafka:** Consumer group offsets stored in `__consumer_offsets` topic; restart auto-resumes from last committed offset
- **Event-sourced services (Axon, EventStoreDB):** Snapshot + replay pattern built-in; aggregate rehydrated from snapshot + trailing events on cold start
- **AWS DynamoDB Streams:** Events replayed from stream to rebuild read models after a downstream service failure

## Common interview questions
- How does a microservice recover its state after a crash?
- What is the difference between restoring application state and recovering message processing position?
- Why must you commit a Kafka offset only after writing the result durably?
- How do snapshots reduce recovery time, and what is their trade-off?
- What happens if two recovery replays process the same event twice — how do you prevent side effects?
- How would you design a system with near-zero RPO for a stateful microservice?

## Golden rules (memorise these)
- **Commit offsets after the write, never before** — the order determines whether you lose data or get duplicates
- **Snapshots are a performance optimisation** — the event log is still the source of truth
- **Idempotency is non-negotiable in recovery** — assume every event will be processed at least twice
- **State restoration and offset recovery are independent** — both must align or recovery is broken
- **Test your recovery path regularly** — a backup never used is a backup never verified
