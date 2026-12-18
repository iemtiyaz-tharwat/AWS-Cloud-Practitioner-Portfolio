# 08 — Coupling Methods

Coupling describes how strongly software components depend on one another.

## Tight coupling
Components rely directly on each other's implementation or availability. Changes can propagate, and a failure in one component may affect others.

## Loose coupling
Components communicate through well-defined interfaces or messaging mechanisms. They can evolve more independently.

## Common techniques

- Define stable APIs and contracts.
- Use queues or event-driven messaging when asynchronous communication is appropriate.
- Avoid unnecessary shared state.
- Apply timeouts, retries, and failure handling carefully.
- Keep responsibilities clear and minimize dependencies.

Loose coupling can improve maintainability and resilience, but introduces design considerations such as eventual consistency and message handling.
