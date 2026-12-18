# 06 — AWS Design Principles

Cloud architecture should be designed for changing demand, failure, security, and operational visibility.

## Foundational principles

- **Design for failure:** assume components can fail; use redundancy and recovery mechanisms.
- **Decouple components:** reduce direct dependencies so one component can change or fail without bringing down the whole system.
- **Implement elasticity:** match capacity to workload demand.
- **Automate repeatable operations:** reduce manual configuration drift and human error.
- **Use managed services appropriately:** offload routine infrastructure operations when the trade-offs make sense.
- **Measure and monitor:** collect metrics, logs, and traces to understand system behavior.
- **Apply security by design:** use least privilege, layered controls, and secure defaults.
- **Optimize cost:** select suitable resources and continuously review usage.

These are design principles, not a single fixed architecture. The correct implementation depends on workload requirements.
