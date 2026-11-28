# Error Handling in Event-Driven Architecture — Quick Notes

> See also: [Event-Driven Architecture Deep Dive](../59_Event_Driven_Architecture_Deep_Dive/README.md) | [Event-Driven APIs in Microservices](../62_Event_Driven_APIs_in_Microservices/README.md) | [Message Queue](../45_Message_Queue/README.md)

## What is it?
Error handling in EDA is the set of techniques for detecting, containing, and recovering from failures that occur during event publishing, delivery, or processing in asynchronous systems.

## Why it matters
- Failures in async systems are silent by default — without explicit handling, events are lost with no visible error
- A single bad event can stall an entire consumer partition if not isolated
- Distributed workflows require coordinated rollback when partial failures occur

## Error Types
| Type | Description | Example |
|---|---|---|
| **Transient** | Temporary — resolves on retry | Network timeout, brief DB overload |
| **Non-Retryable** | Permanent — needs code/data fix | Malformed event, schema mismatch |
| **Communication** | Broker unreachable | Kafka down, DNS failure |
| **Processing** | Business logic failure | Invalid order state transition |
| **Validation** | Bad/incomplete event payload | Missing required field |
| **Infrastructure** | Downstream service unavailable | DB crash, third-party API down |

## Core Techniques

### 1. Retry with Exponential Backoff + Jitter
- Retry after increasing delays: 1s → 2s → 4s → 8s…
- **Jitter** adds randomness to prevent thundering herd (all consumers retrying at the same instant)
- Always cap max retries to avoid infinite loops

```
delay = min(cap, base * 2^attempt) + random_jitter
```

### 2. Dead Letter Queue (DLQ)
- Events exceeding the retry limit — or non-retryable failures — are routed to a DLQ
- Allows investigation, manual fix, and safe reprocessing without blocking the main queue
- **DLQ is mandatory** — without it, poison messages silently disappear

> Basic DLQ concept covered in [Message Queue](../45_Message_Queue/README.md)

### 3. Idempotent Processing
- Retries and at-least-once delivery mean the same event may arrive multiple times
- Consumers must produce the same result regardless of how many times they process an event
- Implement via: unique event ID deduplication table, database upserts, conditional writes

> At-least-once delivery context in [Event-Driven Architecture Deep Dive](../59_Event_Driven_Architecture_Deep_Dive/README.md)

### 4. Circuit Breaker Pattern
Prevents cascading failures by cutting off calls to an unhealthy dependency.

| State | Behaviour |
|---|---|
| **Closed** | Normal — requests flow through, failures counted |
| **Open** | Dependency failing — all requests rejected immediately (fail fast) |
| **Half-Open** | Trial — limited requests sent; success → Closed, failure → Open |

> Mentioned briefly in [Event-Driven APIs in Microservices](../62_Event_Driven_APIs_in_Microservices/README.md)

### 5. Compensating Transactions (Saga Rollback)
- When a step in a multi-service workflow fails, previously completed steps must be **explicitly undone**
- Each service publishes a compensating event that reverses its own committed action
- Used in the **Saga pattern** — no distributed lock, just local commits + compensating events

```
Order Placed → Payment Charged → Inventory Reserved → [FAIL: Shipping]
                ↓                      ↓
        Refund Payment         Release Inventory   ← compensating events
```

> Saga pattern covered in [Event-Driven APIs in Microservices](../62_Event_Driven_APIs_in_Microservices/README.md)

## Observability
| Signal | What to track |
|---|---|
| **Logs** | Event ID, correlation ID, error type, retry count — mask sensitive data |
| **Metrics** | Consumer lag, failure rate, DLQ depth, retry rate, processing latency |
| **Tracing** | Distributed trace IDs across async hops to reconstruct event flow |

## Trade-offs
| Pro | Con |
|---|---|
| Retries handle transient failures automatically | Retries can break event ordering |
| DLQ isolates bad events, keeps queue moving | DLQ requires manual monitoring and reprocessing |
| Idempotency enables safe retries | Deduplication adds storage and lookup cost |
| Circuit breaker prevents cascading failures | Half-open recovery adds complexity |
| Compensating transactions maintain consistency | Compensation logic doubles the code per step |

## When to use / avoid
- **Use when:** building async microservices where partial failures must not corrupt shared state
- **Avoid skipping DLQ when:** events carry financial or state-critical data — silent loss is unacceptable
- **Avoid naive retries when:** the error is non-retryable (e.g. schema validation) — fix the event first

## Real-world examples
- **AWS SQS:** built-in DLQ + configurable max receive count before routing to DLQ
- **Apache Kafka:** consumer retries + separate dead-letter topic; Kafka Streams has built-in retry/DLQ APIs
- **Uber (Saga):** uses compensating events across ride, payment, and driver services on failure
- **Netflix:** circuit breaker via Hystrix/Resilience4j to stop cascading failures between microservices

## Common interview questions
- What happens when a consumer fails to process an event? Walk through retry → DLQ flow.
- How do you prevent duplicate processing when retries are enabled?
- Explain exponential backoff with jitter — why is jitter necessary?
- What are the three states of a circuit breaker and when does it transition?
- How does the Saga pattern handle rollback in distributed transactions?
- How do you monitor an event-driven system for failures?

## Golden rules (memorise these)
- **Retries need jitter** — without it, all consumers hammer the dependency simultaneously after an outage
- **Every consumer must be idempotent** — at-least-once delivery is the default; duplicates will arrive
- **DLQ is not optional** — no DLQ means poison messages silently halt your consumers
- **Circuit breaker = fail fast** — better to reject requests immediately than queue them against a dead service
- **Compensating ≠ rollback** — you cannot undo a sent email; design compensating actions carefully...
