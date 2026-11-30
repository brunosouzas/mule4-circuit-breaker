# ADR 0001: sliding-window breaker as one scope, state in a persistent Object Store

## Status

Accepted on 2026-09-24. This text records the decision as implemented, including the changes that implementation required: parameters on the operation, persistent storage and the use of a privileged runtime package.

## Context

The plugin protects the outbound calls of a Mule 4 flow from a failing backend. Retries alone add load to a service that is already failing. The design had to decide what opens the circuit, which errors count, how a flow author uses it and where the state lives when an application runs with more than one replica.

## Decision

1. **States.** `CLOSED`, `OPEN` and `HALF_OPEN`.
2. **Trigger.** The failure rate over a sliding window of the last N calls, evaluated after a minimum number of calls.
3. **Error classification.** Only configured error types, or their subtypes, count as failures. Business and validation errors do not open the circuit.
4. **One operation.** A scope, `execute`, checks the state, runs the wrapped processors and records the outcome. The flow author makes no second call to report a result.
5. **Parameters on the operation.** The first design put defaults on a global configuration with overrides on the operation. A Mule SDK scope cannot take a configuration, configuration overrides or list parameters, so every parameter is an attribute of `execute` and `failureErrorTypes` is a comma-separated string.
6. **State storage.** The decision logic depends on the `CircuitStateStore` interface. The one adapter is fixed, not configurable, and uses a persistent Object Store of the Mule runtime, which CloudHub 2.0 shares across the replicas of an application.
7. **Reading the error type.** The error callback of the scope gives only a `Throwable`. `ErrorClassifier` uses `org.mule.runtime.core.privileged.exception.EventProcessingException` for one step, from the exception to its event, and the public API from there (`Event#getError()`, `Error#getErrorType()`).

Alternatives not taken: a counter of consecutive failures, which a few unrelated failures in a row can trip; separate operations to check and to report, which a flow author can forget to pair; and counting every error, which opens the circuit for errors that say nothing about the backend.

## Consequences

- A sliding window needs more state per key and more edge cases than a counter.
- The scope's success and error callbacks record the outcome of every allowed call, with nothing to add in the flow.
- The parameters are repeated on every use of the scope. Uses of the same key with different parameters act on the same state.
- State is visible across replicas, but the lock is local to a replica: there is no cross-replica lock, and concurrent writes can be lost. The first write of the state is not coordinated either ([README](../../README.md#limits-of-shared-state)).
- Every call pays Object Store I/O.
- The privileged package is outside the SDK's compatibility guarantee and can change between runtime versions. `ErrorClassifierTest` covers the exception shape the plugin relies on, to make such a change fail the build.
- Review this decision if the Mule SDK exposes the error type of a scope's failure through a public API, or if a runtime upgrade changes the exceptions the callback receives.
