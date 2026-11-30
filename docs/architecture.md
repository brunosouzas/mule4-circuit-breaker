# Architecture

A Java SDK extension for Mule 4 with one scope, `circuit-breaker:execute`, that blocks calls to a backend whose recent failure rate is too high.

## Context

```mermaid
flowchart LR
    Flow[Mule flow] -->|wraps a processor chain| CB[circuit-breaker:execute]
    CB -->|runs the chain while allowed| Backend[Backend service]
    CB -->|reads and writes state per key| Store[(Persistent Object Store)]
    Replica[Other replicas of the app] -->|same store| Store
    CB -.->|CIRCUIT-BREAKER:OPEN| Flow
```

## Requirements

Functional:

1. Wrap a processor chain in a circuit identified by `circuitBreakerKey`. Calls with the same key share state.
2. Open the circuit when the failure rate over the last `windowSize` calls is above `failureRateThreshold`, once at least `minimumCalls` are recorded.
3. While open, do not run the chain and raise `CIRCUIT-BREAKER:OPEN`.
4. After `resetTimeout`, let a limited number of test calls through (`HALF_OPEN`).
5. Close the circuit after `successThreshold` successful test calls; reopen it on a failed one.
6. Count as failures only the error types listed in `failureErrorTypes`, or their subtypes.
7. Keep the whole state of a circuit behind the `CircuitStateStore` interface.

Non-functional:

- State survives in a persistent Object Store of the Mule runtime, with no infrastructure of its own.
- The cost is Object Store I/O on every call. The [README](../README.md#limits-of-shared-state) records a latency measurement on CloudHub 2.0.
- The decision logic does no I/O and is unit tested without a Mule runtime.

## Parameters

All of them are attributes of `execute`. The global configuration `circuit-breaker:config` has none, and the operation takes no configuration reference. State storage cannot be configured.

| Parameter | Default | Meaning |
|---|---|---|
| `circuitBreakerKey` | required | Identifies the circuit |
| `windowSize` | `20` | Number of recent outcomes kept; must be greater than zero |
| `minimumCalls` | `10` | Outcomes needed before the rate is evaluated |
| `failureRateThreshold` | `50` | The circuit opens when the whole-number failure percentage is greater than this |
| `resetTimeout` | `30000` | Milliseconds in `OPEN` before a test call is allowed |
| `permittedCallsInHalfOpen` | `1` | Test calls allowed in `HALF_OPEN` |
| `successThreshold` | `1` | Successful test calls needed to close |
| `failureErrorTypes` | empty | Comma-separated `NAMESPACE:IDENTIFIER` list |

Consequences of the current logic:

- With `failureErrorTypes` empty, no call counts as a failure, so the circuit never opens.
- A failed call whose error type is not listed is recorded like a success, in `HALF_OPEN` too. The error still reaches the flow.
- With `minimumCalls` greater than `windowSize`, the circuit never opens.
- With `successThreshold` greater than `permittedCallsInHalfOpen`, the circuit uses all its test permits without closing and then blocks every call, unless a test call fails and reopens it.
- A stored circuit keeps the window size it was created with until it closes after `HALF_OPEN`.

## States

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: failure rate above the threshold, with the minimum of calls
    OPEN --> HALF_OPEN: first call after resetTimeout
    HALF_OPEN --> CLOSED: enough successful test calls, window reset
    HALF_OPEN --> OPEN: a failed test call
```

The move from `OPEN` to `HALF_OPEN` is lazy: no timer runs, and the call that finds the timeout elapsed is the first test call. An outcome that arrives while the circuit is `OPEN` is ignored.

## Main flow

```mermaid
sequenceDiagram
    participant F as Flow
    participant O as CircuitBreakerOperations
    participant S as ObjectStoreCircuitStateStore
    participant E as CircuitEvaluator
    participant C as Wrapped chain
    participant K as ErrorClassifier
    F->>O: execute
    O->>S: update the key (call start)
    S->>E: onCallStart
    E-->>S: next snapshot and whether the call is allowed
    S-->>O: allowed or blocked
    alt blocked
        O-->>F: CIRCUIT-BREAKER:OPEN
    else allowed
        O->>C: process
        alt success
            C-->>O: result
            O->>S: update the key (success)
            S->>E: onCallOutcome
            O-->>F: result
        else error
            C-->>O: throwable
            O->>K: is it a circuit failure
            O->>S: update the key (outcome)
            S->>E: onCallOutcome
            O-->>F: the original error
        end
    end
```

## State storage

`ObjectStoreCircuitStateStore` keeps one serialized `CircuitSnapshot` per key in the persistent Object Store `circuit-breaker-state`. Each update takes a lock for the key, reads the snapshot, applies the transition, then removes and stores the value.

On a standalone runtime the persistent store is on local disk. On CloudHub 2.0 the runtime backs it with an implementation shared by the replicas of the app. The lock serializes updates **within one replica only**: there is no cross-replica lock, so concurrent writes of two replicas to the same key can overwrite each other. The [README](../README.md#limits-of-shared-state) describes this and the limit on the first write of the state.

## Module map

Under `src/main/java/com/brunosouzas/mule/extension/circuitbreaker/`:

| Path | Responsibility |
|---|---|
| `internal/CircuitBreakerExtension.java` | Extension declaration, XML prefix, error types |
| `internal/CircuitBreakerConfiguration.java` | Empty configuration that declares the operations |
| `internal/CircuitBreakerOperations.java` | The `execute` scope |
| `internal/CircuitBreakerParameters.java` | Resolved parameters of one call |
| `internal/state/` | Decision logic of the state machine, with no I/O |
| `internal/classify/ErrorClassifier.java` | Reads the error type of a failed call and matches it |
| `internal/error/` | The `OPEN` error type |
| `internal/store/ObjectStoreCircuitStateStore.java` | Object Store adapter |
| `api/store/` | `CircuitStateStore`, `CircuitSnapshot`, `CircuitState`, `SlidingWindow` |

Outside it, `src/main/resources/META-INF/mule-artifact/mule-artifact.json` is the extension descriptor, `src/test/java/` holds the JUnit tests that `mvn verify` runs (with an 80% line coverage gate), and `src/test/munit/` holds an MUnit suite that the build does not run (see [`pom.xml`](../pom.xml)).

## Decision records

- [ADR 0001: sliding-window breaker as one scope, state in a persistent Object Store](adr/0001-sliding-window-scope-and-object-store-state.md): how the circuit decides, what it exposes and where it keeps state.
